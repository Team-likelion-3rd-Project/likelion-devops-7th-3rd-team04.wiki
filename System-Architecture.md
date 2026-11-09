# System Architecture

## 개요
![온프레미스 아키텍처](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team04/blob/develop/docs/images/Onpremise-Architecture.jpg)

![클라우드 (EC2 + kubeadm) 아키텍처](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team04/blob/develop/docs/images/Cloud-Architecture-EC2-kubeadm.png)

{{전체 구조 요약}}

## 단계별 환경
| 단계 | 환경 | 배포 대상 | 배포 방식 |
|------|------|-----------|-----------|
| 1 | 온프레미스 VM (kubeadm 멀티노드) | {{develop}} | {{GitHub Actions → GitLab CI → GitLab Container Registry → gitops 레포 → ArgoCD (GitOps)}} |
| 2 | AWS 3Tier (EC2 + kubeadm) | {{main}} | {{GitHub Actions → Gitlab + ArgoCD → ECR → EKS + GitOps}} |
| 3 | AWS EKS/ECS (Terraform) | {{main}} | {{GitHub Actions + Terraform}} |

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


### 클라우드 (AWS · EC2 + kubeadm)
- 역할별로 VPC 2개(Main · Payment)를 분리해 구성합니다.
- VPC 간 Peering이나 Transit Gateway 없이, 메인 → 결제 호출만 PrivateLink로 허용합니다.
- 연결 경로

