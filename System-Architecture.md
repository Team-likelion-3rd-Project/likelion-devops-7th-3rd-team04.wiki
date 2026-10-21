# System Architecture

## 개요
![온프레미스 아키텍처](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team04/blob/develop/docs/images/Onpremise-Architecture.jpg)

![클라우드 (EC2 + kubeadm) 아키텍처](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team04/blob/develop/docs/images/Cloud-Architecture-EC2-kubeadm.png)

{{전체 구조 요약}}

## 단계별 환경
| 단계 | 환경 | 배포 대상 | 배포 방식 |
|------|------|-----------|-----------|
| 1 | 온프레미스 VM (kubeadm 멀티노드) | {{develop}} | {{GitHub Actions → Gitlab → Gitlab Container Registry → Service}} |
| 2 | AWS 3Tier (EC2 + kubeadm) | {{main}} | {{GitHub Actions → Gitlab + ArgoCD → ECR → EKS + GitOps}} |
| 3 | AWS EKS/ECS (Terraform) | {{main}} | {{GitHub Actions + Terraform}} |

## 네트워크 구조
### 온프레미스
- Tailscale을 통해 VPN으로 격리된 네트워크 환경 구성합니다.
- 연결 경로

| 연결 | 경로 |
| --- | --- |
| GitHub Actions → GitLab (미러 push) | Tailscale 임시 노드 (`tag:ci`) |
| Runner → GitLab, 노드 → Registry | Tailscale Users를 통해 같은 Overlay 네트워크에 속하므로 직접 경로 |
| AWS Runner → GitLab | Tailscale ephemeral 노드 (`tag:ci-runner`, GitLab 443 만) |
| 개발자 → kubectl, DB 관리 | Tailscale |
| 파드 → DB VM, 노드 간 통신 | Tailnet (kubelet `node-ip`를 Tailnet IP로 고정) |
| chat-bot-service → GCP llm-service | 인터넷 (HTTPS, WIF 인증) |
| 결제 → 토스 API | 인터넷 (HTTPS) |

- 각 노드들은 Tailscale에서 자동으로 부여하는 IP 주소를 가지게 됩니다.
- 각 pod들은 10.0.0.0/16 대역의 네트워크 주소를 가지게 됩니다.

