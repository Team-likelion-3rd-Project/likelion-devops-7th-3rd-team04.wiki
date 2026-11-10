# System Architecture

## 개요
![온프레미스 아키텍처](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team04/blob/develop/docs/images/onprem-architecture.png)

![클라우드 (EKS) 아키텍처](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team04/blob/develop/docs/images/cloud-architecture-EKS.png)

> 전환 전 운영 구성(EC2 + kubeadm) 도면: [cloud-architecture-EC2-kubeadm.png](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team04/blob/develop/docs/images/cloud-architecture-EC2-kubeadm.png)

RAG 챗봇으로 호텔 정보를 묻고 예약까지 할 수 있는 호텔 예약 웹서비스 "머묾"의 시스템 구조입니다.

- **환경 2개:** 개발(dev)은 팀원 PC 의 VM 을 Tailscale 로 묶은 온프레미스 kubeadm 클러스터, 운영(prod)은 AWS `us-east-1` 입니다. 두 환경 모두 같은 Helm 차트(`backend-deploy/charts/backend`)를 ArgoCD 가 gitops 레포에서 pull 해 배포합니다.
- **운영 구성:** 메인 앱은 EKS(1.35) 클러스터, 결제 서버는 분리된 Payment VPC 의 EC2 ASG 입니다. 메인 → 결제는 PrivateLink, 결제 → 메인은 SQS FIFO 로만 연결합니다. 프론트는 S3 + CloudFront, 챗봇 LLM 은 GCP Vertex AI 입니다.
- **서비스:** api-gateway · auth · user · hotel · booking · chat-bot (메인, NestJS · gRPC), payment (결제), llm-service · n8n (챗봇), React SPA (프론트).
- **이미지 흐름:** develop 에서 한 번 빌드 · 검증한 이미지(GHCR)를 운영 릴리스 때 재빌드 없이 ECR 로 복사합니다.
- **인프라 코드:** 운영은 Terraform(Terragrunt) 스택으로 나눠 비용 때문에 매일 apply / destroy 하며, 재생성 후 사람 손이 들어가지 않는 것이 목표입니다. 온프레미스 노드는 Ansible 로 구성합니다.

## 단계별 환경
| 단계 | 환경 | 배포 대상 | 배포 방식 |
|------|------|-----------|-----------|
| 1 | 온프레미스 VM (kubeadm 멀티노드) | develop | GitHub Actions → GitLab CI → GitLab Container Registry · GHCR → gitops 레포 → ArgoCD (GitOps) |
| 2 | AWS 운영 (EC2 + kubeadm, Terraform + Ansible) — 2026-11-03 까지 | main (릴리스) | GitHub Actions `release.yml` → GHCR 이미지를 ECR 로 승격 → gitops 레포 → ArgoCD |
| 3 | AWS 운영 (EKS, Terraform) — 2026-11-03 부터 **현재** | main (릴리스) | 2단계와 같음. ArgoCD 설치까지 Terraform 이 하고, 이후는 ArgoCD 가 gitops 를 pull |

## 네트워크 구조
### 온프레미스
- Tailscale VPN으로 격리된 네트워크를 구성합니다. 팀원 PC에 띄운 VM들이 하나의 Tailnet(`<tailnet>.ts.net`, MagicDNS · HTTPS Certificates 사용)으로 묶입니다.
- 노드는 역할별 Tailscale 태그를 받고, 태그 사이에 허용할 포트는 Tailscale ACL(grants)로만 엽니다. 각 VM의 ufw는 `tailscale0`으로 들어오는 필요한 포트만 허용합니다.

| 태그 | 대상 |
| --- | --- |
| `tag:k8s-node` | control plane, worker |
| `tag:db` | DB 노드 (OpenBao, MariaDB, Valkey, MinIO, DynamoDB Local, Loki) |
| `tag:payment` | 결제 노드 (결제 MariaDB, payment-service, ElasticMQ, 토스 웹훅 수신기) |
| `tag:gitlab` | GitLab 노드 (GitLab CE + Container Registry) |
| `tag:gitlab-runner` | GitLab Runner 노드 |
| `tag:ci` | GitHub Actions 임시 노드 (미러링 workflow) |

- 연결 경로

| 연결 | 경로 | 포트 |
| --- | --- | --- |
| GitHub Actions → GitLab (미러 push) | Tailscale 임시 노드 (`tag:ci`) | 443 |
| Runner → GitLab · Registry | Tailnet | 443, 2222, 5050 |
| Runner → DB 노드 (smoke test) | Tailnet | 3306, 6379 |
| k8s 노드 → GitLab (ArgoCD git fetch · 이미지 pull) | Tailnet | 443, 5050 |
| 결제 노드 → GitLab (gitops 태그 조회 · 이미지 pull) | Tailnet | 443, 5050 |
| 파드 → DB 노드 (MariaDB · Valkey · MinIO S3 API · DynamoDB Local) | Tailnet (Calico natOutgoing으로 노드 IP로 SNAT) | 3306, 6379, 9000, 8000 |
| api-gateway · booking-service → payment-service (gRPC) | Tailnet → 결제 노드 | 3004 |
| booking-service → ElasticMQ (결제 결과 이벤트 수신) | Tailnet → 결제 노드 | 9324 |
| payment-service → booking-service (gRPC) · pg-mock-service (HTTP) | Tailnet → control plane NodePort | 30303, 30307 |
| Ansible playbook · ESO → OpenBao | Tailnet → DB 노드 (Ansible을 실행하는 PC가 아니라 대상 노드에서 호출) | 8200 |
| OpenBao → k8s API (ESO 토큰 TokenReview 검증) | Tailnet → control plane | 6443 |
| 결제 · DB 노드 Alloy → Prometheus (remote_write) | Tailnet → control plane NodePort | 30909 |
| 클러스터 · 결제 노드 Alloy → Loki (로그 push), Grafana → Loki (조회) | Tailnet → DB 노드 | 3100 |
| 개발자 → kubectl · SSH | Tailscale | 6443, 22 |
| 개발자 → API (Vite proxy) | Tailscale → control plane Traefik NodePort | 30080 |
| 개발자 → ArgoCD UI · Grafana | Tailscale → control plane `tailscale serve` HTTPS | 8443, 9443 |
| 개발자 → DB 클라이언트 · MinIO (사진 보기 · presigned 업로드 · Console) · OpenBao UI/CLI | Tailscale → DB 노드 | 3306, 6379, 9000, 9001, 8200 |
| 개발자 → 결제 DB | SSH 터널로만 접속 (DB 포트는 열지 않음) | 22 |
| llm-service → Vertex AI (Gemini) | 인터넷 (HTTPS, GCP 서비스 계정 키 인증) | 443 |
| auth-service → 카카오 로그인 API | 인터넷 (HTTPS) | 443 |
| payment-service → 토스 API | 인터넷 (HTTPS) | 443 |
| 토스 → 웹훅 | 인터넷 → Tailscale Funnel `https://<payment-node>.<tailnet>.ts.net/webhook/toss` → 127.0.0.1:3110 웹훅 수신기 | 443 |
| GitLab CI → GHCR (운영 릴리스용 이미지 push) | 인터넷 (HTTPS) | 443 |
| control plane → AWS S3 (etcd 백업) | 인터넷 (HTTPS) | 443 |

- 각 노드는 Tailscale이 자동으로 부여하는 IP(100.x)를 가지고, kubelet `node-ip`와 Calico 노드 IP도 이 주소(`tailscale0`)로 고정합니다.
- 각 파드는 10.0.0.0/16 대역의 주소를 가집니다. (Service 대역 10.96.0.0/12)
- Tailscale(WireGuard)은 L3 터널이라 IP-in-IP 패킷과 Pod 대역 라우팅을 지원하지 않습니다. 그래서 Calico는 VXLAN(UDP 4789)을 쓰고, MTU는 1230(`tailscale0` 1280 − VXLAN 헤더 50)입니다.
- Tailnet 밖에서 들어오는 경로는 결제 노드의 Tailscale Funnel 하나이며, `/webhook/toss` 경로만 공개합니다. Funnel은 노드 443에서 TLS를 끝내고 127.0.0.1의 수신기로만 넘깁니다. (`payment_webhook_funnel_enabled: false`면 Funnel만 닫힘)
- 결제 DB는 `bind-address=127.0.0.1`이라 Tailnet에서도 접속할 수 없습니다.
- 인증 기능이 없는 ElasticMQ · DynamoDB Local · Loki, 그리고 TLS 없이 동작하는 OpenBao는 Tailscale ACL과 ufw로만 접근을 제한합니다.
- DB · 결제 노드의 컨테이너는 `network_mode: host`로 실행합니다. Docker 포트 publish는 ufw를 우회하기 때문입니다.