| 연결 | 경로 |
| --- | --- |
| 사용자 → 프론트엔드 | Route 53 → CloudFront → S3 (OAC) |
| 사용자 → API | Route 53 (`api.example.com`) → IGW → ALB (WAF 연결) → 워커 NodePort 30080 |
| 워커 → 컨트롤 플레인 | 내부 NLB `:6443` (AZ a·b·c) |
| 노드 간 파드 통신 | Calico VXLAN (UDP 4789) |
| 파드 → Main DB · Valkey | 같은 VPC의 Private DB Subnet으로 직접 경로 |
| 메인 → 결제 (승인 · 환불 요청) | PrivateLink 인터페이스 엔드포인트 (사설 DNS) → NLB (Endpoint Service) → payment-service |
| 결제 → 메인 (결제 결과 이벤트) | SQS FIFO (그룹 = 예약 ID) → 메인 워커가 소비 |
| 토스 → 웹훅 | Route 53 (`pay-webhook`) → WAF → API Gateway → Lambda → SQS Standard → payment-service가 polling |
| 결제 → 토스 API | Network Firewall (TLS SNI `api.tosspayments.com`만 허용) → NAT GW (DNS Firewall로 토스 API · AWS 도메인 외 이름 해석 차단, SG 443) |
| 결제 → AWS 서비스 | 인터페이스 엔드포인트 (NAT 미경유), S3는 게이트웨이 엔드포인트 |
| 메인 → AWS 서비스 | NAT GW, S3 · DynamoDB는 게이트웨이 엔드포인트 |
| chat-bot-service → GCP llm-service | NAT GW → 인터넷 (HTTPS, 자체 IRSA OIDC 기반 WIF 인증) |
| 이미지 · 프론트 릴리스 | 모노레포 main GitHub Actions (`release.yml`, OIDC 릴리스 Role) → develop에서 검증한 GHCR 이미지를 ECR로 복사 · 프론트 빌드를 S3 `releases/<SHA>/`에 업로드 → gitops 릴리스 PR |
| 메인 클러스터 배포 | ArgoCD root 앱(`prod-apps`)이 GitHub gitops 레포 `main` 브랜치의 `envs/prod`를 pull (릴리스 PR merge 후 반영) |
| 메인 워커 → ECR | kubelet ecr-credential-provider (워커 Role, team04-hotel/* pull 만, imagePullSecret 없음) |
| 결제 서버 배포 | gitops merge → GitHub Actions (OIDC) → Parameter Store release 기록 → 결제 서버 pull agent가 읽어 Flyway · 교체 |
| 로그 | 메인: Fluent Bit → CloudWatch Logs · S3 로그 버킷 / 결제: docker awslogs → CloudWatch Logs (Logs 인터페이스 엔드포인트) |
| 지표 | 메인: 클러스터 안 kube-prometheus-stack / 결제: Alloy → Managed Prometheus (APS 인터페이스 엔드포인트), 메인 Grafana가 SigV4로 조회 / RDS · Valkey: CloudWatch |

- 모든 노드는 Private Subnet에 배치되어 퍼블릭 IP 없이 VPC 대역의 사설 IP를 가지게 됩니다.
- 외부에서 들어오는 진입점은 CloudFront, ALB, API Gateway 세 곳뿐입니다.
- 각 pod들은 Calico VXLAN 오버레이의 10.0.0.0/16 대역의 네트워크 주소를 가지게 됩니다. (Service 대역 10.96.0.0/12)
- 보안 그룹 체인: ALB SG → 워커 SG (NodePort 30080) → Main DB · Valkey SG | 워커 SG → 내부 NLB → CP SG (6443) | NLB (PrivateLink) → 결제 앱 SG → 결제 DB SG | 엔드포인트 SG ← 결제 앱 SG · Lambda SG (443) — 상세 규칙은 [보안 그룹 계층 설계](보안-그룹-계층-설계)
- 노드 간 허용 포트: Calico VXLAN UDP 4789 (워커↔워커, 워커↔CP) | kubelet TCP 10250 (CP → 워커) | etcd TCP 2379-2380 (CP 간)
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
| Main | 10.10.0.0/16 | a · b · c | 컨트롤 플레인 3대 (etcd 쿼럼), 워커 · ALB · NAT · DB는 a · b |
| Payment | 10.20.0.0/16 | a · b | payment-service ASG, NAT, Network Firewall 엔드포인트, NLB, 인터페이스 엔드포인트, 결제 DB Multi-AZ |

| VPC | 서브넷 | AZ | CIDR | 라우팅 |
| --- | --- | --- | --- | --- |
| Main | public | a · b | 10.10.0.0/24 · 10.10.1.0/24 | IGW |
| Main | cp | a · b · c | 10.10.4.0/24 · 10.10.5.0/24 · 10.10.6.0/24 | NAT |
| Main | db | a · b | 10.10.8.0/24 · 10.10.9.0/24 | NAT 없음 (VPC 내부 + 게이트웨이 엔드포인트) |
| Main | worker | a · b | 10.10.32.0/19 · 10.10.64.0/19 | NAT |
| Payment | public | a · b | 10.20.0.0/24 · 10.20.1.0/24 | IGW |
| Payment | firewall | a · b | 10.20.2.0/28 · 10.20.2.16/28 | NAT (Network Firewall 엔드포인트 전용) |
| Payment | lb | a · b | 10.20.4.0/24 · 10.20.5.0/24 | Network Firewall → NAT |
| Payment | app | a · b | 10.20.8.0/24 · 10.20.9.0/24 | Network Firewall → NAT |
| Payment | db | a · b | 10.20.12.0/24 · 10.20.13.0/24 | NAT 없음 (VPC 내부 + 게이트웨이 엔드포인트) |

- VPC CIDR은 서로, 그리고 Pod(10.0.0.0/16) · Service(10.96.0.0/12) · Tailscale(100.64.0.0/10) · 온프레미스(192.168.0.0/16) 대역과 겹치지 않게 잡았습니다.
- worker 서브넷은 EKS 전환 시 VPC CNI가 파드에 VPC IP를 직접 할당하는 것을 대비해 /19로 크게 잡았습니다.
- 개발 기간에는 비용 절감을 위해 NAT를 VPC당 1개(AZ a)만 둡니다. 운영 시연 시 Main · Payment는 AZ별 NAT(a · b)로 전환합니다. (`20-network`의 `single_nat_gateway` 변수) 결제 VPC의 Network Firewall 엔드포인트 수도 NAT와 같이 1개(a) / 2개(a · b)로 바뀝니다.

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

### 클라우드 (AWS · EC2 + kubeadm)
- 메인 앱은 EC2 위에 kubeadm으로 직접 구성한 Kubernetes 클러스터에서 실행합니다.
- 결제 서버는 클러스터와 분리된 Payment VPC의 EC2 Auto Scaling Group에서 실행합니다.
- 노드 구성

| 구분 | 위치 | 인스턴스 | 수량 | 역할 |
| --- | --- | --- | --- | --- |
| 컨트롤 플레인 | Main · Private CP Subnet (AZ a · b · c) | `t3a.medium` | 3 | kube-apiserver, etcd (스택형) |
| 워커 노드 | Main · Private Worker Subnet (AZ a · b) | `t3a.large` (amd64) | 2 (ASG) | 메인 서비스 6개 파드, ArgoCD, ESO |
| payment-service | Payment · Private App Subnet (AZ a · b) | `t3a.small` | 2 (ASG) | 결제 처리 + Outbox 발행기 |
| Lambda | Webhook (VPC 밖) | 서버리스 | - | 토스 웹훅 수신 후 SQS 적재, 즉시 200 응답 |

- 메인 서비스는 api-gateway, auth, user, hotel, booking, chat-bot 6개이며 각각 파드로 배포합니다.
- 컨트롤 플레인 3대를 AZ a · b · c에 나눠 배치해 AZ 하나가 장애 나도 etcd 쿼럼을 유지합니다.
- kube-apiserver는 내부 NLB(`:6443`)를 단일 엔드포인트로 사용합니다.
- 컨트롤 플레인 노드는 부팅 시 user-data가 Ansible을 실행해 CP-a init, CP-b·c join을 자동 수행합니다.
- 워커 노드는 부팅 시 user-data로 join 토큰을 조회해 `kubeadm join`을 자동 수행합니다.
- CNI는 Calico(VXLAN)를 사용합니다.
- 파드는 ESO(External Secrets Operator)로 Secrets Manager의 값을 Kubernetes Secret으로 동기화합니다.
- 파드의 AWS 권한은 자체 IRSA(공개 S3에 OIDC 발급자 · JWKS 게시, IAM OIDC provider 등록)로 부여합니다. 같은 OIDC로 GCP WIF 인증도 처리합니다.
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
| Main DB | Main · Private DB Subnet (AZ a · b) | RDS MariaDB `db.t4g.small` | Multi-AZ (Primary + Standby) | 회원, 호텔, 객실, 예약, payment_attempts, 예약 inbox |
| 결제 DB | Payment · Private DB Subnet (AZ a · b) | RDS MariaDB `db.t4g.small` | Multi-AZ (Primary + Standby) | payments, payment_outbox, pg_webhook_inbox, payment_events |
| Valkey | Main · Private DB Subnet (AZ a · b) | ElastiCache Valkey `cache.t4g.micro` | Primary + Replica, 자동 장애 전환 | Refresh Token |

- 메시지 큐 구성

| 큐 | 유형 | 생산자 → 소비자 | 설정 |
| --- | --- | --- | --- |
| 결제 결과 큐 | SQS FIFO | payment-service (Outbox 발행기) → 메인 booking | 그룹 = 예약 ID, 중복 제거 = event_id, DLQ 연결 |
| 웹훅 큐 | SQS Standard | Lambda → payment-service (polling) | 보존 14일, 재시도 초과 시 DLQ |

- 오브젝트 스토리지 구성

| 버킷 | 용도 | 접근 |
| --- | --- | --- |
| 프론트 정적 호스팅 | React 빌드 산출물 | CloudFront OAC만 허용 |
| 로그 버킷 | 장기 로그 보관 — 앱 로그 (`app-logs/`), VPC Flow Logs (`vpc-flow-logs/`), 결제 VPC Network Firewall flow 로그 (`network-firewall/`), ALB 액세스 로그 (`alb/`) | Fluent Bit 직접 전송, Athena 조회, Object Lock (GOVERNANCE 7일, 90일 보관) |
| OIDC 발급자 | 자체 IRSA의 OIDC 발급자 정보 · JWKS | 공개 읽기 (IAM OIDC provider · GCP WIF가 조회) |


## 인증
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

### 온프레미스
- GitHub에 push된 코드를 GitHub Actions가 온프레미스 GitLab으로 미러링합니다. GitLab Runner는 테스트 · 이미지 빌드 · 레지스트리 push를 하고, 배포 상태(이미지 태그 · 차트 revision)를 gitops 레포에 커밋합니다.
- 클러스터 반영은 온프레미스 **ArgoCD**가 gitops 레포를 sync해서 처리합니다(pull 방식). 파이프라인에는 클러스터 자격 증명이 없습니다. (2026-10-21에 GitLab Agent(agentk) `helm upgrade` push 배포에서 전환)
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

## IaC (Terraform)

## IaC (Terraform)
| 모듈 | 역할 |
|------|------|
| {{모듈}} | {{역할}} |

## 모니터링

## 실측 검증 결과 요약
| 시나리오 | 부하 | 실패율 | p95 응답시간 |
|----------|------|--------|--------------|
| {{시나리오}} | {{부하}} | {{값}} | {{값}} |

## 알려진 한계