### 클라우드 (AWS · EC2 + kubeadm)
- 역할별로 VPC 3개(Main · Payment · Deployment)를 분리해 구성합니다.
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
| 메인 · Deployment → AWS 서비스 | NAT GW, S3(공통) · DynamoDB(메인)는 게이트웨이 엔드포인트 |
| chat-bot-service → GCP llm-service | NAT GW → 인터넷 (HTTPS, 자체 IRSA OIDC 기반 WIF 인증) |
| 온프레미스 GitLab → Runner | Tailscale (Runner가 NAT 경유로 Job polling) |
| Runner → ECR | AWS Runner 에서 kaniko 로 직접 빌드 → ECR push (arm64, Runner Role · ecr-login)
| 메인 클러스터 배포 | ArgoCD가 GitHub gitops 브랜치 (`aws-prod` 태그) pull |
| 메인 워커 → ECR | kubelet ecr-credential-provider (워커 Role, team04-hotel/* pull 만, imagePullSecret 없음) |
| 결제 서버 배포 | Runner → Parameter Store 태그 기록 → SSM Run Command (Flyway) → ASG Instance Refresh |
| 지표 · 추적 · 로그 | ADOT Collector → CloudWatch · Managed Prometheus · X-Ray (결제는 엔드포인트, 나머지는 NAT 경유) |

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
  - 메인 · Deployment VPC egress는 검사하지 않습니다. 검사 대상 VPC가 늘거나 결제 ↔ 메인 양방향 연결이 필요해지면 Transit Gateway + Inspection VPC를 검토합니다.
- 가용 영역 배치 · 주소 대역

| VPC | CIDR | AZ | 구성 |
| --- | --- | --- | --- |
| Main | 10.10.0.0/16 | a · b · c | 컨트롤 플레인 3대 (etcd 쿼럼), 워커 · ALB · NAT · DB는 a · b |
| Payment | 10.20.0.0/16 | a · b | payment-service ASG, NAT, Network Firewall 엔드포인트, NLB, 인터페이스 엔드포인트, 결제 DB Multi-AZ |
| Deployment | 10.30.0.0/16 | a | GitLab Runner, NAT (단일 AZ) |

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
| Deployment | public | a | 10.30.0.0/24 | IGW |
| Deployment | runner | a | 10.30.4.0/24 | NAT |

- VPC CIDR은 서로, 그리고 Pod(10.0.0.0/16) · Service(10.96.0.0/12) · Tailscale(100.64.0.0/10) · 온프레미스(192.168.0.0/16) 대역과 겹치지 않게 잡았습니다.
- worker 서브넷은 EKS 전환 시 VPC CNI가 파드에 VPC IP를 직접 할당하는 것을 대비해 /19로 크게 잡았습니다.
- 개발 기간에는 비용 절감을 위해 NAT를 VPC당 1개(AZ a)만 둡니다. 운영 시연 시 Main · Payment는 AZ별 NAT(a · b)로 전환합니다. (`20-network`의 `single_nat_gateway` 변수) 결제 VPC의 Network Firewall 엔드포인트 수도 NAT와 같이 1개(a) / 2개(a · b)로 바뀝니다.

## 컴퓨트

### 클라우드 (AWS · EC2 + kubeadm)
- 메인 앱은 EC2 위에 kubeadm으로 직접 구성한 Kubernetes 클러스터에서 실행합니다.
- 결제 서버는 클러스터와 분리된 Payment VPC의 EC2 Auto Scaling Group에서 실행합니다.
- 노드 구성

| 구분 | 위치 | 인스턴스 | 수량 | 역할 |
| --- | --- | --- | --- | --- |
| 컨트롤 플레인 | Main · Private CP Subnet (AZ a · b · c) | `t4g.medium` | 3 | kube-apiserver, etcd (스택형) |
| 워커 노드 | Main · Private Worker Subnet (AZ a · b) | `t4g.large` (Graviton) | 2 (ASG) | 메인 서비스 6개 파드, ArgoCD, ESO |
| payment-service | Payment · Private App Subnet (AZ a · b) | `t3.small` | 2 (ASG) | 결제 처리 + Outbox 발행기 |
| GitLab Runner | Deployment · Private Runner Subnet (AZ a) | `t4g.medium (Graviton, ASG 1대)` | 1 | CI/CD Job 실행 (Tailscale 등록) |
| Lambda | Webhook (VPC 밖) | 서버리스 | - | 토스 웹훅 수신 후 SQS 적재, 즉시 200 응답 |

- 메인 서비스는 api-gateway, auth, user, hotel, booking, chat-bot 6개이며 각각 파드로 배포합니다.
- 컨트롤 플레인 3대를 AZ a · b · c에 나눠 배치해 AZ 하나가 장애 나도 etcd 쿼럼을 유지합니다.
- kube-apiserver는 내부 NLB(`:6443`)를 단일 엔드포인트로 사용합니다.
- 컨트롤 플레인 노드는 부팅 시 user-data가 Ansible을 실행해 CP-a init, CP-b·c join을 자동 수행합니다.
- 워커 노드는 부팅 시 user-data로 join 토큰을 조회해 `kubeadm join`을 자동 수행합니다.
- CNI는 Calico(VXLAN)를 사용합니다.
- 파드는 ESO(External Secrets Operator)로 Secrets Manager의 값을 Kubernetes Secret으로 동기화합니다.
- 파드의 AWS 권한은 자체 IRSA(공개 S3에 OIDC 발급자 · JWKS 게시, IAM OIDC provider 등록)로 부여합니다. 같은 OIDC로 GCP WIF 인증도 처리합니다.
- payment-service는 부팅 시 Parameter Store에서 이미지 태그를 조회한 뒤 ECR에서 pull해 실행합니다. 새 버전은 ASG Instance Refresh로 교체합니다.

## 데이터 계층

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

### 클라우드 (AWS · EC2 + kubeadm)

| 항목 | 설정 |
| --- | --- |
| 호스팅 | S3 정적 호스팅 + CloudFront (OAC로 CloudFront만 S3 접근 허용) — Terraform `81-frontend` 스택 |
| 도메인 | `example.com` → CloudFront (도메인 구매 전에는 CloudFront 기본 주소 사용) |
| API | `api.example.com` → ALB (WAF) → 워커 NodePort 30080 → api-gateway |
| 배포 | `npm run build` → `dist/`를 S3에 업로드 → CloudFront 캐시 무효화 (자동화는 CI/CD 단계에서 구성) |
| SPA 라우팅 | `/hotels/1` 같은 경로에서 새로고침해도 `index.html`을 돌려주도록 CloudFront 오류 응답(403·404 → `/index.html`, 200) 설정 필요 |
| 캐시 | `index.html`은 캐시하지 않고, 해시 파일명의 `assets/*`는 길게 캐시 |

- **결정 필요 — 화면에서 API를 부르는 방식**
  - A. CloudFront에 `/api/*` 동작(behavior)을 추가해 ALB로 전달: 화면과 API가 같은 출처라 쿠키·CORS 문제가 없고, 프론트 코드·빌드 변경이 필요 없습니다.
  - B. 빌드 시 `VITE_API_URL=https://api.example.com` 지정 + api-gateway `CORS_ORIGIN` 설정: `example.com`과 `api.example.com`은 같은 사이트라 쿠키는 동작하지만, 도메인 구매 전 CloudFront 기본 주소(`*.cloudfront.net`)를 쓰는 동안에는 다른 사이트가 되어 쿠키가 동작하지 않습니다.

## CI/CD

### 온프레미스
- GitHub에 push된 코드를 GitHub Actions가 온프레미스 GitLab으로 미러링하고, GitLab Runner가 테스트 · 이미지 빌드 · 레지스트리 push · 클러스터 배포를 수행합니다.
- ArgoCD 도입 전 단계이므로 CI가 클러스터에 직접 배포(push 방식)합니다. 배포 상태(이미지 태그 · 환경별 values)는 별도 gitops 레포에 커밋해 두어 ArgoCD 도입 시 그대로 이어받습니다.
- 브랜치별로 develop은 온프레미스(dev), main은 AWS(prod)에 배포합니다. 테스트 · 빌드는 자동으로, 배포는 수동 승인(`when: manual`)으로 실행합니다.
- 파이프라인 흐름

| 단계 | 내용 | 실행 조건 |
| --- | --- | --- |
| 미러링 | GitHub Actions(`mirror-gitlab.yml`)가 Tailscale 임시 노드(`tag:ci`)로 GitLab `team04/hotel`에 같은 브랜치를 force push | develop · main push |
| test | lint · jest(기존 실패로 non-blocking) · `nest build` · `helm lint` | 모든 브랜치 |
| build | kaniko로 이미지 9개(서비스 8개 + 결제 DB 마이그레이션) 빌드 → 후보 태그 `ci-<sha>`로 GitLab Container Registry에 push | develop (그 외는 빌드만) |
| image-test | 파이프라인 전용 DB `ci_<pipeline id>` 생성 → Flyway 적용 → 후보 이미지를 띄워 `GET /health` smoke test | develop |
| push | 통과한 후보를 `crane tag`로 최종 태그 `<sha>`로 승격 (레이어 재업로드 없음) | develop |
| deploy-dev | gitops 레포에 이미지 태그 커밋 → `helm upgrade --install --atomic` → `kubectl rollout status`, 실패 시 태그 커밋 revert | develop, 수동 |
| deploy-prod | EKS(`prod-agent`) 배포 — ECR 인증 · EKS 구축 후 활성화 예정 | main, 수동 (비활성) |

- 같은 환경에 배포가 겹치지 않도록 `resource_group`으로 직렬화합니다.
- 이미지 태그는 커밋 SHA(`$CI_COMMIT_SHORT_SHA`)만 사용하며, `latest`는 Helm 차트가 렌더링 단계에서 거부합니다.
- GitLab 레포 구성

| 프로젝트 | 내용 | 쓰는 주체 |
| --- | --- | --- |
| `team04/hotel` | GitHub 모노레포 미러 (코드, `.gitlab-ci.yml`, Helm 차트), Container Registry | GitHub Actions만 (직접 커밋 금지) |
| `team04/infra/k8s-agents` | GitLab Agent 설정 (`dev-agent`, `prod-agent`, `ci_access`) | Ansible (`gitlab.yml --tags bootstrap`) |
| `team04/infra/backend-gitops` | 환경별 values · 이미지 태그 (`envs/{dev,prod}/values.yaml`) | CI deploy job (태그), 팀원 (환경 값) |

- `ci_access`로 권한을 받는 프로젝트는 agent 설정 프로젝트와 같은 최상위 그룹에 있어야 하므로 모두 `team04` 그룹 아래에 둡니다.
- 클러스터 접근 · 권한

| 항목 | 방식 |
| --- | --- |
| 클러스터 접근 | GitLab Agent for Kubernetes(agentk)의 `ci_access` — kubeconfig를 CI 변수에 저장하지 않음 |
| agent 연결 | agentk(control plane 고정) → KAS(`wss://<gitlab>/-/kubernetes-agent/`, WebSocket) — Tailnet 경유 |
| 권한 범위 | GitLab CE(Free)는 impersonation이 없어 CI 권한 = agentk ServiceAccount 권한 → 차트 기본 cluster-admin을 끄고 `backend` 네임스페이스 Role(`cicd-deployer`)만 부여 |
| 환경 제한 | `dev-agent`는 `environment: dev` job에서만 사용 |
| 이미지 pull | GitLab 그룹 Deploy Token(`read_registry`)으로 만든 imagePullSecret(`gitlab-registry`) |
| 앱 Secret | `backend/.env`를 원본으로 Ansible이 `backend-secrets` 생성 |

- 배포 매니페스트는 모노레포 `backend-deploy/charts/backend` Helm 차트(서비스 8개를 values 목록으로 생성)이며, 모든 Deployment에 `GET /health` 기반 startup · readiness · liveness probe를 둡니다. gRPC 서비스는 `gRPC 포트 + 100` HTTP 포트로 헬스체크합니다.
- 결제 DB 스키마 마이그레이션은 Helm `pre-install` · `pre-upgrade` hook Job(Flyway)으로 분리해, 실패하면 앱 배포 전에 중단되고 `--atomic`으로 롤백됩니다.
- smoke test는 dev DB 서버를 쓰되 파이프라인마다 전용 database(`ci_<id>`)를 만들고 지웁니다. hotel · user · auth · booking 서비스가 `synchronize: true`라 dev DB에 직접 붙으면 스키마가 바뀌기 때문입니다. 전용 계정 `ci_smoke`는 `ci_` 접두사 database에만 권한이 있습니다.
- 결제 DB는 클러스터 · 메인 DB 노드와 분리된 별도 서버에 둘 예정이며, 준비 전까지 dev 클러스터에는 payment-service를 배포하지 않습니다.
- GitLab · KAS · Registry는 `tailscale serve`의 `*.ts.net` 인증서(Let's Encrypt)를 쓰므로 사설 CA 설정 없이 동작합니다. (사설 CA로 바꿀 때만 agentk `kasCaCert` · Runner · containerd `certs.d`에 배포)
- 연결 경로

| 연결 | 경로 | 포트 |
| --- | --- | --- |
| GitHub Actions → GitLab (미러 push) | Tailscale 임시 노드 (`tag:ci`) | 443 |
| Runner → GitLab · Registry | Tailnet | 443, 2222, 5050 |
| Runner → DB VM (smoke test) | Tailnet | 3306, 6379 |
| agentk → KAS | Tailnet (WebSocket) | 443 |
| 노드 → Registry (이미지 pull) | Tailnet | 5050 |

- ArgoCD 도입 시 Application은 multi-source(차트: `team04/hotel`의 `backend-deploy/charts/backend`, values: `team04/infra/backend-gitops`의 `envs/<env>/values.yaml`)로 구성하고, CI deploy job은 태그 커밋까지만 남깁니다.
- 구성 · 실행 절차는 [infra/ansible README 12절](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team04/blob/develop/infra/ansible/README.md)에 정리되어 있습니다.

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
