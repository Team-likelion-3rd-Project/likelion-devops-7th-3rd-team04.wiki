# AWS 인프라 Terraform 스택 설계

[클라우드 아키텍처 도면](images/Cloud-Architecture-EC2-kubeadm.png)을 Terraform 으로 구축하기 위해
리소스를 **스택(= state 하나를 가진 root module)** 단위로 나누고, 스택 사이의 의존 관계와 apply 순서를 정리한 문서입니다.

- 대상 환경: AWS `us-east-1` 운영(prod) 환경. 개발 환경은 온프레미스라 이 문서 범위가 아닙니다.
- 1단계: 메인 클러스터를 **EC2 + kubeadm** 으로 구축 → 2단계: **EKS** 로 전환 ([7. EKS 전환 대비](#7-eks-전환-대비))

---

## 1. 스택 분리 기준

state 하나에 전부 넣으면(Terralith) plan 이 느려지고 작은 실수가 전체 장애로 번집니다.
반대로 리소스마다 스택을 나누면 의존 관계 관리 비용이 더 커집니다. 아래 기준으로 경계를 정했습니다.

| 기준 | 질문 | 적용 예 |
|---|---|---|
| 변경 빈도 | 자주 바뀌는 것과 거의 안 바뀌는 것이 섞여 있는가? | Route53 Zone·인증서(`global`) ↔ Lambda 코드(`payment-webhook`) |
| 영향 범위 | 이 스택이 잘못되면 어디까지 망가지는가? | `network` 는 단독 스택, 데이터는 앱과 분리 |
| 소유·권한 | 도메인이나 필요한 권한이 다른가? | 결제 도메인(`payment-*`)은 메인과 state 자체를 분리 |
| provider / region | provider 가 다르거나 특정 리전 전용인가? | GCP 리소스는 `gcp-llm` 으로 분리 |
| 삭제 정책 | 상시 유지인가, 매일 재생성하는가? | 🔒 상시 유지 / 🔁 매일 재생성 |

> 비용 때문에 AWS 리소스는 **매일 apply / destroy** 합니다. 그래서 "삭제 정책" 이 다른 프로젝트보다 중요한 기준입니다.

---

## 2. 디렉터리 구조

```
infra/terraform/
├── modules/                       # 재사용 모듈 (vpc, rds, sqs-with-dlq, asg, k8s-node, privatelink ...)
└── live/
    ├── bootstrap/                 🔒 state 버킷 (환경 공용이라 번호 없음)
    └── prod/
        ├── root.hcl               # Terragrunt 공통 설정 (backend · provider 생성, state key 계산)
        ├── 10-global/             🔒
        ├── 11-registry/           🔒
        ├── 12-secrets/            🔒 외부에서 발급한 비밀값 (값 등록 때만 직접 apply)
        ├── 20-network/            🔁 ── 여기부터 매일 재생성
        ├── 21-observability-base/ 🔁
        ├── 30-security/           🔁
        ├── 40-cicd/               🔁
        ├── 41-main-data/          🔁
        ├── 42-payment-data/       🔁
        ├── 43-messaging/          🔁
        ├── 44-payment-endpoints/  🔁
        ├── 50-payment-webhook/    🔁
        ├── 60-payment-app/        🔁
        ├── 61-payment-mock/       🔁
        ├── 70-main-cluster-kubeadm/ 🔁
        ├── 71-payment-link/       🔁
        ├── 80-main-edge/          🔁
        ├── 81-frontend/           🔁
        ├── 82-gcp-llm/            🔁
        └── 90-observability-alarms/ 🔁
```

### 번호 규칙

- **십의 자리 = 단계, 일의 자리 = 같은 단계 안의 순번** 입니다. 디렉터리 정렬 순서가 곧 apply 순서입니다.
- **앞자리가 같은 스택은 서로 참조하지 않습니다.** 그래서 병렬로 apply 할 수 있습니다.
  앞자리가 같다고 같은 스택에 의존하거나 같은 흐름에 속한다는 뜻은 아닙니다. 의존 흐름은 [4. 의존 관계](#4-의존-관계)를 보세요.
- **스택은 앞자리가 더 작은 스택만 참조할 수 있습니다.** 리뷰할 때 역방향 참조가 있으면 설계 오류입니다.
- 번호는 띄엄띄엄 매깁니다. 같은 단계에 스택이 추가되면 일의 자리만 늘립니다 (예: `45-...`).
- 번호는 "가장 빨리 실행할 수 있는 단계" 가 아니라 계층 기준으로 묶은 것입니다.
  예를 들어 `43-messaging` 은 의존하는 스택이 없어 10번대에서도 실행할 수 있습니다.

### state key 규칙

state key 에는 **번호를 넣지 않습니다.** 디렉터리 번호가 바뀌어도 state 는 옮기지 않기 위해서입니다.

| 스택 | state key |
|---|---|
| `live/bootstrap` | `bootstrap/terraform.tfstate` |
| `live/prod/20-network` | `prod/network/terraform.tfstate` |
| `live/prod/<번호>-<스택>` | `prod/<스택>/terraform.tfstate` |

스택마다 `backend.tf` · `providers.tf` 를 두지 않고, Terragrunt `root.hcl` 이 디렉터리 이름에서 번호를 뗀 값(`20-network` → `network`)으로 state key · `Stack` 태그를 정해 생성합니다.

```hcl
# live/prod/root.hcl (요약)
locals {
  stack = regex("^\\d+-(.+)$", basename(get_terragrunt_dir()))[0]
}

remote_state {
  backend = "s3"
  config = {
    bucket       = "team04-hotel-tfstate"
    key          = "prod/${local.stack}/terraform.tfstate"
    region       = "us-east-1"
    encrypt      = true
    use_lockfile = true   # S3 네이티브 락. DynamoDB 락 테이블은 쓰지 않음
  }
}
```

```bash
cd infra/terraform/live/prod
terragrunt run --all plan      # 전체 (의존 순서대로)
cd 20-network && terragrunt plan   # 스택 하나
```

---

## 3. 스택 목록

🔒 상시 유지 (destroy 하지 않음) / 🔁 매일 재생성

| 스택 | 수명 | 주요 리소스 |
|---|---|---|
| `bootstrap` | 🔒 | Terraform state S3 버킷 (버저닝, 암호화, HTTPS 강제) |
| `10-global` | 🔒 | Route53 Hosted Zone·ACM 인증서 (도메인 구매 후 활성화), 자체 IRSA (OIDC 발급자 S3 + IAM OIDC Provider), 장기 로그 S3 (Object Lock) |
| `11-registry` | 🔒 | ECR 리포지토리 (backend 서비스 8개 + main · payment migrations, 빌드 캐시), 결제 서버용 이미지 태그 Parameter Store |
| `12-secrets` | 🔒 | 외부에서 발급한 비밀값 Secret (Runner Tailscale OAuth · GitLab 토큰, GitHub App 키, 토스 시크릿 키). 값은 스택 디렉터리 `.env`(gitignore) → ephemeral 변수 → write-only |
| `20-network` | 🔁 | VPC 3개 (Main / Payment / Deployment), 서브넷, IGW, NAT, 게이트웨이 엔드포인트 (S3·DynamoDB), Route53 Resolver DNS Firewall (결제 VPC), Network Firewall (결제 VPC egress, TLS SNI 허용 목록, 토글), VPC Flow Logs (결제 VPC), 결제 app 서브넷 고정 IP 예약 대역 (subnet CIDR reservation) |
| `21-observability-base` | 🔁 | Amazon Managed Prometheus workspace, SNS → Slack, CloudWatch Log Group, X-Ray |
| `30-security` | 🔁 | 스택 사이에서 참조되는 Security Group 과 SG 규칙 전체 |
| `40-cicd` | 🔁 | GitLab Runner ASG 1대 (Deployment VPC, Graviton), Runner IAM (ECR push `team04-hotel/*` · Runner Secret 조회), Ansible 부트스트랩 버킷 |
| `41-main-data` | 🔁 | Main RDS MariaDB (운영 Multi-AZ. 개발 기간은 `db_multi_az = false` 로 Single-AZ, rc.3 에서 기본값 true), Valkey (기본 노드 1개, `valkey_num_nodes` 2 이상이면 Replica · 자동 장애 조치), Secrets Manager (접속 정보 · 앱 서명 키), DynamoDB 채팅 테이블 |
| `42-payment-data` | 🔁 | 결제 RDS MariaDB (운영 Multi-AZ. 개발 기간은 `db_multi_az = false` 로 Single-AZ, rc.3 에서 기본값 true), Secrets Manager (접속 정보) |
| `43-messaging` | 🔁 | SQS FIFO + DLQ (메인 ↔ 결제 결제결과 큐) |
| `44-payment-endpoints` | 🔁 | 결제 VPC 인터페이스 엔드포인트 8종 (ECR api · dkr, SSM, ssmmessages, ec2messages, SQS, Secrets Manager, Logs), 엔드포인트 정책, S3 게이트웨이 엔드포인트 정책 |
| `50-payment-webhook` | 🔁 | WAF, API Gateway (REST), Lambda (VPC 안), SQS Standard + DLQ |
| `60-payment-app` | 🔁 | 결제 서버 ASG + Launch Template (AL2023 Graviton, 기본 1대), 결제 서버 IAM Role, 내부 NLB + VPC Endpoint Service (PrivateLink 제공) |
| `61-payment-mock` | 🔁 | 부하 테스트용 pg-mock EC2 1대 (결제 app 서브넷 고정 IP, 토글), IAM Role |
| `70-main-cluster-kubeadm` | 🔁 | Control Plane EC2 ×3 (AZ a·b·c), 내부 NLB (6443), 워커 ASG (Graviton, user-data join), Ansible 묶음 S3 버킷, kubeadm 파라미터(join-token · certificate-key · ca-cert-hash), CP user-data 부트스트랩, 파드용 IAM Role (자체 IRSA) |
| `71-payment-link` | 🔁 | 메인 VPC 결제 PrivateLink Interface Endpoint (소비자 ENI), private hosted zone `team04-hotel.internal` + 결제 고정 이름 레코드 |
| `80-main-edge` | 🔁 | 인터넷용 ALB + WAF, Target Group (NodePort 30080), ASG attachment, `api.` 레코드 |
| `81-frontend` | 🔁 | 정적 호스팅 S3, CloudFront (OAC), 루트 도메인 레코드 |
| `82-gcp-llm` | 🔁 | Cloud Run (llm-service), Vertex AI 권한, Workload Identity Federation Pool |
| `90-observability-alarms` | 🔁 | CloudWatch 알람 (ASG, ALB, RDS, SQS / DLQ, Lambda, API Gateway), AMP 알람 규칙 |

### Terraform 이 관리하지 않는 것

Terraform 은 **EC2 와 네트워크 계층까지만** 책임집니다. 클러스터 안쪽은 아래 도구가 관리합니다.

| 대상 | 관리 도구 |
|---|---|
| kubeadm init / join 세부 설정, containerd, Calico | Ansible (`infra/ansible`) |
| Traefik, ESO, pod-identity-webhook, backend 등 클러스터 서비스 | GitOps pull 배포 agent (gitops 레포 `envs/prod`, ArgoCD 도입 전) |

---

## 4. 의존 관계

### 스택별 입력 / 출력

| 스택 | 의존 스택 → 받아오는 값 | 내보내는 값 (outputs) |
|---|---|---|
| `bootstrap` | 없음 (로컬 state 유지) | 버킷 이름 |
| `10-global` | 없음 | `zone_id`·인증서 ARN (us-east-1 하나로 CloudFront·ALB·API GW 공용, 도메인 구매 전 null), OIDC issuer URL, OIDC provider ARN, 로그 버킷 이름·ARN |
| `11-registry` | 없음 | ECR URL, 이미지 태그 파라미터 이름 (계정 ID 가 든 ARN 은 output 하지 않음) |
| `12-secrets` | 없음 | Secret 이름 |
| `20-network` | global → 로그 버킷 ARN · 이름 (Flow Logs · Network Firewall flow 로그) | VPC ID·CIDR, 계층별 서브넷 ID (public / firewall / worker / cp / lb / app / db / runner), 라우트 테이블 ID, 게이트웨이 엔드포인트 ID, 결제 app 고정 IP 대역 |
| `21-observability-base` | 없음 | AMP endpoint·ARN, SNS 토픽 ARN, Log Group 이름 |
| `30-security` | network → VPC ID, CIDR | SG ID 전부 (ALB, 워커, CP, 내부 NLB, Main DB, Valkey, PrivateLink ENI, 결제 NLB, 결제 앱, 결제 DB, pg-mock, Lambda, Runner, VPCE) |
| `40-cicd` | network → Deployment runner 서브넷<br>security → Runner SG<br>(12-secrets Secret · 11-registry 저장소는 이름 규칙으로 IAM ARN 생성 — 의존 없음) | Runner Role 이름, ASG 이름 |
| `41-main-data` | network → Main DB 서브넷<br>security → Main DB SG, Valkey SG | RDS·Valkey endpoint, Secret 이름 (main_db · main_valkey · backend_app), DynamoDB 테이블 이름 |
| `42-payment-data` | network → Payment DB 서브넷<br>security → 결제 DB SG<br>(결제 서버 Role 은 이름 규칙으로 Secret 정책에 넣음 — 의존 없음) | RDS endpoint, Secret 이름 |
| `43-messaging` | 없음 (SQS 는 리전 리소스, 큐 정책은 Role 이름 규칙으로) | 큐 이름 (URL · ARN 은 받는 쪽이 이름으로 만듦) |
| `44-payment-endpoints` | network → Payment VPC · App 서브넷 · S3 게이트웨이 엔드포인트 ID<br>security → VPCE SG | 없음 (`60` · `61` 은 순서만 의존 — 부팅 때 엔드포인트 사용) |
| `50-payment-webhook` | global → 인증서, zone (`pay-webhook` 도메인, null 이면 기본 주소 사용)<br>network → Payment App 서브넷<br>security → Lambda SG | 웹훅 큐 ARN·URL, API GW ID, Lambda 이름 |
| `60-payment-app` | network → Payment VPC, App / LB 서브넷<br>security → 결제 앱 SG, 결제 NLB SG<br>payment-data → Secret 이름 (부팅 때 마이그레이션하므로 RDS 가 먼저 있어야 함)<br>messaging → 큐 이름 (결제결과 발행)<br>payment-endpoints → 순서만<br>(ECR · 이미지 태그 · 토스 Secret 은 이름 규칙으로 IAM ARN 생성 — 의존 없음)<br>관측 이슈에서 추가: observability-base → AMP remote write endpoint, global → 로그 버킷 ARN (Fluent Bit) | **VPC endpoint service name**, gRPC 포트, ASG 이름 |
| `61-payment-mock` | network → Payment app-a 서브넷, 고정 IP 대역<br>security → pg-mock SG<br>payment-endpoints → 순서만 | pg-mock URL (결제 서버 `PG_MOCK_SERVICE_URL`) |
| `70-main-cluster-kubeadm` | global → OIDC issuer (자체 IRSA), 로그 버킷 ARN (Fluent Bit 쓰기 권한)<br>network → Worker / CP 서브넷<br>security → 워커 SG, CP SG, 내부 NLB SG<br>main-data → Secret 이름 (ESO 용 IAM)<br>messaging → 큐 이름 (inbox 소비)<br>(ECR pull 은 워커 Role 이 `team04-hotel/*` 패턴으로 — registry 의존 없음)<br>observability-base → AMP ARN (Grafana SigV4 조회) | 워커 ASG 이름, 워커 SG / Role ARN |
| `71-payment-link` | network → Main VPC, 워커 서브넷 (결제 NLB 와 같은 AZ a · b)<br>security → PrivateLink ENI SG<br>payment-app → endpoint service name, gRPC 포트 | 결제 고정 이름 `payment.team04-hotel.internal:3004` (gitops `PAYMENT_SERVICE_HOST`) |
| `80-main-edge` | global → 인증서, zone (`api.` 도메인, null 이면 HTTP 만), 로그 버킷 이름 (ALB 액세스 로그)<br>network → Public 서브넷<br>security → ALB SG<br>main-cluster → 워커 ASG 이름 | ALB ARN·DNS |
| `81-frontend` | global → zone, us-east-1 인증서 (null 이면 CloudFront 기본 주소 사용) | CloudFront 배포 ID, S3 버킷 이름 |
| `82-gcp-llm` | global → OIDC issuer URL (WIF 신뢰) | Cloud Run URL, WIF provider 이름 (k8s 매니페스트에서 사용) |
| `90-observability-alarms` | 위 스택 대부분 → ASG / ALB / RDS / SQS / Lambda / API GW 식별자<br>observability-base → SNS 토픽 | 없음 |

### 의존 그래프

```mermaid
flowchart LR
  global[10-global]
  registry[11-registry]
  network[20-network]
  obs[21-observability-base]
  sec[30-security]
  cicd[40-cicd]
  mdata[41-main-data]
  pdata[42-payment-data]
  msg[43-messaging]
  pend[44-payment-endpoints]
  hook[50-payment-webhook]
  papp[60-payment-app]
  mock[61-payment-mock]
  cluster[70-main-cluster-kubeadm]
  link[71-payment-link]
  edge[80-main-edge]
  fe[81-frontend]
  gcp[82-gcp-llm]

  global --> network & hook & cluster & edge & fe & gcp
  network --> sec & pend
  sec --> cicd & mdata & pdata & pend & hook & papp & mock & cluster & link & edge
  pend -. 순서 · 사설 DNS .-> hook & papp & mock
  pdata --> papp
  msg --> papp & cluster
  obs --> papp & cluster
  papp -- endpoint service --> link
  mdata --> cluster
  cluster --> edge
```

> `90-observability-alarms` 는 거의 모든 스택을 참조하므로 그래프에서 뺐습니다. `11-registry` · `12-secrets` 는 다른 스택이 이름 규칙으로만 참조해 그래프에서 뺐습니다. `network` 를 직접 참조하는 화살표도 `security` 를 거치는 것으로 단순화했습니다. `obs` 화살표는 관측 이슈에서 추가할 예정입니다.

### 주요 의존 흐름

```
결제:  20-network → 30-security → 42-payment-data · 43-messaging · 44-payment-endpoints → 60-payment-app
                                  44-payment-endpoints → 61-payment-mock
메인:  20-network → 30-security → 41-main-data → 70-main-cluster-kubeadm → 80-main-edge
연결:  60-payment-app ─(VPC endpoint service)→ 71-payment-link   (70 과 병렬, 70 은 60 · 71 을 기다리지 않음)
웹훅:  44-payment-endpoints → 50-payment-webhook   (배포 후 과제. 60 은 50 에 의존하지 않음)
```

### 스택 간 값 전달

- Terragrunt `dependency` 블록으로 상위 스택의 output 을 읽어 변수로 넘깁니다 (`terraform_remote_state` 는 쓰지 않습니다).
- 하위 스택이 상위 스택의 내부 구조를 알지 않도록 **꼭 필요한 값만 output 으로 공개** 합니다.
- 계정 ID 가 든 ARN 은 output 하지 않고 이름만 공개합니다. 받는 쪽이 `data.aws_caller_identity` 로 ARN 을 만듭니다 (로그에 계정 ID 가 찍히지 않게).
- 🔁 스택을 참조할 때는 `mock_outputs` 를 둡니다. 인프라가 내려가 있어도 plan · validate · destroy 를 돌릴 수 있습니다. 🔒 스택은 항상 떠 있어 mock 없이 실제 output 을 읽습니다.

---

## 5. apply / destroy 순서

```
bootstrap                                  🔒 최초 1회
10-global   11-registry   12-secrets       🔒 최초 1회, 이후 변경 시에만 (12-secrets 는 값 등록 때만 직접 apply)
─────────────────────── 매일 재생성 ───────────────────────
20-network   21-observability-base
30-security
40-cicd   41-main-data   42-payment-data   43-messaging   44-payment-endpoints
50-payment-webhook
60-payment-app   61-payment-mock
70-main-cluster-kubeadm   71-payment-link
80-main-edge   81-frontend   82-gcp-llm
90-observability-alarms
```

- **매일 apply:** `terragrunt run --all apply` — `dependency` 를 따라 순서가 정해지고, 의존이 없는 스택은 병렬로 돕니다 (대체로 `20` → `90`)
- **매일 destroy:** `terragrunt run --all destroy` — 역순 (🔒 스택은 `exclude` 로 빠짐)
- `bootstrap`, `10-global`, `11-registry`, `12-secrets` 는 destroy 하지 않습니다.
  - Hosted Zone 을 다시 만들면 NS 가 바뀌어 도메인 위임을 다시 해야 합니다.
  - Object Lock 이 걸린 로그 버킷은 잠긴 객체가 남아 있으면 삭제할 수 없습니다.
  - ECR 을 지우면 이미지가 매일 사라집니다.
  - 외부 비밀값은 사람이 다시 발급 · 등록해야 합니다.
- `12-secrets` 는 `run --all` 의 plan · apply · destroy 에서 모두 빠집니다 (값이 있어야 plan 할 수 있음).
- 일부만 올릴 때는 `--filter '<스택>...'`(그 스택과 의존 스택)로 고릅니다. 예: 결제 서버 · PrivateLink 검증은 `--filter './71-payment-link...' --filter './61-payment-mock...' --filter './70-main-cluster-kubeadm...'` (40 · 80 제외).

---

## 6. 설계 규칙

### 순환 참조를 끊는 규칙

| 문제 | 규칙 |
|---|---|
| 워커 SG → Main DB SG 처럼 스택을 넘나드는 SG 참조 | SG 와 SG 규칙은 **`30-security` 에서만** 만든다 ([보안 그룹 계층 설계](보안-그룹-계층-설계)) |
| 앱은 AMP endpoint 가 필요하고, 알람은 앱 리소스 이름이 필요함 | 수집 인프라(`21-observability-base`)는 앞, 알람(`90-observability-alarms`)은 맨 뒤 |
| 결제 서버(`60`)를 새 이미지로 바꾸려면 Runner(`40`)가 결제 리소스를 알아야 할 것처럼 보임 | Runner 에 결제 쪽 권한을 주지 않는다. 결제 서버가 Parameter Store 태그(`11-registry`)를 보고 스스로 갱신(pull agent)하고, 태그는 gitops merge 후 GitHub Actions(OIDC)만 쓴다 |
| 인터페이스 엔드포인트는 SG 가 필요한데 SG 는 `30-security` 에서만 만들고, `20-network` 는 `30` 을 참조할 수 없음 | 엔드포인트를 **`44-payment-endpoints`** 로 분리 (SG 가 필요 없는 DNS Firewall 은 `20-network` 에 둠) |
| SQS 큐 정책, ASG ↔ Target Group 연결 | 두 리소스를 잇는 리소스(정책, attachment, association)는 **사용하는 쪽 스택** 에 둔다 |

### 매일 재생성을 위한 설정

| 대상 | 설정 | 이유 |
|---|---|---|
| Secrets Manager | `recovery_window_in_days = 0` | 복구 대기 기간 때문에 같은 이름으로 다시 만들 때 충돌 |
| RDS | `skip_final_snapshot = true`, `deletion_protection = false` | destroy 실패 방지 |
| 재생성 계층의 S3 (프론트 버킷 등) | `force_destroy = true` | 객체가 남아 있으면 destroy 실패 |
| NAT Gateway | VPC 당 1개로 줄이는 토글 변수 | 개발 기간 비용 절감 |
| 🔒 상시 유지 리소스 | `prevent_destroy = true` | 실수로 지우는 것 방지 |

### 비밀값

비밀값은 state 에 남기지 않습니다.

| 종류 | 방식 |
|---|---|
| 매일 새로 만드는 값 (DB 비밀번호 · Valkey 토큰 · JWT 키) | `ephemeral "aws_secretsmanager_random_password"` → write-only(`*_wo`). 값을 쓰는 리소스와 Secret 을 같은 스택에 둔다 (`41-main-data`) |
| 외부에서 발급한 값 (Tailscale · GitLab · 토스 · GitHub App) | 🔒 `12-secrets`. 스택 디렉터리 `.env`(gitignore, 운영 값만 — 다른 디렉터리 개발 설정을 읽지 않음)를 Terragrunt 가 읽어 ephemeral 변수로 → `secret_string_wo` + version 변수 |
| 공통 | 고정 이름 Secret (`team04-hotel/prod/<이름>`), 리소스 정책으로 읽는 Role · apply 주체만 허용 |

### 공통 컨벤션

- 모든 스택은 provider 의 `default_tags` 로 `Project`, `Environment`, `Stack`, `ManagedBy` 태그를 붙입니다.
  IAM 태그 조건에 쓰는 리소스에는 `Service` 태그를 추가합니다.
- Terraform `>= 1.11`, AWS provider `~> 6.0` 으로 고정하고 `.terraform.lock.hcl` 은 커밋합니다.
- 모듈은 처음부터 만들지 않고, **두 번 이상 반복되는 패턴** 부터 `modules/` 로 추출합니다. (VPC, RDS, SQS + DLQ, ASG)
- 모듈 안에 모듈을 깊게 중첩하지 않습니다.
- 모든 terraform 명령은 `AWS_PROFILE=team04` 로 실행합니다. (기본 프로필은 다른 계정)

### 도메인 없이 운영하기

도메인은 아직 구매하지 않았으므로 `10-global` 의 Hosted Zone·인증서는 변수로 켜고 끕니다.

| 단계 | 설정 | 생성되는 것 |
|---|---|---|
| 도메인 구매 전 | 기본값 (`domain_name = null`) | Zone·인증서 없음. 도메인 관련 output 은 null |
| 도메인 구매 후 | `domain_name` 설정 | Hosted Zone |
| NS 가 Zone 을 가리킨 뒤 | `enable_certificate = true` | ACM 인증서 + DNS 검증 레코드 |

- 운영 계정에서 구매하면 자동 생성된 Zone 을 `terraform import` 로 가져오고(NS 변경 없음), 다른 계정에서 구매하면 등록 계정의 이름 서버를 이 Zone 의 NS 로 바꿉니다. 절차는 `10-global/dns.tf` 상단 주석을 따릅니다.
- 도메인 output 을 쓰는 스택(`50`, `80`, `81`)은 값이 null 이면 AWS 기본 주소로 동작하고 HTTPS 리스너·DNS 레코드를 만들지 않습니다.

### 장기 로그 버킷

`10-global` 의 로그 버킷 하나에 prefix 로 나눠 저장합니다. Object Lock GOVERNANCE 7일, 90일 뒤 삭제.

| prefix | 쓰는 주체 | 권한 |
|---|---|---|
| `app-logs/` | Fluent Bit (메인 클러스터 · 결제 EC2), CloudWatch Logs 와 동시 전송 | 각 스택의 IAM Role (s3 output 에 `send_content_md5 true` 필요) |
| `vpc-flow-logs/` | VPC Flow Logs (`20-network`) | 버킷 정책 (`delivery.logs.amazonaws.com`) |
| `network-firewall/` | 결제 VPC Network Firewall flow 로그 (`20-network`) | 버킷 정책 (`delivery.logs.amazonaws.com`) |
| `alb/` | ALB 액세스 로그 (`80-main-edge`) | 버킷 정책 (ELB 서비스 계정) |

버킷 정책은 버킷당 하나라 여러 스택이 나눠 가질 수 없으므로, 로그 전달 서비스 권한은 `10-global` 에서 미리 열어 둡니다.

### 만들지 않는 리소스

운영 계정을 다른 팀과 공유하므로 계정 단위 리소스는 만들지 않습니다.

| 리소스 | 이유 |
|---|---|
| CloudTrail | 계정 전체 활동을 기록하는 리소스 |
| AWS Budgets | 계정 전체 비용이 집계되고, 태그 필터용 비용 할당 태그 활성화 권한이 없음 |

---

## 7. EKS 전환 대비

전환할 때 바뀌는 스택을 **`70-main-cluster-*` 와 `80-main-edge` 두 개로 제한** 하는 것이 목표입니다.
진행 순서, 구성 결정과 이유는 [EKS 전환 계획](EKS-전환-계획) 에 정리합니다.

| 지금 (kubeadm) | EKS 전환 후 | 미리 해둘 것 |
|---|---|---|
| `70-main-cluster-kubeadm`: CP EC2, 내부 NLB, 워커 ASG | `72-main-cluster-eks`: EKS + Managed Node Group (`71` 은 `71-payment-link` 가 사용) | 두 스택을 나란히 띄우고 `80` 리스너 가중치로 트래픽을 옮기는 블루/그린 전환 |
| CP 서브넷, CP SG | 필요 없음 | `20-network`, `30-security` 에서 CP 리소스를 변수 하나로 켜고 끔 |
| 자체 IRSA (S3 OIDC) | EKS Pod Identity | 파드 IAM 권한 정책을 모듈로 분리해 두고 신뢰 정책만 교체 |
| `80-main-edge` 가 ALB 와 Target Group (instance, NodePort) 관리 | `80` 이 ALB 와 ip 타입 Target Group 을 계속 관리하고, AWS Load Balancer Controller 는 TargetGroupBinding 으로 파드 IP 만 등록 | ALB · WAF · 인증서 · Route53 은 `80` 에 그대로 두고 Target Group 만 추가 |
| 서브넷 태그 없음 | `kubernetes.io/role/elb`, `kubernetes.io/role/internal-elb` 필요 | `modules/vpc` 에 서브넷 태그 변수를 미리 열어 둠 |

다른 스택(data, payment, messaging, cicd, observability)은 **클러스터 종류를 몰라도 되게** 작성합니다.
`71-payment-link` 도 클러스터가 아니라 Main VPC · 워커 서브넷 · 워커 SG 만 참조하므로 전환해도 그대로입니다 (EKS 노드 SG 가 바뀌면 M13 출처만 조정).
클러스터에서 받는 값은 워커 SG ID, 노드 / 파드 Role ARN 으로 제한합니다.

---

## 8. 구현 순서

1. `bootstrap` apply (로컬 state 유지, 분실 시 `terraform import` 로 복구)
2. `live/prod/backend.hcl` 추가 (이후 Terragrunt `root.hcl` 로 대체)
3. `10-global` (도메인 없이), `11-registry`
4. `modules/vpc` + `20-network` (EKS 서브넷 태그 변수, CP 토글, NAT 개수 토글, Network Firewall 경유 선택 입력 포함)
5. `30-security`
6. **수직 경로 하나 완성:** `70-main-cluster-kubeadm` (최소 구성) → `80-main-edge` 까지 연결해 ALB → 워커 NodePort 요청 확인
7. 매일 재생성 시작 (apply / destroy 소요 시간, 실패 사례 기록)
8. `41-main-data` → `43-messaging` → `40-cicd` (`12-secrets` 포함) → `42-payment-data` · `44-payment-endpoints` → `60-payment-app` · `61-payment-mock` · `71-payment-link` → `81-frontend` → `82-gcp-llm` → `21` / `90` observability 순으로 확장. `50-payment-webhook` 은 배포 후 과제 (카드 결제는 승인 API 동기 호출, 결과 불명은 대사 배치)

