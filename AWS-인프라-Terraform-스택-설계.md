# AWS 인프라 Terraform 스택 설계

[클라우드 아키텍처 도면](images/Cloud-Architecture-EC2-kubeadm.png)을 Terraform 으로 구축하기 위해
리소스를 **스택(= state 하나를 가진 root module)** 단위로 나누고, 스택 사이의 의존 관계와 apply 순서를 정리한 문서입니다.

- 대상 환경: AWS `us-east-1` 운영(prod) 환경. 개발 환경은 온프레미스라 이 문서 범위가 아닙니다.
- 1단계: 메인 클러스터를 **EC2 + kubeadm** 으로 구축 → 2단계: **EKS** 로 전환 ([7. EKS 전환 대비](#7-eks-전환-대비), [운영환경 EC2 kubeadm → EKS 전환 계획](운영환경-EC2-kubeadm-→-EKS-전환-계획))

---

## 1. 스택 분리 기준

state 하나에 전부 넣으면(Terralith) plan 이 느려지고 작은 실수가 전체 장애로 번집니다.
반대로 리소스마다 스택을 나누면 의존 관계 관리 비용이 더 커집니다. 아래 기준으로 경계를 정했습니다.

| 기준 | 질문 | 적용 예 |
|---|---|---|
| 변경 빈도 | 자주 바뀌는 것과 거의 안 바뀌는 것이 섞여 있는가? | Route53 Zone·인증서(`global`) ↔ 결제 서버(`payment-app`) |
| 영향 범위 | 이 스택이 잘못되면 어디까지 망가지는가? | `network` 는 단독 스택, 데이터는 앱과 분리 |
| 소유·권한 | 도메인이나 필요한 권한이 다른가? | 결제 도메인(`payment-*`)은 메인과 state 자체를 분리 |
| provider / region | provider 가 다르거나 특정 리전 전용인가? | GCP 리소스는 `gcp-llm` 으로 분리 |
| 삭제 정책 | 상시 유지인가, 매일 재생성하는가? | 🔒 상시 유지 / 🔁 매일 재생성 |

> 비용 때문에 AWS 리소스는 **매일 apply / destroy** 합니다. 그래서 "삭제 정책" 이 다른 프로젝트보다 중요한 기준입니다.

---

## 2. 디렉터리 구조

```
infra/terraform/
├── modules/
│   └── vpc/                       # 재사용 모듈 (VPC 3개가 같은 모듈 사용)
└── live/
    ├── bootstrap/                 🔒 state 버킷 (환경 공용이라 번호 없음, 로컬 state)
    └── prod/
        ├── root.hcl               # Terragrunt 공통 설정 (backend · provider 생성, state key 계산)
        ├── 10-global/             🔒
        ├── 11-registry/           🔒
        ├── 12-secrets/            🔒 외부에서 발급한 비밀값 (값 등록 때만 직접 apply)
        ├── 13-frontend/           🔒
        ├── 14-gcp-llm/            🔒
        ├── 15-chatbot-vectors/    🔒
        ├── 20-network/            🔁 ── 여기부터 매일 재생성
        ├── 21-observability-base/ 🔁
        ├── 30-security/           🔁
        ├── 40-cicd/               🔁
        ├── 41-main-data/          🔁
        ├── 42-payment-data/       🔁
        ├── 43-messaging/          🔁
        ├── 44-payment-endpoints/  🔁
        ├── 60-payment-app/        🔁
        ├── 61-payment-mock/       🔁
        ├── 70-main-cluster-kubeadm/ 🔁
        ├── 71-payment-link/       🔁
        ├── 80-main-edge/          🔁
        └── 90-observability-alarms/ 🔁
```

### 번호 규칙

- **십의 자리 = 단계, 일의 자리 = 같은 단계 안의 순번** 입니다. 디렉터리 정렬 순서가 곧 apply 순서입니다.
- **앞자리가 같은 스택은 서로 참조하지 않습니다.** 그래서 병렬로 apply 할 수 있습니다.
  앞자리가 같다고 같은 스택에 의존하거나 같은 흐름에 속한다는 뜻은 아닙니다. 의존 흐름은 [4. 의존 관계](#4-의존-관계)를 보세요.
  - 예: `13-frontend` 는 `10-global` 의 Zone · 인증서가 필요하지만 같은 1x 라 `dependency` 를 쓰지 않고, 도메인 이름으로 data source 조회합니다.
- **스택은 앞자리가 더 작은 스택만 참조할 수 있습니다.** 리뷰할 때 역방향 참조가 있으면 설계 오류입니다.
- 번호는 띄엄띄엄 매깁니다. 같은 단계에 스택이 추가되면 일의 자리만 늘립니다 (예: `45-...`).
- 번호는 "가장 빨리 실행할 수 있는 단계" 가 아니라 계층 기준으로 묶은 것입니다.
  예를 들어 `43-messaging` 은 의존하는 스택이 없어 10번대에서도 실행할 수 있습니다.
- 🔒 상시 유지 스택은 1x 에 모읍니다. 매일 재생성할 수 없는 스택이 생기면 1x 로 옮깁니다 (`13-frontend`, `14-gcp-llm`, `15-chatbot-vectors` 가 그렇게 옮긴 스택입니다).

### state key 규칙

state key 에는 **번호를 넣지 않습니다.** 디렉터리 번호가 바뀌어도 state 는 옮기지 않기 위해서입니다.

| 스택 | state key |
|---|---|
| `live/bootstrap` | 로컬 state (`terraform.tfstate`, 분실 시 `terraform import` 로 복구) |
| `live/prod/20-network` | `prod/network/terraform.tfstate` |
| `live/prod/<번호>-<스택>` | `prod/<스택>/terraform.tfstate` |

스택마다 `backend.tf` · `providers.tf` 를 두지 않고, Terragrunt `root.hcl` 이 디렉터리 이름에서 번호를 뗀 값(`20-network` → `network`)으로 state key · `Stack` 태그를 정해 생성합니다.
AWS 리소스가 없는 `14-gcp-llm` 은 AWS provider 를 생성하지 않고, 자기 `terragrunt.hcl` 에서 Google provider 를 생성합니다.

```hcl
# live/prod/root.hcl (요약)
locals {
  stack          = regex("^\\d+-(.+)$", basename(get_terragrunt_dir()))[0]
  non_aws_stacks = ["gcp-llm"]
}

terraform {
  # 유닛 밖 상대 경로(modules/vpc, 70 의 infra/ansible)가 깨지지 않게 infra/ 전체를 캐시로 복사한다
  source = "${get_repo_root()}/infra//terraform/live/prod/${path_relative_to_include()}"
}

remote_state {
  backend = "s3"
  config = {
    bucket                = "team04-hotel-tfstate"
    key                   = "prod/${local.stack}/terraform.tfstate"
    region                = "us-east-1"
    encrypt               = true
    use_lockfile          = true   # S3 네이티브 락. DynamoDB 락 테이블은 쓰지 않음
    disable_bucket_update = true   # 버킷 설정은 bootstrap 이 관리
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
| `10-global` | 🔒 | Route53 Hosted Zone · ACM 인증서 (`meomulm.click`, 루트 + 와일드카드), 자체 IRSA (OIDC 발급자 S3 + IAM OIDC Provider), 장기 로그 S3 (Object Lock), GitHub Actions OIDC Role (gitops → Parameter Store · KeyValueStore 갱신), 운영 알림 (SNS 토픽 `alerts` · `deploy`, 고객 관리형 KMS 키, AWS Chatbot → Slack, 알람 해소 EventBridge 규칙) |
| `11-registry` | 🔒 | ECR 리포지토리 13개 (backend 서비스 8개 + main · payment migrations + seed + llm-service + n8n) + 빌드 캐시, 결제 서버 release Parameter Store (이미지 태그 + 비밀 아닌 설정 JSON), 서비스별 이미지 태그 Parameter Store |
| `12-secrets` | 🔒 | 외부에서 발급한 비밀값 Secret 5개 (Runner Tailscale OAuth · GitLab 토큰, GitHub App 키, 토스 시크릿 키, 시드 관리자 계정), 토스 클라이언트 키 Parameter Store (공개 키라 String). 값은 스택 디렉터리 `.env`(gitignore) → ephemeral 변수 → write-only |
| `13-frontend` | 🔒 | 사이트 S3 · 객실 사진 S3, CloudFront 1개 (OAC 2개, 버전 경로 변환 Function + KeyValueStore), 루트 · `www` 레코드, 버전 전환 권한 (`10-global` GitHub Actions Role 에 KeyValueStore 갱신만) |
| `14-gcp-llm` | 🔒 | GCP Workload Identity Pool · Provider (메인 클러스터 OIDC 발급자 신뢰), llm-service 서비스 계정 · Vertex AI 권한 |
| `15-chatbot-vectors` | 🔒 | 챗봇 RAG 벡터 저장소 (S3 Vectors 버킷 · 인덱스) |
| `20-network` | 🔁 | VPC 3개 (Main / Payment / Deployment, `modules/vpc`), 서브넷, IGW, NAT (`single_nat_gateway` 토글), 게이트웨이 엔드포인트 (Main S3 · DynamoDB, Payment · Deployment S3), Route53 Resolver DNS Firewall (결제 VPC), Network Firewall (결제 VPC egress, TLS SNI 허용 목록, `enable_payment_network_firewall` 토글), VPC Flow Logs (결제 VPC), 결제 app 서브넷 고정 IP 예약 대역 |
| `21-observability-base` | 🔁 | 메인 클러스터 로그 그룹 (`/team04-hotel/prod/cluster/<네임스페이스>` · `other`) |
| `30-security` | 🔁 | 스택 사이에서 참조되는 Security Group 13개와 SG 규칙 전체 |
| `40-cicd` | 🔁 | GitLab Runner ASG 1대 (Deployment VPC, `m7g.large`), Runner IAM (ECR push `team04-hotel/*` · Runner Secret 조회 · 프론트 사이트 버킷 업로드), Ansible 부트스트랩 버킷 |
| `41-main-data` | 🔁 | Main RDS MariaDB (`db_multi_az` 기본 false, rc.3 에서 true), Valkey (기본 노드 1개, `valkey_num_nodes` 2 이상이면 Replica · 자동 장애 조치), Secrets Manager (접속 정보 · 앱 서명 키), DynamoDB 채팅 테이블 2개 |
| `42-payment-data` | 🔁 | 결제 RDS MariaDB (`db_multi_az` 기본 false, rc.3 에서 true), Secrets Manager (접속 정보) |
| `43-messaging` | 🔁 | SQS FIFO + DLQ (결제 → 메인 결제결과 큐), 큐 정책 |
| `44-payment-endpoints` | 🔁 | 결제 VPC 인터페이스 엔드포인트 10종 (ECR api · dkr, SSM, ssmmessages, ec2messages, SQS, Secrets Manager, Logs, Auto Scaling, SNS), 엔드포인트 정책, S3 게이트웨이 엔드포인트 정책 |
| `60-payment-app` | 🔁 | 결제 서버 ASG + Launch Template (AL2023 Graviton `t4g.small`, 기본 2대, pull agent 배포), 결제 서버 IAM Role, 내부 NLB + VPC Endpoint Service (PrivateLink 제공), 로그 그룹 (`app` · `deploy`) |
| `61-payment-mock` | 🔁 | 부하 테스트용 pg-mock EC2 1대 (결제 app 서브넷 고정 IP, `enable_pg_mock` 토글), IAM Role |
| `70-main-cluster-kubeadm` | 🔁 | Control Plane (AZ a · b · c 별 ASG 1대), 내부 NLB (6443), 워커 ASG (Graviton, user-data join, ELB 헬스체크), Ansible 묶음 S3 버킷, kubeadm 파라미터 (join-token · certificate-key · ca-cert-hash), 노드 IAM, 파드용 IAM Role (자체 IRSA), 워커 종료 drain 경로 (lifecycle hook · EventBridge · SQS → NTH) |
| `71-payment-link` | 🔁 | 메인 VPC 결제 PrivateLink Interface Endpoint (소비자 ENI), private hosted zone `team04-hotel.internal` + 결제 고정 이름 레코드 |
| `80-main-edge` | 🔁 | 인터넷용 ALB + WAF (rate limit · IP reputation · Common · Known bad inputs), Target Group (NodePort 30080), ASG attachment, `api.` 레코드 |
| `90-observability-alarms` | 🔁 | CloudWatch 필수 알람 6개 (결제결과 DLQ, ALB 5xx 비율 · unhealthy, 결제 NLB unhealthy, 결제 배포 실패 · MOCK 배포), 결제 배포 로그 지표 필터 |

### 만들지 않은 스택

| 스택 | 이유 |
|---|---|
| `50-payment-webhook` | 카드 결제는 승인 API 를 동기로 호출하고, 결과 불명은 대사 배치로 처리합니다. 결제 → 메인은 SQS 단방향으로 정해 웹훅 경로를 만들지 않았습니다 |

### 상시 유지(🔒) 스택을 고른 이유

| 스택 | 매일 재생성하지 않는 이유 |
|---|---|
| `10-global` | Hosted Zone 을 다시 만들면 NS 가 바뀌어 도메인 위임을 다시 해야 함. Object Lock 로그 버킷은 잠긴 객체가 남아 있으면 삭제 불가. 알림 토픽 · Chatbot 을 다시 만들면 Slack 연결을 다시 해야 함 |
| `11-registry` | ECR 을 지우면 이미지가 매일 사라짐 |
| `12-secrets` | 외부 비밀값은 사람이 다시 발급 · 등록해야 함 |
| `13-frontend` | 객실 사진과 릴리스별 빌드를 보관함. 버전 포인터(KeyValueStore)가 마지막 릴리스를 가리켜야 함 |
| `14-gcp-llm` | Workload Identity Pool 은 삭제 후 30일 동안 soft-delete 상태라 같은 ID 로 다시 만들 수 없음 |
| `15-chatbot-vectors` | 인덱스 설정(차원 · 거리 · metadata)은 만든 뒤 바꿀 수 없어 `prevent_destroy` 로 보호 |

### Terraform 이 관리하지 않는 것

Terraform 은 **EC2 와 네트워크 계층까지만** 책임집니다. 클러스터 안쪽은 아래 도구가 관리합니다.

| 대상 | 관리 도구 |
|---|---|
| kubeadm init / join, containerd, Calico, CCM, NTH, CP 교체 뒷정리 timer, GitOps pull 배포 agent 설치 | Ansible (`infra/ansible`, 노드 user-data 가 S3 묶음을 받아 실행) |
| Traefik, cert-manager, pod-identity-webhook, External Secrets, backend, fluent-bit 등 클러스터 서비스 | GitOps pull 배포 agent (`gitops_sync`, gitops 레포 `envs/prod` = 모노레포 `infra/gitops/prod`, ArgoCD 도입 전) |
| 결제 서버 · pg-mock 컨테이너 | 인스턴스 안의 pull agent (Parameter Store release → ECR pull · Flyway · 교체) |
| 프론트 버전 전환 | gitops GitHub Actions (`sync-frontend-version` → KeyValueStore) |

---

## 4. 의존 관계

### 스택별 입력 / 출력

| 스택 | 의존 스택 → 받아오는 값 | 내보내는 값 (outputs) |
|---|---|---|
| `bootstrap` | 없음 (로컬 state 유지) | state 버킷 이름 · 리전 |
| `10-global` | 없음 | 도메인 이름, `zone_id`, NS, 인증서 ARN (도메인 없으면 null), 로그 버킷 이름 · ARN, OIDC issuer URL · 버킷 이름, GitHub Actions SSM 동기화 Role 이름, 알림 토픽 이름 (`alerts` · `deploy`), 알림 KMS 키 ID |
| `11-registry` | 없음 | ECR URL, 결제 release 파라미터 이름, 이미지 태그 파라미터 이름 (계정 ID 가 든 ARN 은 output 하지 않음) |
| `12-secrets` | 없음 | Secret 이름, 토스 클라이언트 키 파라미터 이름 |
| `13-frontend` | 없음 (`10-global` Zone · 인증서는 도메인 이름으로 data 조회) | 사이트 URL, 사이트 버킷 이름, 사진 버킷 이름 · 공개 URL, KeyValueStore 이름, CloudFront 배포 ID |
| `14-gcp-llm` | 없음 (OIDC 버킷 이름은 변수 기본값으로 `10-global` 과 맞춤) | GCP 프로젝트 번호, Pool · Provider 이름, audience, 서비스 계정 이메일, credential config (k8s 매니페스트에서 사용) |
| `15-chatbot-vectors` | 없음 | 벡터 버킷 이름, 인덱스 이름 |
| `20-network` | global → 로그 버킷 ARN · 이름 (Flow Logs · Network Firewall flow 로그) | VPC 별 객체 (`main` · `payment` · `deployment`): VPC ID · CIDR, 계층별 · AZ 별 서브넷 ID, 라우트 테이블 ID, NAT 공인 IP / 결제는 게이트웨이 엔드포인트 ID · app 고정 IP 대역 추가 |
| `21-observability-base` | 없음 | 클러스터 로그 그룹 이름 |
| `30-security` | network → VPC ID 3개 | SG ID 전부 (`sg_ids`: Main ALB · 워커 · CP · 내부 NLB · DB · Valkey · PrivateLink ENI, 결제 NLB · 앱 · DB · VPCE · pg-mock, Runner) |
| `40-cicd` | frontend → 사이트 버킷 이름 (빌드 업로드)<br>network → Deployment VPC<br>security → Runner SG<br>(12-secrets Secret · 11-registry 저장소는 이름 규칙으로 IAM ARN 생성 — 의존 없음) | Runner Role 이름, ASG 이름 |
| `41-main-data` | network → Main DB 서브넷<br>security → Main DB SG, Valkey SG | RDS · Valkey endpoint · 포트, DB 이름, Secret 이름 (main_db · main_valkey · backend_app), DynamoDB 테이블 이름 |
| `42-payment-data` | network → Payment DB 서브넷<br>security → 결제 DB SG<br>(결제 서버 Role 은 이름 규칙으로 Secret 정책에 넣음 — 의존 없음) | RDS endpoint · 포트, DB 이름, Secret 이름 |
| `43-messaging` | 없음 (SQS 는 리전 리소스, 큐 정책은 Role 이름 규칙으로) | 큐 이름 (URL · ARN 은 받는 쪽이 이름으로 만듦) |
| `44-payment-endpoints` | network → Payment VPC · App 서브넷 · S3 게이트웨이 엔드포인트 ID<br>security → VPCE SG | 없음 (`60` · `61` 은 순서만 의존 — 부팅 때 엔드포인트 사용) |
| `60-payment-app` | global → 배포 알림 토픽 이름, 알림 KMS 키 ID<br>network → Payment VPC 객체<br>security → 결제 앱 SG, 결제 NLB SG<br>payment-data → Secret 이름 (부팅 때 마이그레이션하므로 RDS 가 먼저 있어야 함)<br>messaging → 큐 이름 (결제결과 발행)<br>payment-endpoints → 순서만<br>(ECR · release 파라미터 · 토스 Secret 은 이름 규칙으로 IAM ARN 생성 — 의존 없음) | **VPC endpoint service name**, gRPC 포트, ASG 이름, NLB · Target Group ARN suffix, 배포 로그 그룹 이름 |
| `61-payment-mock` | network → Payment app-a 서브넷, 고정 IP 대역<br>security → pg-mock SG<br>payment-endpoints → 순서만 | pg-mock URL (결제 서버 `PG_MOCK_SERVICE_URL`) |
| `70-main-cluster-kubeadm` | global → OIDC issuer URL · 버킷 이름 (자체 IRSA), 로그 버킷 이름 (Fluent Bit), 배포 알림 토픽 이름 · KMS 키 ID (gitops-sync)<br>frontend → 사진 버킷 이름 (hotel-service · seed 쓰기)<br>chatbot-vectors → 벡터 버킷 · 인덱스 이름 (llm-service 조회 · llm-ingest 쓰기)<br>network → Main VPC 객체<br>observability-base → 클러스터 로그 그룹 이름<br>security → 워커 SG, CP SG, 내부 NLB SG<br>main-data → Secret 이름 (ESO), DynamoDB 테이블 이름 (chat-bot-service)<br>messaging → 큐 이름 (booking-service 소비)<br>(ECR pull 은 워커 Role 이 `team04-hotel/*` 패턴으로 — registry 의존 없음) | kube-apiserver 내부 endpoint, CP ASG 이름, 워커 ASG 이름 |
| `71-payment-link` | network → Main VPC, 워커 서브넷 (결제 NLB 와 같은 AZ a · b)<br>security → PrivateLink ENI SG<br>payment-app → endpoint service name, gRPC 포트 | 결제 고정 주소 `payment.team04-hotel.internal:3004` (gitops `PAYMENT_SERVICE_HOST`) |
| `80-main-edge` | global → 도메인 이름 · zone · 인증서 (`api.` 도메인, null 이면 HTTP 만), 로그 버킷 이름 (ALB 액세스 로그)<br>network → Main VPC 객체 (public 서브넷)<br>security → ALB SG<br>main-cluster → 워커 ASG 이름 | ALB DNS, API URL, ALB · Target Group ARN suffix |
| `90-observability-alarms` | global → 알람 토픽 이름<br>messaging → 큐 이름<br>payment-app → NLB · Target Group ARN suffix, 배포 로그 그룹 이름<br>main-edge → ALB · Target Group ARN suffix | 없음 |

### 의존 그래프

```mermaid
flowchart LR
  global[10-global]
  fe[13-frontend]
  vec[15-chatbot-vectors]
  network[20-network]
  obs[21-observability-base]
  sec[30-security]
  cicd[40-cicd]
  mdata[41-main-data]
  pdata[42-payment-data]
  msg[43-messaging]
  pend[44-payment-endpoints]
  papp[60-payment-app]
  mock[61-payment-mock]
  cluster[70-main-cluster-kubeadm]
  link[71-payment-link]
  edge[80-main-edge]
  alarms[90-observability-alarms]

  global --> network & papp & cluster & edge & alarms
  fe --> cicd & cluster
  vec --> cluster
  network --> sec
  sec --> cicd & mdata & pdata & pend & papp & mock & cluster & link & edge
  pend -. 순서 · 사설 DNS .-> papp & mock
  pdata --> papp
  msg --> papp & cluster & alarms
  obs --> cluster
  papp -- endpoint service --> link
  papp --> alarms
  mdata --> cluster
  cluster --> edge
  edge --> alarms
```

> `11-registry` · `12-secrets` 는 다른 스택이 이름 규칙으로만 참조해 그래프에서 뺐습니다. `14-gcp-llm` 은 다른 스택과 `dependency` 가 없습니다 (OIDC 버킷 이름을 변수 기본값으로 맞춤).
> `network` 를 직접 참조하는 화살표(`40` · `41` · `42` · `44` · `60` · `61` · `70` · `71` · `80`)는 `security` 를 거치는 것으로 단순화했습니다.

### 주요 의존 흐름

```
결제:  20-network → 30-security → 42-payment-data · 43-messaging · 44-payment-endpoints → 60-payment-app
                                  44-payment-endpoints → 61-payment-mock
메인:  20-network → 30-security → 41-main-data → 70-main-cluster-kubeadm → 80-main-edge → 90-observability-alarms
       13-frontend · 15-chatbot-vectors · 21-observability-base → 70-main-cluster-kubeadm
연결:  60-payment-app ─(VPC endpoint service)→ 71-payment-link   (70 과 병렬, 70 은 60 · 71 을 기다리지 않음)
알람:  43-messaging · 60-payment-app · 80-main-edge → 90-observability-alarms
```

### 스택 간 값 전달

- Terragrunt `dependency` 블록으로 상위 스택의 output 을 읽어 변수로 넘깁니다 (`terraform_remote_state` 는 쓰지 않습니다).
- 순서만 필요하고 값은 받지 않을 때는 `dependencies` 블록을 씁니다 (`60` · `61` → `44`).
- 하위 스택이 상위 스택의 내부 구조를 알지 않도록 **꼭 필요한 값만 output 으로 공개** 합니다.
- 계정 ID 가 든 ARN 은 output 하지 않고 이름만 공개합니다. 받는 쪽이 `data.aws_caller_identity` 로 ARN 을 만듭니다 (로그에 계정 ID 가 찍히지 않게).
- 🔁 스택을 참조할 때는 `mock_outputs` 를 둡니다 (`init` · `validate` · `plan` · `destroy` 에서만 허용). 인프라가 내려가 있어도 plan · validate · destroy 를 돌릴 수 있습니다. 🔒 스택은 항상 떠 있어 mock 없이 실제 output 을 읽습니다.

---

## 5. apply / destroy 순서

```
bootstrap                                                        🔒 최초 1회
10-global  11-registry  12-secrets  13-frontend  14-gcp-llm  15-chatbot-vectors
                                                                 🔒 최초 1회, 이후 변경 시에만 (12-secrets 는 값 등록 때만 직접 apply)
─────────────────────────────── 매일 재생성 ───────────────────────────────
20-network   21-observability-base
30-security
40-cicd   41-main-data   42-payment-data   43-messaging   44-payment-endpoints
60-payment-app   61-payment-mock
70-main-cluster-kubeadm   71-payment-link
80-main-edge
90-observability-alarms
```

- **매일 apply:** `terragrunt run --all apply` — `dependency` 를 따라 순서가 정해지고, 의존이 없는 스택은 병렬로 돕니다 (대체로 `20` → `90`)
- **매일 destroy:** `terragrunt run --all destroy` — 역순
- 🔒 스택은 `exclude` 로 빠집니다.
  - `10` · `11` · `13` · `14` · `15`: destroy 에서만 빠짐 (`actions = ["destroy"]`). plan · apply 에는 포함되어 변경이 있으면 함께 반영됩니다.
  - `12-secrets`: plan · apply · destroy 모두에서 빠짐 (`actions = ["all"]`, 값이 있어야 plan 할 수 있음).
  - `bootstrap` 은 `live/prod` 밖이라 `run --all` 대상이 아닙니다.
- 일부만 올릴 때는 `--filter '<스택>...'`(그 스택과 의존 스택)로 고릅니다. 예: 결제 서버 · PrivateLink 검증은 `--filter './71-payment-link...' --filter './61-payment-mock...' --filter './70-main-cluster-kubeadm...'` (40 · 80 제외).

---

## 6. 설계 규칙

### 순환 참조를 끊는 규칙

| 문제 | 규칙 |
|---|---|
| 워커 SG → Main DB SG 처럼 스택을 넘나드는 SG 참조 | SG 와 SG 규칙은 **`30-security` 에서만** 만든다 ([보안 그룹 계층 설계](보안-그룹-계층-설계)) |
| 앱은 로그 그룹이 필요하고, 알람은 앱 리소스 이름이 필요함 | 수집 기반(`21-observability-base`)은 앞, 알람(`90-observability-alarms`)은 맨 뒤 |
| 결제 서버(`60`)를 새 이미지로 바꾸려면 Runner(`40`)가 결제 리소스를 알아야 할 것처럼 보임 | Runner 에 결제 쪽 권한을 주지 않는다. 결제 서버가 Parameter Store release(`11-registry`)를 보고 스스로 갱신(pull agent)하고, release 는 gitops merge 후 GitHub Actions(OIDC)만 쓴다 |
| 인터페이스 엔드포인트는 SG 가 필요한데 SG 는 `30-security` 에서만 만들고, `20-network` 는 `30` 을 참조할 수 없음 | 엔드포인트를 **`44-payment-endpoints`** 로 분리 (SG 가 필요 없는 DNS Firewall 은 `20-network` 에 둠) |
| SQS 큐 정책, ASG ↔ Target Group 연결, KeyValueStore 갱신 권한 | 두 리소스를 잇는 리소스(정책, attachment, association)는 **사용하는 쪽 스택** 에 둔다 (예: `13-frontend` 가 `10-global` Role 에 KeyValueStore 권한을 붙임) |
| 🔁 스택이 매일 다시 만드는 Role 을 🔒 리소스 정책이 허용해야 함 (알림 토픽, Secret) | Role ARN principal 대신 고정 이름 + `aws:PrincipalArn` 조건으로 허용한다 (다시 만든 Role 은 내부 ID 가 달라짐) |
| 같은 1x 끼리 값이 필요함 (`13` ← `10` Zone · 인증서) | `dependency` 대신 이름으로 data source 조회 |

### 매일 재생성을 위한 설정

| 대상 | 설정 | 이유 |
|---|---|---|
| Secrets Manager | `recovery_window_in_days = 0` | 복구 대기 기간 때문에 같은 이름으로 다시 만들 때 충돌 |
| RDS | `skip_final_snapshot = true`, `deletion_protection = false` | destroy 실패 방지 |
| 재생성 계층의 S3 (`40` · `70` Ansible 묶음 버킷), Route53 private zone (`71`) | `force_destroy = true` | 객체 · 레코드가 남아 있으면 destroy 실패 |
| NAT Gateway | `single_nat_gateway` (VPC 당 1개) | 개발 기간 비용 절감 |
| Network Firewall | `enable_payment_network_firewall` (기본 false, rc.3 전에 true) | 엔드포인트 시간당 비용 절감 |
| 🔒 상시 유지 리소스 | `prevent_destroy = true` | 실수로 지우는 것 방지 |

### 비밀값

비밀값은 state 에 남기지 않습니다.

| 종류 | 방식 |
|---|---|
| 매일 새로 만드는 값 (DB 비밀번호 · Valkey 토큰 · JWT 키) | `ephemeral "aws_secretsmanager_random_password"` → write-only(`*_wo`). 값을 쓰는 리소스와 Secret 을 같은 스택에 둔다 (`41-main-data`, `42-payment-data`) |
| 외부에서 발급한 값 (Tailscale · GitLab · 토스 · GitHub App · 시드 관리자) | 🔒 `12-secrets`. 스택 디렉터리 `.env`(gitignore, 운영 값만 — 다른 디렉터리 개발 설정을 읽지 않음)를 Terragrunt 가 읽어 ephemeral 변수로 → `secret_string_wo` + version 변수 |
| 공통 | 고정 이름 Secret (`team04-hotel/prod/<이름>`), 리소스 정책으로 읽는 Role · apply 주체만 허용 |

### 공통 컨벤션

- 모든 스택은 provider 의 `default_tags` 로 `Project`, `Environment`, `Stack`, `ManagedBy` 태그를 붙입니다.
  IAM 태그 조건에 쓰는 리소스에는 `Service` 태그를 추가합니다. 시작 템플릿으로 띄운 인스턴스 · 볼륨에는 `default_tags` 가 붙지 않아 직접 넣습니다.
- Terraform `>= 1.11`, AWS provider `~> 6.0` 으로 고정하고 `.terraform.lock.hcl` 은 커밋합니다.
- 모듈은 처음부터 만들지 않고, **두 번 이상 반복되는 패턴** 부터 `modules/` 로 추출합니다. 지금은 VPC 하나뿐입니다.
- 모듈 안에 모듈을 깊게 중첩하지 않습니다.
- 모든 terraform 명령은 `AWS_PROFILE=team04` 로 실행합니다. (기본 프로필은 다른 계정)
- 노드 접속은 SSM Session Manager 로 합니다 (22 포트, 키 페어 없음).

### 도메인

도메인 `meomulm.click` 을 운영 계정의 Route53 에서 구매했고, `10-global` 의 변수 기본값으로 둡니다 (`enable_certificate = true`).
다른 사람이 apply 해도 같은 결과가 나오도록 tfvars 가 아닌 기본값에 둡니다.

| 단계 | 설정 | 생성되는 것 |
|---|---|---|
| 도메인 없이 | `domain_name = null` | Zone · 인증서 없음. 도메인 관련 output 은 null |
| 도메인 설정 | `domain_name` 설정 | Hosted Zone (운영 계정에서 구매하면 자동 생성된 Zone 을 `terraform import`) |
| NS 가 Zone 을 가리킨 뒤 | `enable_certificate = true` | ACM 인증서 (루트 + 와일드카드) + DNS 검증 레코드 |

- 절차는 `10-global/dns.tf` 상단 주석을 따릅니다.
- 도메인 output 을 쓰는 `80-main-edge` 는 값이 null 이면 HTTP(80) 로만 동작하고 HTTPS 리스너 · DNS 레코드를 만들지 않습니다.

### 장기 로그 버킷

`10-global` 의 로그 버킷 하나에 prefix 로 나눠 저장합니다. Object Lock GOVERNANCE 7일, 90일 뒤 삭제.

| prefix | 쓰는 주체 | 권한 |
|---|---|---|
| `app-logs/` | Fluent Bit (메인 클러스터 `app-logs/main-cluster/`), CloudWatch Logs 와 동시 전송 | 각 스택의 IAM Role (s3 output 에 `send_content_md5 true` 필요) |
| `vpc-flow-logs/` | VPC Flow Logs (`20-network`, 결제 VPC) | 버킷 정책 (`delivery.logs.amazonaws.com`) |
| `network-firewall/` | 결제 VPC Network Firewall flow 로그 (`20-network`) | 버킷 정책 (`delivery.logs.amazonaws.com`) |
| `alb/` | ALB 액세스 로그 (`80-main-edge`) | 버킷 정책 (ELB 서비스 계정) |

버킷 정책은 버킷당 하나라 여러 스택이 나눠 가질 수 없으므로, 로그 전달 서비스 권한은 `10-global` 에서 미리 열어 둡니다.

### 만들지 않는 리소스 · 함께 쓰는 리소스

운영 계정을 다른 팀과 공유하므로 계정 단위 리소스는 만들지 않습니다.

| 리소스 | 처리 | 이유 |
|---|---|---|
| CloudTrail | 만들지 않음 | 계정 전체 활동을 기록하는 리소스 |
| AWS Budgets | 만들지 않음 | 계정 전체 비용이 집계되고, 태그 필터용 비용 할당 태그 활성화 권한이 없음 |
| GitHub OIDC 공급자 | 이미 있으면 그대로 신뢰 (`create_github_oidc_provider = false`) | URL 이 고정이라 계정에 하나만 만들 수 있음. 다른 팀 Role 도 같은 공급자를 씀 |

---

## 7. EKS 전환 대비

전환할 때 바뀌는 스택을 **`70-main-cluster-*` 와 `80-main-edge` 두 개로 제한** 하는 것이 목표입니다.
진행 순서, 구성 결정과 이유는 [운영환경 EC2 kubeadm → EKS 전환 계획](운영환경-EC2-kubeadm-→-EKS-전환-계획) 에 정리합니다.

| 지금 (kubeadm) | EKS 전환 후 | 미리 해둘 것 |
|---|---|---|
| `70-main-cluster-kubeadm`: CP ASG ×3, 내부 NLB, 워커 ASG | `72-main-cluster-eks`: EKS + Managed Node Group (`71` 은 `71-payment-link` 가 사용) | 두 스택을 나란히 띄우고 `80` 리스너 가중치로 트래픽을 옮기는 블루/그린 전환 |
| CP 서브넷, CP SG | 필요 없음 | `20-network` 의 `enable_control_plane_subnets` 로 CP 서브넷을 끔 (구현됨). CP SG 는 `30-security` 에서 정리 |
| 자체 IRSA (S3 OIDC) | EKS Pod Identity | 파드 IAM 권한 정책을 모듈로 분리해 두고 신뢰 정책만 교체 |
| `80-main-edge` 가 ALB 와 Target Group (instance, NodePort) 관리 | `80` 이 ALB 와 ip 타입 Target Group 을 계속 관리하고, AWS Load Balancer Controller 는 TargetGroupBinding 으로 파드 IP 만 등록 | ALB · WAF · 인증서 · Route53 은 `80` 에 그대로 두고 Target Group 만 추가 |
| 서브넷 태그 없음 | `kubernetes.io/role/elb`, `kubernetes.io/role/internal-elb` 필요 | `20-network` 의 `main_public_subnet_tags` · `main_worker_subnet_tags` 변수 (구현됨) |

다른 스택(data, payment, messaging, cicd, observability)은 **클러스터 종류를 몰라도 되게** 작성합니다.
`71-payment-link` 도 클러스터가 아니라 Main VPC · 워커 서브넷 · 워커 SG 만 참조하므로 전환해도 그대로입니다 (EKS 노드 SG 가 바뀌면 M13 출처만 조정).
클러스터에서 받는 값은 워커 SG ID, 노드 / 파드 Role ARN 으로 제한합니다.

---

## 8. 구현 순서

실제로 구현한 순서입니다.

1. `bootstrap` apply (로컬 state 유지, 분실 시 `terraform import` 로 복구)
2. Terragrunt `root.hcl` (backend · provider 생성)
3. `10-global` (도메인 없이 시작, 이후 `meomulm.click` 구매 · 인증서), `11-registry`
4. `modules/vpc` + `20-network` (EKS 서브넷 태그 변수, CP 토글, NAT 개수 토글, Network Firewall 토글 포함)
5. `30-security`
6. **수직 경로 하나 완성:** `70-main-cluster-kubeadm` (최소 구성) → `80-main-edge` 까지 연결해 ALB → 워커 NodePort 요청 확인
7. 매일 재생성 시작 (apply / destroy 소요 시간, 실패 사례 기록)
8. 확장: `41-main-data` → `43-messaging` → `40-cicd` (`12-secrets` 포함) → `42-payment-data` · `44-payment-endpoints` → `60-payment-app` · `61-payment-mock` · `71-payment-link` → `13-frontend` → `14-gcp-llm` · `15-chatbot-vectors` → `21-observability-base` · `90-observability-alarms`
9. `70` 운영 자동화: CP 교체 자동화, 워커 수명주기 (drain · Node 정리 · 헬스체크)