### 클라우드 (AWS · EKS)
> 2026-11-03 메인 클러스터를 EC2 + kubeadm 에서 EKS 로 전환했습니다. 전환 전 구성과의 차이는 각 표의 "kubeadm 시기" 행과 [운영환경 EC2 kubeadm → EKS 전환 계획](운영환경-EC2-kubeadm-→-EKS-전환-계획)을 보세요.

- 역할별로 VPC 2개(Main · Payment)를 분리해 구성합니다.
- VPC 간 Peering이나 Transit Gateway 없이, 메인 → 결제 호출만 PrivateLink로 허용합니다.
- 연결 경로

| 연결 | 경로 |
| --- | --- |
| 사용자 → 프론트엔드 | Route 53 → CloudFront → S3 (OAC) |
| 사용자 → API | Route 53 (`api.meomulm.click`) → IGW → ALB (WAF 연결) → ip 타입 Target Group → Traefik 파드 `:8000` (대상 등록은 AWS Load Balancer Controller 의 TargetGroupBinding) |
| 노드 · 파드 → 컨트롤 플레인 | EKS private endpoint (워커 서브넷의 EKS 관리 ENI) |
| 작업자 PC → 컨트롤 플레인 | EKS public endpoint (작업자 IP/32 만 허용, Access Entry 등록 주체만) — Terraform helm provider · kubectl |
| 노드 간 파드 통신 | VPC CNI — 파드가 워커 서브넷의 VPC IP 를 받아 VPC 라우팅 그대로 (캡슐화 없음) |
| (kubeadm 시기) 사용자 → API / 워커 → CP / 파드 통신 | ALB → 워커 NodePort 30080 / 내부 NLB `:6443` (AZ a·b·c) / Calico VXLAN (UDP 4789) |
| 파드 → Main DB · Valkey | 같은 VPC의 Private DB Subnet으로 직접 경로 |
| 메인 → 결제 (승인 · 환불 요청) | PrivateLink 인터페이스 엔드포인트 (사설 DNS) → NLB (Endpoint Service) → payment-service |
| 결제 → 메인 (결제 결과 이벤트) | SQS FIFO (그룹 = 예약 ID) → 메인 워커가 소비 |
| 토스 → 웹훅 | Route 53 (`pay-webhook`) → API Gateway HTTP API (스로틀링, WAF 없음 — HTTP API 미지원) → Lambda (결제 VPC) → SQS 엔드포인트 → SQS Standard → payment-service가 polling (`50-payment-webhook`) |
| 결제 → 토스 API | Network Firewall (TLS SNI `api.tosspayments.com`만 허용) → NAT GW (DNS Firewall로 토스 API · AWS 도메인 외 이름 해석 차단, SG 443) |
| 결제 → AWS 서비스 | 인터페이스 엔드포인트 (NAT 미경유), S3는 게이트웨이 엔드포인트 |
| 메인 → AWS 서비스 | NAT GW, S3 · DynamoDB는 게이트웨이 엔드포인트 |
| llm-service → GCP Vertex AI | NAT GW → 인터넷 (HTTPS). 인증은 WIF AWS Provider — Pod Identity 로 받은 AWS 자격 증명 → GCP STS → 서비스 계정 impersonate (kubeadm 시기에는 자체 IRSA OIDC 발급자 기반 WIF) |
| 이미지 · 프론트 릴리스 | 모노레포 main GitHub Actions (`release.yml`, OIDC 릴리스 Role) → develop에서 검증한 GHCR 이미지를 ECR로 복사 · 프론트 빌드를 S3 `releases/<SHA>/`에 업로드 → gitops 릴리스 PR |
| 메인 클러스터 배포 | ArgoCD root 앱(`prod-apps`)이 GitHub gitops 레포 `main` 브랜치의 `envs/prod`를 pull (릴리스 PR merge 후 반영) |
| 메인 노드 → ECR | 노드 Role (`AmazonEC2ContainerRegistryPullOnly`, imagePullSecret 없음). kubeadm 시기에는 kubelet ecr-credential-provider + 워커 Role (team04-hotel/* pull 만) |
| 결제 서버 배포 | gitops merge → GitHub Actions (OIDC) → Parameter Store release 기록 → 결제 서버 pull agent가 읽어 Flyway · 교체 |
| 로그 | 메인: Fluent Bit → CloudWatch Logs · S3 로그 버킷 / 결제: docker awslogs → CloudWatch Logs (Logs 인터페이스 엔드포인트) |
| 지표 | 메인: 클러스터 안 kube-prometheus-stack / 결제: Alloy → Managed Prometheus (APS 인터페이스 엔드포인트), 메인 Grafana가 SigV4로 조회 / RDS · Valkey: CloudWatch |

- 모든 노드는 Private Subnet에 배치되어 퍼블릭 IP 없이 VPC 대역의 사설 IP를 가지게 됩니다.
- 외부에서 들어오는 진입점은 CloudFront, ALB, API Gateway 세 곳뿐입니다.
- 각 파드는 VPC CNI 가 워커 서브넷(/19)에서 할당한 VPC IP 를 가집니다. prefix delegation 을 켜서 노드당 최대 110개 파드를 올립니다. (kubeadm 시기에는 Calico VXLAN 오버레이 10.0.0.0/16, Service 대역 10.96.0.0/12)
- 보안 그룹 체인: ALB SG → 워커 SG (Traefik 파드 `:8000`, ip 대상) → Main DB · Valkey SG | 노드 = 워커 SG + EKS 클러스터 SG (컨트롤 플레인 ↔ 노드 · 파드, 노드 ↔ 노드) | 워커 SG → PrivateLink ENI SG (3004) → NLB → 결제 앱 SG → 결제 DB SG | 엔드포인트 SG ← 결제 앱 SG · Lambda SG (443) — 상세 규칙은 [보안 그룹 계층 설계](보안-그룹-계층-설계)
- VPC CNI 파드는 노드 ENI 의 SG 를 쓰므로, 파드 → DB · Valkey · PrivateLink 트래픽의 출처는 워커 SG 로 보입니다. 노드 간 · 컨트롤 플레인 ↔ 노드 통신은 EKS 클러스터 SG 가 허용합니다.
- (kubeadm 시기) 노드 간 허용 포트: Calico VXLAN UDP 4789 (워커↔워커, 워커↔CP) | kubelet TCP 10250 (CP → 워커) | etcd TCP 2379-2380 (CP 간)
- DNS Firewall은 인터페이스 엔드포인트 · RDS의 private DNS 질의도 걸러내므로 `*.amazonaws.com`, `*.ec2.internal`을 함께 허용합니다. NAT로 나가는 외부 도메인은 `api.tosspayments.com`뿐입니다.
- 결제 VPC의 VPC Flow Logs는 로그 버킷 `vpc-flow-logs/`에 저장합니다.
- 결제 VPC의 외부행 트래픽(egress)은 결제 VPC 안 Network Firewall(분산형)을 거쳐 NAT로 나갑니다. SG는 포트(443)만 제한하므로, IP 직접 접속 · 허용 목록 밖 도메인 · 평문 HTTP는 Network Firewall이 TLS SNI 허용 목록으로 차단합니다.
  - 경로: app · lb → Network Firewall 엔드포인트(firewall 서브넷) → NAT → IGW. NAT에서 돌아오는 응답도 같은 엔드포인트를 거칩니다(대칭 경로).
  - VPC 엔드포인트 · S3 게이트웨이 · 결제 DB는 VPC 내부 경로라 Network Firewall을 거치지 않습니다.
  - 로그: alert → CloudWatch Logs, flow → 로그 버킷 `network-firewall/`
  - 한계: SNI는 클라이언트가 보내는 값이라, 허용 도메인 이름을 SNI에 넣고 다른 IP로 접속하면 통과합니다(TLS inspection 미도입).
  - 메인 VPC egress는 검사하지 않습니다. 검사 대상 VPC가 늘거나 결제 ↔ 메인 양방향 연결이 필요해지면 Transit Gateway + Inspection VPC를 검토합니다.
- 가용 영역 배치 · 주소 대역

| VPC | CIDR | AZ | 구성 |
| --- | --- | --- | --- |
| Main | 10.10.0.0/16 | a · b | EKS 노드 그룹 (platform a · b, app a · b), EKS 관리 ENI, ALB · NAT · DB (kubeadm 시기에는 컨트롤 플레인 3대를 위해 c 까지 사용) |
| Payment | 10.20.0.0/16 | a · b | payment-service ASG, NAT, Network Firewall 엔드포인트, NLB, 인터페이스 엔드포인트, 결제 DB Multi-AZ |

| VPC | 서브넷 | AZ | CIDR | 라우팅 |
| --- | --- | --- | --- | --- |
| Main | public | a · b | 10.10.0.0/24 · 10.10.1.0/24 | IGW |
| Main | cp | a · b · c | 10.10.4.0/24 · 10.10.5.0/24 · 10.10.6.0/24 | NAT — kubeadm 컨트롤 플레인 전용. EKS 에서는 쓰지 않음 (`enable_control_plane_subnets` 기본값 true 로 아직 생성됨, 정리 대기) |
| Main | db | a · b | 10.10.8.0/24 · 10.10.9.0/24 | NAT 없음 (VPC 내부 + 게이트웨이 엔드포인트) |
| Main | worker | a · b | 10.10.32.0/19 · 10.10.64.0/19 | NAT |
| Payment | public | a · b | 10.20.0.0/24 · 10.20.1.0/24 | IGW |
| Payment | firewall | a · b | 10.20.2.0/28 · 10.20.2.16/28 | NAT (Network Firewall 엔드포인트 전용) |
| Payment | lb | a · b | 10.20.4.0/24 · 10.20.5.0/24 | Network Firewall → NAT |
| Payment | app | a · b | 10.20.8.0/24 · 10.20.9.0/24 | Network Firewall → NAT |
| Payment | db | a · b | 10.20.12.0/24 · 10.20.13.0/24 | NAT 없음 (VPC 내부 + 게이트웨이 엔드포인트) |

- VPC CIDR은 서로, 그리고 Pod(10.0.0.0/16) · Service(10.96.0.0/12) · Tailscale(100.64.0.0/10) · 온프레미스(192.168.0.0/16) 대역과 겹치지 않게 잡았습니다.
- worker 서브넷은 VPC CNI가 파드에 VPC IP를 직접 할당하므로 /19로 크게 잡았습니다 (처음부터 EKS 전환을 대비한 크기).
- NAT는 Main · Payment 모두 AZ별(a · b)로 둡니다. 한 AZ 장애에도 egress가 이어지게 하려는 것으로, 결제 VPC의 Network Firewall 엔드포인트도 AZ별 2개입니다. 비용을 줄일 때만 `20-network`의 `single_nat_gateway = true`로 VPC당 1개(a)로 줄입니다. 이 경우 결제 NFW 엔드포인트도 a 하나라 a 장애 때 b의 결제 서버도 토스 API를 호출하지 못합니다. (LDP-259부터 기본값 false — 이전에는 개발 기간 비용 때문에 true)

## 컴퓨트

### 온프레미스
- 팀원 PC에 띄운 VM들을 Tailnet으로 묶어 kubeadm 클러스터 1개와 클러스터 밖 전용 노드(DB, 결제, GitLab, Runner)를 구성합니다. 모든 노드는 Ansible playbook으로 구성합니다.
- 클러스터: Ubuntu 22.04, Kubernetes v1.33, containerd, Calico v3.30 (VXLAN)
- 노드 구성

| 구분 | 수량 | 권장 사양 (vCPU · RAM · Disk) | 실행 구성 |
| --- | --- | --- | --- |
| control plane | 1 | - | kube-apiserver · etcd, Traefik (NodePort 30080), ArgoCD, Prometheus · Grafana, etcd 백업 timer |
| worker | 팀원 수 (4) | 각자 PC | backend 파드 (팀원 PC라 꺼져 있을 수 있음) |
| DB 노드 | 1 | 4 · 8 GB · 60 GB SSD | OpenBao, MariaDB, Valkey, MinIO, DynamoDB Local, Loki (Docker Compose) |
| 결제 노드 | 1 | 2 · 4 GB · 30 GB SSD | 결제 MariaDB, Flyway, payment-service, ElasticMQ, 토스 웹훅 수신기 (Docker Compose) |
| GitLab 노드 | 1 | 4 · 8 GB · 50 GB SSD | GitLab CE + Container Registry (Docker Compose, `tailscale serve` HTTPS) |
| GitLab Runner 노드 | 1 | 4 · 8 GB · 50 GB SSD | GitLab Runner (docker executor, 동시 job 2) |

- 클러스터에는 api-gateway, auth, user, hotel, booking, chat-bot, pg-mock, llm-service, n8n을 backend Helm 차트 하나로 배포하고, 배포는 ArgoCD가 맡습니다.
- payment-service는 클러스터에서 끄고 결제 노드에서 실행합니다. 운영의 "결제 VPC 분리 → SQS로 결과 전달" 구조를 dev에서도 같은 모양으로 재현하기 위해서입니다.
- 클러스터 운영에 필요한 구성 요소(Traefik · ArgoCD · Prometheus · Grafana)는 control plane에 고정합니다. 워커는 팀원 PC라 꺼질 수 있기 때문입니다. Prometheus operator · kube-state-metrics는 control plane 부담을 줄이려고 워커에 먼저 배치합니다.
- 챗봇 응답 경로는 `chat-bot-service → n8n(webhook) → llm-service → Vertex AI(Gemini)`입니다. RAG 인덱스는 배포할 때 `llm-ingest` Job이 MinIO `rag-index` 버킷에 올립니다.
- 파드는 ESO(External Secrets Operator)로 OpenBao의 값을 Kubernetes Secret(`backend-secrets`)으로 동기화합니다. (운영 Secrets Manager → ESO와 같은 구조)
- 결제 노드 배포 과정
  - `payment.yml --tags deploy`를 실행하면 gitops dev 태그(`global.imageTag`)를 읽어 이미지를 pull합니다. 그다음 Flyway(`payment-migrations`)를 적용하고 payment-service를 교체합니다.
  - Flyway가 실패하면 payment-service는 이전 버전으로 계속 동작합니다.
- 토스 웹훅 수신기는 운영 Lambda 코드(`50-payment-webhook/lambda/index.mjs`)를 복제하지 않고 그대로 Node 22 컨테이너에서 실행합니다. 같은 rate limit(20/s, 순간 40)과 timeout(8초)을 적용합니다.

### 클라우드 (AWS · EKS)
- 메인 앱은 EKS 1.35 클러스터에서 실행합니다. 컨트롤 플레인과 etcd 는 AWS 가 관리합니다.
- 결제 서버는 클러스터와 분리된 Payment VPC의 EC2 Auto Scaling Group에서 실행합니다.
- 노드 구성

| 구분 | 위치 | 인스턴스 | 수량 | 역할 |
| --- | --- | --- | --- | --- |
| EKS 컨트롤 플레인 | AWS 관리 (워커 서브넷에 관리 ENI) | - | - | kube-apiserver, etcd. 클러스터 시간당 요금 |
| platform 노드 그룹 `platform-a` · `platform-b` | Main · Private Worker Subnet (AZ a · b 각각) | `t3a.large` (AL2023 amd64, unlimited) | AZ 마다 1 (고정) | 운영 도구 (kube-prometheus-stack · ArgoCD · Cluster Autoscaler · LB Controller · ESO · cert-manager 등), 챗봇. taint `dedicated=platform` 으로 앱 파드를 막음. Autoscaler · LB Controller · ESO · cert-manager · Alertmanager · 챗봇 등은 AZ 마다 1개씩 2개 |
| app 노드 그룹 `app-a` · `app-b` | Main · Private Worker Subnet (AZ a · b 각각) | `t3a.large` (AL2023 amd64, unlimited) | AZ 마다 1~3 (Cluster Autoscaler) | 메인 서비스 파드, Traefik |
| payment-service | Payment · Private App Subnet (AZ a · b) | `t3a.small` | 2 (ASG) | 결제 처리 + Outbox 발행기 |
| Lambda | Payment · Private App Subnet (VPC 연결, `50-payment-webhook`) | 서버리스 (Node.js 22) | - | 토스 웹훅 수신 후 SQS 엔드포인트로 적재, 즉시 200 응답 |

- 메인 서비스는 api-gateway, auth, user, hotel, booking, chat-bot 6개이며 각각 파드로 배포합니다. HPA(CPU 70%)로 api-gateway 4–14, hotel · booking 2–3, auth 2–5, Traefik 2–4 개 사이에서 늘어납니다 (부하 테스트 4차 결과, LDP-259). 챗봇 구성 요소(llm-service · n8n)는 platform 노드에서 실행합니다.
- 노드 그룹은 Managed Node Group 이라 노드 교체 · drain 을 EKS 가 처리합니다. 노드 수는 Pending 파드를 보고 Cluster Autoscaler 가 조절합니다.
- app 노드 그룹을 AZ 마다 따로 두는 이유: 그룹 하나가 두 AZ 에 걸치면 ASG `AZRebalance` 가 노드를 종료해 파드가 옮겨집니다 (부하 테스트 3차 때 Prometheus 노드 종료).
- 클러스터 · 노드 그룹 · 애드온(vpc-cni · kube-proxy · coredns · eks-pod-identity-agent · aws-ebs-csi-driver)과 ArgoCD 설치까지 Terraform(`72-main-cluster-eks`)이 만들고, 나머지 클러스터 서비스는 ArgoCD 가 배포합니다. 노드에 Ansible 을 쓰지 않습니다.
- 파드는 ESO(External Secrets Operator)로 Secrets Manager의 값을 Kubernetes Secret으로 동기화합니다.
- 파드의 AWS 권한은 **EKS Pod Identity** 로 부여합니다. 파드 Role 은 `51-pod-roles` 에 있고, `72` 가 namespace · ServiceAccount 단위로 연결합니다. 노드 IMDS hop limit 을 1 로 두어 파드가 노드 Role 을 쓰지 못하게 합니다.
- GCP Vertex AI 는 WIF AWS Provider 로 인증합니다 (Pod Identity 자격 증명 → GCP STS).
- (kubeadm 시기, ~11-03) 컨트롤 플레인 `t3a.medium` × 3 (AZ a · b · c, 내부 NLB `:6443`)과 워커 `t3a.large` × 2 를 user-data + Ansible 로 init · join 했고, CNI 는 Calico VXLAN, 파드 권한은 자체 IRSA(공개 S3 OIDC 발급자)였습니다.
- payment-service는 서버 안 pull agent(systemd timer, 1분 주기)가 Parameter Store release(`{image_tag, env}` JSON)를 읽어 ECR에서 pull · Flyway 마이그레이션 후 실행합니다. 부팅 때도 같은 agent가 배포합니다.
- 새 버전은 서버마다 ASG Standby로 NLB에서 빠진 뒤 교체되고, 다른 서버가 Standby면 기다리며 AZ별로 시차를 둬 한 대씩 바뀝니다. 헬스 체크에 실패하면 이전 태그로 되돌립니다.

## 데이터 계층

### 온프레미스
- 운영과 같은 원칙으로 메인 DB와 결제 DB를 서로 다른 노드에 두고, 결제 결과는 큐 이벤트로만 전달합니다.
- AWS 관리형 서비스는 같은 API를 쓰는 오픈소스 · 로컬 구현으로 바꿉니다. 앱 코드는 그대로 두고 엔드포인트 · 자격 증명 환경변수만 다르게 줍니다.
- 저장소 구성

| 구분 | 위치 | 엔진 · 버전 | 운영 대응 | 저장 데이터 |
| --- | --- | --- | --- | --- |
| Main DB | DB 노드 `:3306` | MariaDB 11.4.13 (max_connections 500, 슬로우 쿼리 1초) | RDS MariaDB | 회원, 호텔, 객실, 예약, payment_attempts, 예약 inbox |
| 결제 DB | 결제 노드 `127.0.0.1:3306` (loopback 전용) | MariaDB 11.4.13 | 결제 RDS | payments, payment_outbox, pg_webhook_inbox, payment_events |
| Valkey | DB 노드 `:6379` | Valkey 9.1.2 (maxmemory 1 GB) | ElastiCache Valkey | Refresh Token, 캐시, api-gateway rate limit 카운터 |
| DynamoDB Local | DB 노드 `:8000` | DynamoDB Local (`-dbPath` 디스크 저장) | DynamoDB | 챗봇 대화 세션 · 이력 (ChatSessions, ChatMessages) |
| MinIO | DB 노드 `:9000` (S3 API) · `:9001` (Console) | MinIO 호환 포크 `pgsty/minio` | S3 | 아래 버킷 표 |

- 메시지 큐 구성 (결제 노드 ElasticMQ `softwaremill/elasticmq:1.7.1`, `:9324`)

| 큐 | 유형 | 생산자 → 소비자 | 설정 | 운영 대응 |
| --- | --- | --- | --- | --- |
| `payment-result.fifo` | FIFO | payment-service (Outbox 발행기) → booking-service | 그룹 = 예약 ID, 중복 제거 = event_id, 5회 실패 시 `payment-result-dlq.fifo` | SQS FIFO (결제 결과 큐) |
| `payment-webhook` | Standard | 토스 웹훅 수신기 → payment-service | visibility 30초, 5회 실패 시 `payment-webhook-dlq` | SQS Standard (웹훅 큐) |

- ElasticMQ는 SQS API를 그대로 제공하므로 앱은 `SQS_ENDPOINT` · 큐 URL · 더미 자격 증명(`elasticmq`)만 바꿔서 같은 AWS SDK 코드로 동작합니다.
- 큐 URL의 호스트는 결제 노드 Tailscale IP로 고정합니다. 그래서 클러스터의 booking-service도 같은 URL을 씁니다.
- 큐와 메시지는 `/var/lib/payment-node/elasticmq`에 저장되어 재기동해도 남습니다.
- 오브젝트 스토리지 구성 (MinIO)

| 버킷 | 용도 | 접근 |
| --- | --- | --- |
| `room-images` | 객실 사진 (운영 S3 + CloudFront 대응) | 보기: `room-types/*`만 익명 GetObject (고정 URL), 업로드: 앱이 서명한 presigned PUT, 앱 전용 계정 `hotel-app`(이 버킷만) |
| `rag-index` | llm-service RAG 벡터 인덱스 | private, 전용 계정 `hotel-rag` |
| `loki` | Loki 로그 청크 · 인덱스 (7일 보관) | private, 전용 계정 `minio-loki` |

- 스키마 · 초기 데이터

| 대상 | 방식 |
| --- | --- |
| Main DB | ArgoCD PreSync hook `main-db-migration`(Flyway)이 앱보다 먼저 적용합니다. 실패하면 sync가 중단되고 앱은 이전 버전으로 남습니다. 이어서 `seed` Job(멱등)이 관리자 계정 · 호텔 · 객실 · 재고를 채웁니다. |
| 결제 DB | 결제 노드가 `payment-migrations:<tag>` Flyway를 먼저 실행한 뒤 payment-service를 교체합니다. (클러스터의 `migrations.payment`는 끔) |
| DynamoDB 테이블 | `db.yml --tags seed`가 `scripts/dynamodb-init.ts`를 실행합니다. |
| 롤백 | 이전 버전으로 되돌리면 메인 DB를 비우고 그 버전까지 다시 마이그레이션한 뒤 seed를 다시 실행합니다(`resetOnDowngrade`). 결제 DB도 같은 방식입니다. MinIO 객체와 DynamoDB는 그대로 둡니다. |

- 비밀값 관리 (OpenBao + ESO)

| 항목 | 설정 |
| --- | --- |
| 위치 | DB 노드 Docker Compose `openbao/openbao:2.6.4`, `http://<DB 노드 Tailscale IP>:8200` (TLS 없음, Tailnet 전용) · UI `/ui` |
| 스토리지 · unseal | raft 단일 노드 / static seal (키 파일로 자동 unseal) |
| KV | `secret/` (v2) — 경로 `team04-hotel/dev/<이름>`. 운영 Secrets Manager `team04-hotel/prod/<이름>`과 이름을 맞춤 |
| 정책 | `eso-dev`: ESO가 동기화 대상 경로만 읽기 / `ansible-dev`: playbook이 `team04-hotel/dev/*` 읽기 · 쓰기 |
| 클러스터 연동 | ESO chart 2.13.0 (운영과 같은 버전), ClusterSecretStore `openbao` (Kubernetes auth) → ExternalSecret `backend-secrets` · `seed-admin` · `monitoring/grafana-admin` (1시간 주기 갱신) |
| 클러스터 밖 노드 | `db.yml` · `payment.yml` · `gitlab.yml` · `gitlab-runner.yml`이 대상 노드에서 OpenBao를 직접 읽음 (결제 DB · 토스 키는 결제 노드만 읽고 ESO는 읽지 못함) |

- 팀원끼리 `.env`를 주고받던 방식을 OpenBao 단일 소스로 바꿨습니다. OpenBao보다 먼저 필요한 값(Tailscale OAuth secret, GitLab root 비밀번호, OpenBao 토큰 · static key)만 로컬 `.env` · `.secrets/`에 남기고, 팀 비밀번호 관리자에 보관합니다.
- static key를 잃으면 데이터를 복구할 수 없으므로 오프라인에 따로 보관하고, 데이터는 raft snapshot으로 수동 백업합니다.
- 백업
  - control plane의 etcd snapshot · `/etc/kubernetes/pki` · `admin.conf`를 매일 12:00에 age로 암호화합니다. 그다음 S3 `team04-hotel-onprem-backup`에 업로드합니다. (업로드 전용 IAM user, 30일 후 만료)
  - DB(MariaDB · Valkey · DynamoDB Local · ElasticMQ)는 시딩으로 다시 만들기 때문에 백업하지 않습니다. 로그는 Loki(7일)에 보관합니다.

### 클라우드
- 메인과 결제의 데이터베이스를 VPC 단위로 분리해, 각 서비스가 자기 DB에만 접근합니다.
- 서비스 간 데이터 전달은 DB 직접 조회 없이 PrivateLink 호출과 SQS 이벤트로만 처리합니다.
- 저장소 구성

| 구분 | 위치 | 엔진 · 사양 | 구성 | 저장 데이터 |
| --- | --- | --- | --- | --- |
| Main DB | Main · Private DB Subnet (AZ a · b) | RDS MariaDB `db.t4g.medium` (HPA 최대일 때 연결 수 기준) | Multi-AZ (Primary + Standby) | 회원, 호텔, 객실, 예약, payment_attempts, 예약 inbox |
| 결제 DB | Payment · Private DB Subnet (AZ a · b) | RDS MariaDB `db.t4g.micro` | Multi-AZ (Primary + Standby) | payments, payment_outbox, pg_webhook_inbox, payment_events |
| Valkey | Main · Private DB Subnet (AZ a · b) | ElastiCache Valkey 8.2 `cache.t4g.micro` (전송 암호화 필수) | Primary + Replica, 자동 장애 전환 | Refresh Token, hotel-service 조회 캐시, api-gateway rate limit 카운터 |
| DynamoDB | 리전 서비스 (Main VPC 게이트웨이 엔드포인트) | DynamoDB 온디맨드(`PAY_PER_REQUEST`) | `team04-hotel-ChatSessions` · `team04-hotel-ChatMessages` (`41-main-data`) | 챗봇 대화 세션 · 이력 |
| 벡터 저장소 | 리전 서비스 | S3 Vectors (float32 · cosine) | 버킷 `team04-hotel-chatbot-vectors` · 인덱스 `hotel-docs` (🔒 `15-chatbot-vectors`) | llm-service RAG 벡터 인덱스 |

- 메시지 큐 구성

| 큐 | 유형 | 생산자 → 소비자 | 설정 |
| --- | --- | --- | --- |
| 결제 결과 큐 | SQS FIFO | payment-service (Outbox 발행기) → 메인 booking | 그룹 = 예약 ID, 중복 제거 = event_id, DLQ 연결 |
| 웹훅 큐 | SQS Standard | Lambda → payment-service (polling) | 보존 14일, 재시도 초과 시 DLQ |

- 오브젝트 스토리지 구성

| 버킷 | 용도 | 접근 |
| --- | --- | --- |
| 프론트 정적 호스팅 | React 빌드 산출물 | CloudFront OAC만 허용 |
| 객실 사진 (`team04-hotel-room-images`, `13-frontend`) | 객실 사진 `room-types/<객실 id>/<uuid>.<확장자>` (온프레미스 MinIO `room-images` 대응) | 보기: CloudFront `/room-types/*` 고정 URL(OAC), 업로드: hotel-service 가 서명한 presigned PUT |
| 로그 버킷 | 장기 로그 보관 — 앱 로그 (`app-logs/`), VPC Flow Logs (`vpc-flow-logs/`), 결제 VPC Network Firewall flow 로그 (`network-firewall/`), ALB 액세스 로그 (`alb/`) | Fluent Bit 직접 전송, Athena 조회, Object Lock (GOVERNANCE 7일, 90일 보관) |
| OIDC 발급자 | kubeadm 시기 자체 IRSA의 OIDC 발급자 정보 · JWKS. EKS 에서는 쓰지 않음 (정리 대기) | 공개 읽기 (IAM OIDC provider · GCP WIF가 조회) |
| Prometheus 볼륨 | EBS gp2 10Gi (PVC). 오브젝트 스토리지는 아니지만 노드가 바뀌어도 지표를 유지하려고 둠. 클러스터와 함께 매일 지워짐 — destroy 때 `72` 가 남은 볼륨 정리 | EBS CSI 드라이버 |


## 인증

| 항목 | 방식 |
| --- | --- |
| 진입점 | api-gateway 가 JWT(Access Token)를 검증하고, 내부 서비스는 gRPC 로 호출합니다. 내부 서비스는 외부에 노출하지 않습니다 (Traefik → api-gateway 만) |
| 토큰 | Access Token 15분(`JWT_ACCESS_EXPIRES_IN`), Refresh Token 7일 슬라이딩(`JWT_REFRESH_EXPIRES_IN`) · 최초 로그인부터 30일 절대 상한(`JWT_REFRESH_ABSOLUTE_MAX_DAYS`). Access · Refresh 는 서로 다른 secret 으로 서명 |
| Refresh Token 저장 | Valkey 에 계정당 1개(`refresh:<유형>:<id>`). 재발급할 때마다 교체(rotation)하고, 동시 요청 대비로 직전 토큰을 20초 동안 허용(grace). 로그아웃 · 탈퇴 · 비밀번호 변경 시 삭제 |
| 브라우저 보관 | Access Token 은 메모리, Refresh Token 은 httpOnly 쿠키(`SameSite=Lax`) — [프론트엔드](#프론트엔드) |
| 비밀번호 | bcrypt (cost 10), 입력 72자 제한 (bcrypt 가 72바이트 넘는 입력을 자르기 때문) |
| 소셜 로그인 | 카카오 OAuth (auth-service). `KAKAO_CLIENT_ID` 가 비어 있으면 꺼짐. 운영 키는 Terraform `12-secrets` → ESO |
| 요청 제한 | api-gateway throttle 기본 IP 당 1분 100회 (`THROTTLE_LIMIT`, 부하 테스트 날만 올림) + ALB WAF rate limit |
| 비밀값 주입 | 운영: Secrets Manager → ESO → `backend-secrets` (JWT secret 은 Terraform `41` 이 매일 새로 만듦) / 개발: OpenBao → ESO |

## 프론트엔드
- React 19 + Vite + TypeScript로 만든 SPA이며, 빌드 산출물은 정적 파일(HTML·JS·CSS)입니다.
- API는 모두 `/api/*` 경로로 api-gateway를 호출합니다. 호출 기본 주소는 빌드 시 `VITE_API_URL`로 정해지며, 비워 두면 같은 출처(`/api`)로 호출합니다.
- 인증: Access Token은 메모리에, Refresh Token은 httpOnly 쿠키(`SameSite=Lax`, `path=/`)에 둡니다. 그래서 화면과 API가 **같은 사이트**(가능하면 같은 출처)에 있어야 로그인 유지·토큰 재발급이 동작합니다.
- 결제는 토스페이먼츠 **결제위젯(주문서형) SDK**를 사용합니다. 클라이언트 키는 `test_gck_`(백엔드 승인은 같은 세트의 `test_gsk_`)이며, 서버 PG 설정이 MOCK이면 위젯 없이 승인 API를 바로 호출합니다.

### 온프레미스 (개발 환경)
- 프론트엔드는 클러스터에 배포하지 않고, **개발자 PC에서 로컬로 실행**합니다. (온프레미스 설계 §8)

| 항목 | 설정 |
| --- | --- |
| 실행 | 개발자 PC(Tailscale 연결)에서 `npm run dev` → `http://localhost:5173` |
| API 호출 | Vite 개발 서버의 `/api` 프록시 → `http://k8s-control-plane.<tailnet>.ts.net:30080` (Traefik NodePort → api-gateway). 컨트롤 플레인의 Tailscale 이름은 Ansible inventory `node_name`으로 정해져 바뀔 수 있으니 `tailscale status`로 확인 (10-15 재구성 때 `control-plane` → `k8s-control-plane`, #114) |
| 설정 파일 | `.env.development.local` (git 미추적) — `frontend/.env.example`을 복사해 `VITE_DEV_API_PROXY` 지정, `VITE_API_URL`은 비워 둠 (#70) |
| 결제 화면 | 토스 결제위젯 SDK + 테스트 클라이언트 키 |
| 임시 화면 공유 | 필요할 때만 `tailscale serve` |
| PR 검증 | GitHub Actions에서 lint · build |

- `localhost:5173` → `k8s-control-plane.<tailnet>.ts.net:30080`을 직접 호출하면 서로 다른 사이트라 Refresh Token 쿠키(`SameSite=Lax`)가 저장·전송되지 않습니다. 그래서 Vite 개발 서버가 `/api` 요청을 대신 전달하는 방식으로, 브라우저 입장에서는 같은 출처(`localhost`)로 호출합니다. 이 경우 백엔드 dev 설정에 CORS 허용이 필요하지 않습니다.

### 클라우드 (AWS 운영 환경)

| 항목 | 설정 |
| --- | --- |
| 호스팅 | S3 + CloudFront (OAC로 CloudFront만 S3 접근 허용) — Terraform `13-frontend` 스택 |
| 도메인 | `meomulm.click` → CloudFront |
| API 호출 | 빌드 시 `VITE_API_URL=https://api.meomulm.click` → ALB(WAF) → api-gateway. `meomulm.click`과 `api.meomulm.click`은 같은 사이트라 Refresh Token 쿠키(`SameSite=Lax`)가 전달되고, api-gateway `CORS_ORIGIN`으로 허용 |
| 빌드 · 배포 | 릴리스 때 GitHub Actions `release.yml`이 운영 값(`infra/gitops/prod/frontend/values.yaml`)으로 빌드해 S3 `releases/<커밋 SHA>/`에 올림. gitops의 `version`이 바뀌면 CloudFront KeyValueStore 값이 바뀌고, CloudFront Function이 그 릴리스 폴더를 응답 |
| 롤백 | gitops `values.yaml`의 `version`을 이전 릴리스 SHA로 바꾸는 PR (S3 수명 주기로 180일 안의 릴리스만) |
| 결제 | `VITE_PAYMENT_MODE=TOSS`, 클라이언트 키는 Parameter Store에서 읽어 빌드에 넣음 (공개용 키) |
| SPA 라우팅 | `/hotels/seoul` 같은 경로에서 새로고침해도 `index.html`을 돌려줌 |
| 캐시 | `index.html`은 캐시하지 않고, 해시 파일명의 `assets/*`는 길게 캐시 |

> 2026-11-09 갱신: 처음 설계 때 "결정 필요"로 남겼던 API 호출 방식은 B안(`VITE_API_URL` + CORS)으로 운영 중입니다.

## CI/CD

![CI/CD 아키텍처도](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team04/blob/develop/docs/images/cicd-architecture.png)

### 온프레미스
- GitHub에 push된 코드를 GitHub Actions가 온프레미스 GitLab으로 미러링합니다. GitLab Runner는 테스트 · 이미지 빌드 · 레지스트리 push를 하고, 배포 상태(이미지 태그 · 차트 revision)를 gitops 레포에 커밋합니다.
- 클러스터 반영은 온프레미스 **ArgoCD**가 gitops 레포를 sync해서 처리합니다(pull 방식). 파이프라인에는 클러스터 자격 증명이 없습니다. 
- develop은 온프레미스(dev)에 배포합니다. main 브랜치의 운영 릴리스는 GitHub Actions(`release.yml`)가 맡고, GitLab은 운영에 배포하지 않습니다.
- 테스트 · 빌드는 자동으로 실행하고, 배포는 수동 승인(`when: manual`)으로 실행합니다.
- 파이프라인 흐름

| 단계 | 내용 | 실행 조건 |
| --- | --- | --- |
| 미러링 | GitHub Actions(`mirror-gitlab.yml`)가 Tailscale 임시 노드(`tag:ci`)로 GitLab `team04/hotel`에 같은 브랜치를 force push | develop · main push |
| test | lint · jest(기존 실패로 non-blocking) · `nest build` · `helm lint` / 프론트 변경 시 `frontend:build` | 모든 브랜치 |
| build | kaniko로 이미지 12개(서비스 9개 + 메인 · 결제 DB 마이그레이션 + seed) 빌드 → 후보 태그 `ci-<sha>`로 GitLab Container Registry에 push | develop (그 외는 빌드만) |
| image-test | 파이프라인 전용 DB `ci_<id>`(결제) · `ci_main_<id>`(메인) 생성 → Flyway(main, payment) → seed 멱등 확인 → 후보 이미지를 띄워 `GET /health` smoke test / `scan:image` Trivy 취약점 · 비밀값 검사(1단계: 보고만) | develop |
| push | 통과한 후보를 `crane tag`로 최종 태그 `<sha>`로 승격 (레이어 재업로드 없음) → `push:ghcr`가 GHCR에 40자 SHA 태그로 복사 (운영 릴리스 원본) | develop |
| deploy-dev | gitops 레포에 커밋 1개(`envs/dev/values.yaml`의 `global.imageTag`, `apps/dev/backend.yaml`의 차트 `targetRevision`) + 배포 태그 `dev/p<pipeline id>-<sha>` → ArgoCD가 최대 3분 안에 sync | develop, 수동 |
| rollback-dev | Run pipeline에 `ROLLBACK_TO`(배포 태그 또는 `previous`) → 대상 · 이미지 존재 확인 → 수동 ▶로 gitops 커밋 | develop, 수동 |
| 결제 노드 배포 | Ansible `payment.yml --tags deploy` (gitops dev 태그를 따라감, Flyway → payment-service 교체) | 수동 (CI · ArgoCD 밖) |

- 같은 환경에 배포가 겹치지 않도록 `resource_group`으로 직렬화합니다.
- 이미지 태그는 커밋 SHA(`$CI_COMMIT_SHORT_SHA`)만 사용하며, `latest`는 Helm 차트가 렌더링 단계에서 거부합니다.
- 배포가 실패해도 자동으로 되돌리지 않습니다. 롤링 업데이트라 이전 파드가 계속 서비스하며, 수정 커밋이나 `rollback-dev`로 복구합니다.
- GitLab 레포 구성

| 프로젝트 | 내용 | 쓰는 주체 |
| --- | --- | --- |
| `team04/hotel` | GitHub 모노레포 미러 (코드, `.gitlab-ci.yml`, Helm 차트), Container Registry | GitHub Actions만 (직접 커밋 금지) |
| `team04/infra/backend-gitops` | dev 이미지 태그 · values(`envs/dev/values.yaml`), ArgoCD Application(`apps/dev/backend.yaml`) | CI `deploy-dev`(태그 · 차트 revision), 팀원 MR(환경 값 — `main` merge 시점 = 배포) |

- 운영 values · 이미지 태그는 GitHub의 별도 gitops 레포에 있고, GitLab은 관여하지 않습니다.
- ArgoCD 구성

| 항목 | 설정 |
| --- | --- |
| 설치 | `argo-cd` chart 10.10.3(ArgoCD v3.5.5), Ansible `k8s-cicd.yml`이 설치. control plane 고정, HA · dex · notifications · ApplicationSet 끔 |
| 앱 구조 | root app `dev-apps` → gitops `apps/dev/*.yaml` → `backend` (multi-source: 차트 `team04/hotel`의 `backend-deploy/charts/backend@<sha>` + values `$values/envs/dev/values.yaml`) |
| sync | 자동 sync · selfHeal · prune, HPA가 바꾼 replicas는 `ignoreDifferences`로 무시 |
| 권한 | AppProject `backend`: 두 레포만, `backend` 네임스페이스의 namespaced 리소스만 배포 |
| 레포 접근 | 그룹 Deploy Token `argocd-repo-read`(`read_repository`) |
| UI | control plane `tailscale serve` HTTPS 8443 → argocd-server NodePort 30880 |

- 클러스터 접근 · 권한

| 항목 | 방식 |
| --- | --- |
| 배포 주체 | ArgoCD (클러스터 안에서 gitops를 pull) — kubeconfig · agent 토큰을 CI 변수에 저장하지 않음 |
| ArgoCD 밖 리소스 | Traefik(`ingress.yml`), `backend` 네임스페이스 · imagePullSecret · ExternalSecret · ArgoCD 자체(`k8s-cicd.yml`), 모니터링(`monitoring.yml`)은 Ansible이 관리 |
| 이미지 pull | GitLab 그룹 Deploy Token(`read_registry`)으로 만든 imagePullSecret(`gitlab-registry`). 결제 노드는 별도 Deploy Token(`payment-node`) |
| 앱 Secret | OpenBao `team04-hotel/dev/*` → ESO ExternalSecret → `backend-secrets` (key 목록은 `group_vars/all.yml`의 `backend_external_secret_data`) |
| CI 변수 | `GITOPS_PUSH_TOKEN`, `SMOKE_DB_*`, `GHCR_USER` · `GHCR_TOKEN` 등 — `gitlab.yml --tags bootstrap`이 OpenBao 값으로 등록 (protected · masked) |

- 배포 매니페스트는 모노레포 `backend-deploy/charts/backend` Helm 차트입니다. 서비스 9개와 n8n을 values 목록으로 생성합니다.
  - 모든 Deployment에 `GET /health` 기반 startup · readiness · liveness probe를 둡니다. gRPC 서비스는 `gRPC 포트 + 100` HTTP 포트로 헬스체크합니다.
  - 결제 노드가 클러스터 서비스에 닿아야 하는 booking-service · pg-mock-service만 NodePort(30303, 30307)를 추가로 엽니다.
- 메인 DB 스키마는 ArgoCD PreSync hook `main-db-migration`(Flyway)이 앱보다 먼저 적용합니다. 실패하면 앱 리소스는 적용되지 않습니다. 이어서 `seed` Job이 초기 데이터를 채웁니다.
- 결제 DB 마이그레이션은 클러스터에서 끄고(`migrations.payment.enabled: false`) 결제 노드에서 실행합니다. 이유는 세 가지입니다.
  - 결제 DB 포트를 클러스터에 열지 않습니다.
  - 같은 스키마를 두 곳에서 migrate하지 않습니다.
  - 결제 DB 자격 증명을 `backend-secrets`에 넣지 않습니다.
- smoke test는 dev DB 서버를 쓰되 파이프라인마다 전용 database(`ci_<id>`, `ci_main_<id>`)를 만들고 지웁니다. 후보 이미지의 마이그레이션을 빈 DB에 처음부터 적용해 검증하고, dev 데이터와 분리하기 위해서입니다. 전용 계정 `ci_smoke`는 `ci_` 접두사 database에만 권한이 있습니다.
- 결제 쪽 계약(payment.proto, SQS 메시지 형식, 결제 마이그레이션)이 바뀌면 결제 노드를 먼저 배포하고 `deploy-dev`를 실행합니다. 그 외 변경은 `deploy-dev` → ArgoCD Healthy 확인 → 결제 노드 순서입니다.
- GitLab · Registry는 `tailscale serve`의 `*.ts.net` 인증서(Let's Encrypt)를 쓰므로 사설 CA 설정 없이 동작합니다. (사설 CA로 바꿀 때만 ArgoCD repo-server · Runner · containerd `certs.d`에 배포)
- 연결 경로

| 연결 | 경로 | 포트 |
| --- | --- | --- |
| GitHub Actions → GitLab (미러 push) | Tailscale 임시 노드 (`tag:ci`) | 443 |
| Runner → GitLab · Registry | Tailnet | 443, 2222, 5050 |
| Runner → DB VM (smoke test) | Tailnet | 3306, 6379 |
| Runner → GHCR (`push:ghcr`) | 인터넷 | 443 |
| ArgoCD repo-server → GitLab (git fetch) | Tailnet | 443 |
| 노드 → Registry (이미지 pull) | Tailnet | 5050 |
| 결제 노드 → GitLab (gitops 태그 조회 · 이미지 pull) | Tailnet | 443, 5050 |

- 구성 · 실행 절차는 [infra/ansible README](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team04/blob/develop/infra/ansible/README.md)에 정리되어 있습니다. (12절 CI/CD · ArgoCD, 14절 결제 노드, 16절 OpenBao · ESO)

### 클라우드 (운영 릴리스)
- 운영에서는 이미지를 다시 빌드하지 않습니다. develop 파이프라인이 smoke test 를 통과시켜 GHCR 에 올린 이미지(amd64, 커밋 SHA 태그)를 그대로 ECR 로 복사합니다. **검증한 이미지 = 운영 이미지**입니다.
- 흐름

| 단계 | 내용 | 주체 |
| --- | --- | --- |
| 릴리스 PR | develop 커밋에서 `release/<버전>` 브랜치 → main PR (merge commit). `release-source` check 가 `release/*` 외 브랜치를 거부 | 사람 (승인) |
| `release.yml` plan | 이전 릴리스(gitops `main`)와 비교해 바뀐 컴포넌트(backend · payment / frontend / 클러스터 설정)만 고름 | GitHub Actions |
| promote | GHCR `<서비스>:<이미지 커밋>` → ECR `<서비스>:<main SHA>` (digest 동일), 프론트 빌드 → S3 `releases/<main SHA>/` | GitHub Actions (OIDC 릴리스 Role — ECR push · S3 `releases/*` 만) |
| gitops PR | gitops 레포에 `release/<main SHA>` PR 생성 (GitHub App) | GitHub Actions |
| 운영 반영 | gitops PR 승인 · merge → 메인: ArgoCD sync(3분) / 결제: Parameter Store → pull agent / 프론트: CloudFront KeyValueStore `version` | 사람 (승인) |
| 결과 알림 | 메인 root sync 성공 · 실패, 결제 배포 결과 → SNS → Slack `#deploy` | 자동 |

- 릴리스 Role 에는 Parameter Store · KeyValueStore 쓰기 권한이 없어, 운영 버전은 gitops PR 이 승인 · merge 된 뒤에만 바뀝니다.
- 롤백은 gitops 레포에서 이전 릴리스 값으로 되돌리는 PR 입니다. 자동 롤백은 없습니다 (실패 시 이전 Pod 가 계속 서비스하는 롤링 업데이트).
- 절차(runbook)는 [infra/gitops/prod README](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team04/blob/develop/infra/gitops/prod/README.md) "릴리스" 절에 있습니다.

## IaC (Terraform)

운영 환경은 Terragrunt 로 묶은 스택(state 하나씩)으로 나눴습니다. 상세 설계(입출력 · 의존 그래프 · 순서)는 [AWS 인프라 Terraform 스택 설계](AWS-인프라-Terraform-스택-설계)에 있습니다.

| 스택 | 수명 | 역할 |
|------|------|------|
| `10-global` · `11-registry` · `12-secrets` · `13-frontend` · `14-gcp-llm` · `15-chatbot-vectors` | 🔒 상시 | 도메인 · 인증서 · 알림 · 로그 버킷, ECR, 외부 비밀값, 프론트 S3 · CloudFront, GCP WIF, 벡터 저장소 |
| `20-network` · `21-observability-base` · `30-security` | 🔁 매일 | VPC 2개 · 서브넷 · NAT · 결제 VPC 방화벽, 클러스터 로그 그룹, SG 전체 |
| `41` · `42` · `43` · `44` | 🔁 매일 | 메인 · 결제 RDS, Valkey, SQS, 결제 VPC 엔드포인트 |
| `50-payment-webhook` · `60-payment-app` · `61-payment-mock` · `71-payment-link` | 🔁 매일 | 토스 웹훅 수신, 결제 서버 ASG · PrivateLink, pg-mock, 메인 쪽 PrivateLink 엔드포인트 |
| `51-pod-roles` · `72-main-cluster-eks` | 🔁 매일 | 파드 Role, EKS 클러스터 · 노드 그룹 · 애드온 · ArgoCD 설치 |
| `73-load-generator` · `80-main-edge` · `90-observability-alarms` | 🔁 매일 | 부하 생성기 (테스트 때만), ALB · WAF, CloudWatch 알람 |

- 비용 때문에 🔁 스택은 매일 `terragrunt run --all apply / destroy` 로 다시 만듭니다. 재생성 후 사람 손이 들어가지 않는 것이 목표입니다.
- `70-main-cluster-kubeadm` 은 EKS 전환 후 실행에서 빠져 있습니다 (코드 삭제 대기).

## 모니터링

### 운영 (AWS)

메인 클러스터 지표는 클러스터 안 kube-prometheus-stack, 결제 서버 지표는 Amazon Managed Prometheus(AMP), AWS 관리형 자원은 CloudWatch 로 봅니다 (혼합형 — 이유는 [운영환경 클라우드 비용 추정](운영환경-클라우드-비용-추정)).

| 대상 | 수집 | 저장 · 조회 |
| --- | --- | --- |
| 메인 앱 · 클러스터 지표 | Prometheus — backend `:9464` PodMonitor, kubelet · cAdvisor · CoreDNS, node-exporter, kube-state-metrics, Traefik, mysqld_exporter(메인 RDS) | Prometheus (platform 노드, EBS 10Gi, 보존 2일 · 3GB) → Grafana `https://grafana.meomulm.click` (WAF 허용 IP 만) |
| 결제 서버 지표 | Alloy → AMP (APS 인터페이스 엔드포인트) | 메인 Grafana 가 SigV4 로 조회 |
| RDS · Valkey · ALB | CloudWatch | Grafana CloudWatch 데이터 소스 (Pod Identity, 읽기만) |
| 로그 | 메인: Fluent Bit → CloudWatch Logs `/team04-hotel/prod/cluster/<네임스페이스>` + S3 로그 버킷 `app-logs/` / 결제: docker awslogs → CloudWatch Logs | CloudWatch Logs Insights, 장기 보관은 S3 (Object Lock 7일, 90일 보관) |

- **대시보드:** 온프레미스 대시보드 사본(서비스 개요 · Node.js 런타임 등) + 운영 전용 `team04 / 진입점 (prod)` (ALB · Traefik 기준 사용자 5xx · p95), `team04 / DB (prod)`, `team04 / 결제 (prod)`. 코드로만 관리해 UI 에서 고친 내용은 재생성 때 사라집니다.
- **알림 경로:** 모든 알림이 SNS 토픽(`alerts` · `deploy`, KMS 암호화) → AWS Chatbot → Slack `#alerts` · `#deploy` 로 갑니다.

| 출처 | 알림 |
| --- | --- |
| Prometheus 규칙 (Alertmanager, `warning` · `critical` 만) | api-gateway 5xx 비율, 이벤트 루프 지연, Pod 재시작 · OOM · 메모리 limit 근접, 워커 CPU t3a 손익분기(41%), Cluster Autoscaler 증설 실패 · 상한 도달, kube-prometheus-stack 기본 규칙 |
| CloudWatch 알람 (Terraform `90`) | 메인 ALB 5xx 비율 · Target Group unhealthy, RDS CPU · 메모리 · 저장 공간 · 연결 수, Valkey 메모리 · eviction · 연결 수, 결제 결과 DLQ, 웹훅 DLQ · Lambda 오류 · API 5xx, 결제 NLB unhealthy, 결제 배포 실패 · MOCK 배포, 결제 지표 유실, EC2 초과 크레딧 과금 |
| 배포 결과 | 메인 ArgoCD root sync 성공 · 실패(PostSync hook · CronJob), 결제 배포 agent |

- 매일 재생성이라 **Prometheus 지표는 다음 날로 넘어가지 않습니다.** 부하 테스트처럼 남겨야 할 지표는 export 스크립트로 S3 에 보존합니다.

### 온프레미스 (개발)
- kube-prometheus-stack(control plane 고정) + Loki(7일), DB · 결제 노드는 Alloy 가 remote_write 로 보냅니다. 구성은 [infra/ansible README](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team04/blob/develop/infra/ansible/README.md)에 있습니다.

## 실측 검증 결과 요약

운영 EKS 에서 k6 로 측정한 결과입니다 (부하 생성기 `73-load-generator`, 결제는 MOCK). 판정 기준은 조회 p95 < 300ms, 쓰기 p95 < 1s, 에러율 < 1%. 상세는 [성능 테스트](성능-테스트)와 1~4차 결과 페이지에 있습니다.

| 시나리오 | 부하 | 결과 | p95 응답시간 |
|----------|------|--------|--------------|
| stress (상한 탐색) | 1,000 요청/초 | SLO 안 (4차 최종 구성) | 조회 172ms |
| load (유지) | 800 요청/초 × 유지 | 유지 구간 SLO 안. 시작 구간(1분 만에 800)은 gateway 최소 4개 기준 2분 · 약 1초 | 조회 70–207ms |
| spike (급증) | 50 → 450 요청/초 | 급증 직후 30–60초 구간도 SLO 안 (gateway 최소 4개) | 72ms (3차 364ms) |
| 재고 잠금 집중 (같은 객실 · 날짜) | 300 예약/초 (480 까지 통과) | 매진 경로 잠금 대기 0, 999실 동시 예약 오버부킹 0 | 192ms (3차 6.4초) |
| 결제 확정 (API 단독) | 80회/초 | 통과 | 156ms |
| 예약 생성 (API 단독) | 160건/초 | 통과 | 65ms |
| 로그인 | 25건/초 안정, 약 48건/초 CPU 상한 | gRPC 연결 수명 1분으로 고친 뒤 | — |
| 노드 자동 확장 | Pending 발생 시 | 노드 증설 약 1분 30초 | — |
| 운영 전환 (kubeadm → EKS) | 조회 3013건 | 실패 0 | 11–12ms |

## 알려진 한계

| 영역 | 한계 | 대응 · 계획 |
| --- | --- | --- |
| 지표 보존 | 매일 재생성이라 Prometheus 지표 · Grafana UI 변경이 다음 날로 넘어가지 않음 | 필요한 지표는 S3 로 export, 대시보드는 코드로 관리 |
| 운영 도구 단일 Pod | Prometheus · Grafana · ArgoCD application-controller · n8n 은 1개라 그 platform 노드가 사라지면 새 노드가 뜰 때까지 멈춤 (앱 서비스는 영향 없음) | Autoscaler · LB Controller · ESO 등은 AZ 별 2개 |
| 처리량 상한 | 1,000 요청/초에서 노드 상한(app AZ 별 3대)에 닿아 일부 gateway Pending | 넘기려면 `app_node_max_per_az` 상향 |
| 급증 직후 | 새 노드가 필요한 급증은 노드 증설(약 1분 30초) 동안 지연 | 자리 맡기(overprovisioning) Pod 1개, gateway HPA 최소 4 |
| 로그인 | 약 48건/초에서 auth CPU 상한 (bcrypt) | auth HPA 2–5 |
| 계정당 세션 1개 | Refresh Token 이 계정당 1개라 다른 기기에서 로그인하면 기존 세션이 끊김 | [장애 시나리오](장애-시나리오) 남은 사항 |
| 같은 IP 사용자 | api-gateway 요청 제한이 IP 단위라 같은 망의 여러 사용자가 함께 막힐 수 있음 | [서비스 기능 안내](서비스-기능-안내) 남은 사항 |
| 메인 → 결제 gRPC | PrivateLink 안이지만 평문 (TLS 미적용) | 고정 이름에 공인 인증서를 받을 수 없어 보류 ([보안 그룹 계층 설계](보안-그룹-계층-설계) 5절) |
| 결제 egress 검사 | Network Firewall 은 TLS SNI 만 봄 — SNI 를 속이고 다른 IP 로 접속하면 통과 (TLS inspection 미도입). 메인 VPC egress 는 검사하지 않음 | 검사 대상이 늘면 Transit Gateway + Inspection VPC 검토 |
| 백업 | 운영 RDS 는 매일 재생성(`skip_final_snapshot`)이라 날짜를 넘긴 데이터 보존 없음 | 상시 운영 시 스냅샷 · PITR 필요 |
| kubeadm 잔여 코드 | `70` · Ansible AWS 역할 · 자체 OIDC · CP 서브넷 · SG 가 코드에 남음 | [스택 설계 — 정리 대기](AWS-인프라-Terraform-스택-설계#정리-대기) |
