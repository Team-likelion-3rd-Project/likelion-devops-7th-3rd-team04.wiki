# AWS 인프라 Terraform 스택 설계

[클라우드 아키텍처 도면 (2단계 EKS)](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team04/blob/develop/docs/images/cloud-architecture-EKS.png)을 Terraform 으로 구축하기 위해
리소스를 **스택(= state 하나를 가진 root module)** 단위로 나누고, 스택 사이의 의존 관계와 apply 순서를 정리한 문서입니다.

- 대상 환경: AWS `us-east-1` 운영(prod) 환경. 개발 환경은 온프레미스라 이 문서 범위가 아닙니다.
- 1단계: 메인 클러스터를 **EC2 + kubeadm** 으로 구축 → 2단계: **EKS** 로 전환 (**2026-11-03 전환 완료**, [7. EKS 전환](#7-eks-전환), [운영환경 EC2 kubeadm → EKS 전환 계획](운영환경-EC2-kubeadm-→-EKS-전환-계획))
- 지금 메인 클러스터는 `72-main-cluster-eks` 이고, `70-main-cluster-kubeadm` 은 실행에서 빠져 있습니다 (코드 삭제는 정리 대기). 1단계 도면은 [cloud-architecture-EC2-kubeadm.png](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team04/blob/develop/docs/images/cloud-architecture-EC2-kubeadm.png) 입니다.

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
│   └── vpc/                       # 재사용 모듈 (VPC 2개가 같은 모듈 사용)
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
        ├── 41-main-data/          🔁
        ├── 42-payment-data/       🔁
        ├── 43-messaging/          🔁
        ├── 44-payment-endpoints/  🔁
        ├── 50-payment-webhook/    🔁
        ├── 51-pod-roles/          🔁
        ├── 60-payment-app/        🔁
        ├── 61-payment-mock/       🔁
        ├── 70-main-cluster-kubeadm/ ⛔ 사용 중단 (EKS 전환 후 exclude, 코드 삭제 대기)
        ├── 71-payment-link/       🔁
        ├── 72-main-cluster-eks/   🔁
        ├── 73-load-generator/     🔁 (부하 테스트 때만 켬)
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
| `10-global` | 🔒 | Route53 Hosted Zone · ACM 인증서 (`meomulm.click`, 루트 + 와일드카드), 자체 IRSA (OIDC 발급자 S3 + IAM OIDC Provider — kubeadm 전용, 정리 대기), 장기 로그 S3 (Object Lock), GitHub Actions OIDC Role (gitops → Parameter Store · KeyValueStore 갱신), 운영 알림 (SNS 토픽 `alerts` · `deploy`, 고객 관리형 KMS 키, AWS Chatbot → Slack, 알람 해소 EventBridge 규칙) |
| `11-registry` | 🔒 | ECR 리포지토리 13개 (backend 서비스 8개 + main · payment migrations + seed + llm-service + n8n), 결제 서버 release Parameter Store (이미지 태그 + 비밀 아닌 설정 JSON), 서비스별 이미지 태그 Parameter Store |
| `12-secrets` | 🔒 | 외부에서 발급한 비밀값 Secret 4개 (GitHub App 키, 토스 시크릿 키, 시드 관리자 계정, Grafana admin 계정), 토스 클라이언트 키 Parameter Store (공개 키라 String). 값은 스택 디렉터리 `.env`(gitignore) → ephemeral 변수 → write-only |
| `13-frontend` | 🔒 | 사이트 S3 · 객실 사진 S3, CloudFront 1개 (OAC 2개, 버전 경로 변환 Function + KeyValueStore), 루트 · `www` 레코드, 버전 전환 권한 (`10-global` GitHub Actions Role 에 KeyValueStore 갱신만) |
| `14-gcp-llm` | 🔒 | GCP Workload Identity Pool · Provider 2개 (EKS 용 AWS Provider `main-cluster-aws` — 파드 Role `llm-service` · `llm-ingest` 신뢰 / kubeadm 용 OIDC Provider `main-cluster` — 자체 발급자 신뢰, 정리 대기), llm-service 서비스 계정 · Vertex AI 권한 |
| `15-chatbot-vectors` | 🔒 | 챗봇 RAG 벡터 저장소 (S3 Vectors 버킷 · 인덱스) |
| `20-network` | 🔁 | VPC 2개 (Main / Payment, `modules/vpc`), 서브넷, IGW, NAT (`single_nat_gateway` — 기본 false = AZ 별 NAT), 게이트웨이 엔드포인트 (Main S3 · DynamoDB, Payment S3), Route53 Resolver DNS Firewall (결제 VPC), Network Firewall (결제 VPC egress, TLS SNI 허용 목록, `enable_payment_network_firewall` 기본 true), VPC Flow Logs (결제 VPC), 결제 app 서브넷 고정 IP 예약 대역 |
| `21-observability-base` | 🔁 | 메인 클러스터 로그 그룹 (`/team04-hotel/prod/cluster/<네임스페이스>` · `other`) |
| `30-security` | 🔁 | 스택 사이에서 참조되는 Security Group 14개와 SG 규칙 전체 |
| `41-main-data` | 🔁 | Main RDS MariaDB (`db.t4g.medium`, `db_multi_az` 기본 true), Valkey (`valkey_num_nodes` 기본 2 — Replica · 자동 장애 조치), Secrets Manager (접속 정보 · 앱 서명 키), DynamoDB 채팅 테이블 2개 |
| `42-payment-data` | 🔁 | 결제 RDS MariaDB (`db.t4g.micro`, `db_multi_az` 기본 true), Secrets Manager (접속 정보) |
| `43-messaging` | 🔁 | SQS FIFO + DLQ (결제 → 메인 결제결과 큐), 큐 정책 |
| `44-payment-endpoints` | 🔁 | 결제 VPC 인터페이스 엔드포인트 10종 (ECR api · dkr, SSM, ssmmessages, ec2messages, SQS, Secrets Manager, Logs, Auto Scaling, SNS), 엔드포인트 정책, S3 게이트웨이 엔드포인트 정책 |
| `50-payment-webhook` | 🔁 | 토스 웹훅 수신: API Gateway HTTP API (`pay-webhook.<도메인>` 사용자 지정 도메인, 기본 execute-api 주소 끔, 스로틀링), Lambda (Node.js 22, 결제 VPC app 서브넷, 코드는 백엔드 `lambda/index.mjs`), SQS 표준 큐 + DLQ (payment-service 가 polling), 큐 정책 |
| `51-pod-roles` | 🔁 | 메인 클러스터 파드 IAM Role 11개 (external-secrets, booking · hotel · chat-bot · llm-service, seed, llm-ingest, deploy-notify, fluent-bit, alertmanager, grafana)와 권한 정책. Role 하나에 신뢰 2개 (EKS Pod Identity + 자체 IRSA — IRSA statement 는 정리 대기) |
| `60-payment-app` | 🔁 | 결제 서버 ASG + Launch Template (AL2023 x86_64 `t3a.small`, 기본 2대, pull agent 배포), 결제 서버 IAM Role, 내부 NLB + VPC Endpoint Service (PrivateLink 제공), 로그 그룹 (`app` · `deploy`) |
| `61-payment-mock` | 🔁 | 부하 테스트용 pg-mock EC2 1대 (결제 app 서브넷 고정 IP, `enable_pg_mock` 토글), IAM Role |
| `70-main-cluster-kubeadm` | ⛔ | **사용 중단 (2026-11-03 EKS 전환 후 `exclude` + `no_run`, 코드 삭제 대기).** Control Plane (AZ a · b · c 별 ASG 1대), 내부 NLB (6443), 워커 ASG (amd64 `t3a.large`, user-data join, ELB 헬스체크), Ansible 묶음 S3 버킷, kubeadm 파라미터 (join-token · certificate-key · ca-cert-hash), 노드 IAM, 파드용 IAM Role (자체 IRSA), 워커 종료 drain 경로 (lifecycle hook · EventBridge · SQS → NTH) |
| `71-payment-link` | 🔁 | 메인 VPC 결제 PrivateLink Interface Endpoint (소비자 ENI), private hosted zone `team04-hotel.internal` + 결제 고정 이름 레코드 |
| `72-main-cluster-eks` | 🔁 | EKS 클러스터 1.35 (API endpoint public + private, public 은 작업자 IP/32 만, Access Entry 명시), 관리형 애드온 5개 (vpc-cni · kube-proxy · eks-pod-identity-agent · coredns · aws-ebs-csi-driver), Managed Node Group 4개 (AL2023 amd64 `t3a.large` unlimited — `platform-a` · `platform-b` AZ 별 1대 고정 + taint, `app-a` · `app-b` AZ 별 1~3대, Cluster Autoscaler), 파드 Role 연결 (Pod Identity Association), EKS 전용 Role (LB Controller · EBS CSI · Cluster Autoscaler), ArgoCD 설치 · root 앱 (helm provider), destroy 뒤 Prometheus EBS 정리 |
| `73-load-generator` | 🔁 | 부하 테스트용 k6 EC2 1대 (Main public 서브넷, EIP, `enable_load_generator` 기본 false), WAF rate limit 예외 대상 IP output |
| `80-main-edge` | 🔁 | 인터넷용 ALB + WAF (rate limit · IP reputation · Common · Known bad inputs, 부하 생성기 IP 는 rate limit 예외), ip 타입 Target Group (Traefik 파드 `:8000`, 대상 등록은 클러스터 안 TargetGroupBinding), `api.` · `grafana.` 레코드 |
| `90-observability-alarms` | 🔁 | CloudWatch 알람 — 메인 ALB 5xx 비율 · Target Group 별 unhealthy, 결제결과 DLQ, 웹훅 DLQ · Lambda 오류 · API 5xx, 결제 NLB unhealthy, 결제 배포 실패 · MOCK 배포, 결제 지표 유실 · 알림 실패, RDS (CPU · 메모리 · 저장 공간 · 연결 수, 메인 · 결제), Valkey (메모리 · eviction · 연결 수), EC2 초과 크레딧 과금. 결제 배포 로그 지표 필터 |

### 웹훅 스택(`50`)을 나중에 만든 이유

처음에는 `50-payment-webhook` 을 만들지 않았습니다. 카드 결제는 승인 API 를 동기로 호출하고, 결과 불명은 대사 배치로 처리하면 된다고 봤기 때문입니다.
이후 토스가 보내는 결제 상태 변경 웹훅을 받으려고 수신 경로를 추가했습니다 (LDP-206, 2026-11-02).

| 선택지 | 판단 |
|---|---|
| A. 메인 ALB → api-gateway → gRPC → payment-service | 웹훅이 메인 클러스터를 거쳐, 메인 장애가 결제 수신에 번지고 결제 격리 원칙에 어긋남 — 기각 |
| **B. API Gateway → Lambda(결제 VPC) → SQS → payment-service (선택)** | 메인 VPC 를 거치지 않음. payment-service 가 큐를 polling 해 `pg_webhook_inbox` 에 넣고, **토스 조회 API 로 재확인한 뒤** 처리하므로 위조 웹훅은 그 단계에서 걸러짐 |

- 매일 재생성 스택이라 내려가 있는 동안의 웹훅은 토스 재전송(최대 7회, 약 3일 19시간)에 의존합니다. 200 을 응답한 뒤 큐에 남은 메시지는 destroy 하면 사라지므로 **destroy 전에 큐 · DLQ 가 비었는지 확인**합니다.
- HTTP API 는 WAF 를 붙일 수 없어 API Gateway 스로틀링으로 요청량을 제한합니다 (넘으면 429 → 토스 재전송).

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

Terraform 은 **클러스터 · 노드 그룹 · 애드온과 ArgoCD 설치까지만** 책임집니다. 클러스터 안쪽은 아래 도구가 관리합니다.

| 대상 | 관리 도구 |
|---|---|
| ArgoCD 설치 · root 앱(`prod-apps`) 생성 | Terraform helm provider (`72-main-cluster-eks`, apply 를 실행한 PC 에서 API endpoint 로 연결) |
| (kubeadm 시기) kubeadm init / join, containerd, Calico, CCM, NTH, CP 교체 뒷정리 timer, ArgoCD 설치 | Ansible (`infra/ansible`, 노드 user-data 가 S3 묶음을 받아 실행) — EKS 전환 후 사용하지 않음, 역할 삭제는 정리 대기 |
| Traefik, cert-manager, AWS Load Balancer Controller, Cluster Autoscaler, External Secrets, backend, fluent-bit, kube-prometheus-stack 등 클러스터 서비스 | ArgoCD (root 앱이 gitops 레포 `main` 의 `envs/prod` root 차트 = 모노레포 `infra/gitops/prod` 를 렌더링해 앱별 Application 생성, `order` 순 sync-wave) |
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
| `14-gcp-llm` | 없음 (OIDC 버킷 이름 · 파드 Role 이름은 변수 기본값으로 `10-global` · `51-pod-roles` 와 맞춤) | GCP 프로젝트 번호, Pool · Provider 이름, audience, 서비스 계정 이메일, credential config (k8s 매니페스트에서 사용) |
| `15-chatbot-vectors` | 없음 | 벡터 버킷 이름, 인덱스 이름 |
| `20-network` | global → 로그 버킷 ARN · 이름 (Flow Logs · Network Firewall flow 로그) | VPC 별 객체 (`main` · `payment`): VPC ID · CIDR, 계층별 · AZ 별 서브넷 ID, 라우트 테이블 ID, NAT 공인 IP / 결제는 게이트웨이 엔드포인트 ID · app 고정 IP 대역 추가 |
| `21-observability-base` | 없음 | 클러스터 로그 그룹 이름 |
| `30-security` | network → VPC ID 2개 | SG ID 전부 (`sg_ids`: Main ALB · 워커 · CP · 내부 NLB · DB · Valkey · PrivateLink ENI, 결제 NLB · 앱 · DB · VPCE · pg-mock) |
| `41-main-data` | network → Main DB 서브넷<br>security → Main DB SG, Valkey SG | RDS · Valkey endpoint · 포트, DB 이름, Secret 이름 (main_db · main_valkey · backend_app), DynamoDB 테이블 이름 |
| `42-payment-data` | network → Payment DB 서브넷<br>security → 결제 DB SG<br>(결제 서버 Role 은 이름 규칙으로 Secret 정책에 넣음 — 의존 없음) | RDS endpoint · 포트, DB 이름, Secret 이름 |
| `43-messaging` | 없음 (SQS 는 리전 리소스, 큐 정책은 Role 이름 규칙으로) | 큐 이름 (URL · ARN 은 받는 쪽이 이름으로 만듦) |
| `44-payment-endpoints` | network → Payment VPC · App 서브넷 · S3 게이트웨이 엔드포인트 ID<br>security → VPCE SG | 없음 (`60` · `61` 은 순서만 의존 — 부팅 때 엔드포인트 사용) |
| `51-pod-roles` | global → OIDC issuer URL (IRSA 신뢰, 정리 대기), 로그 버킷 이름 (Fluent Bit), 알림 토픽 이름 · KMS 키 ID (deploy-notify · Alertmanager), 결제 AMP 워크스페이스 ID (Grafana)<br>frontend → 사진 버킷 이름 (hotel-service · seed 쓰기)<br>chatbot-vectors → 벡터 버킷 · 인덱스 이름 (llm-service 조회 · llm-ingest 쓰기)<br>observability-base → 클러스터 로그 그룹 이름<br>main-data → Secret 이름 (ESO), DynamoDB 테이블 이름 (chat-bot-service)<br>messaging → 큐 이름 (booking-service 소비) | `pod_role_bindings` (Role 이름 · 네임스페이스 · ServiceAccount, ARN 은 output 하지 않음) |
| `50-payment-webhook` | global → 도메인 이름 · zone · 인증서 (`pay-webhook.` 사용자 지정 도메인)<br>network → Payment app 서브넷 (Lambda)<br>security → Lambda SG<br>(결제 서버 Role 은 이름 규칙으로 큐 정책에 넣음 — 의존 없음) | 큐 이름 (webhook · webhook_dlq), Lambda 함수 이름 · API ID (90 알람), 웹훅 URL (토스 개발자센터 등록용) |
| `60-payment-app` | global → 배포 알림 토픽 이름, 알림 KMS 키 ID<br>network → Payment VPC 객체<br>security → 결제 앱 SG, 결제 NLB SG<br>payment-data → Secret 이름 (부팅 때 마이그레이션하므로 RDS 가 먼저 있어야 함)<br>messaging → 큐 이름 (결제결과 발행)<br>payment-webhook → 웹훅 큐 이름 (수신 권한 · 큐 URL 생성)<br>payment-endpoints → 순서만<br>(ECR · release 파라미터 · 토스 Secret 은 이름 규칙으로 IAM ARN 생성 — 의존 없음) | **VPC endpoint service name**, gRPC 포트, ASG 이름, NLB · Target Group ARN suffix, 배포 로그 그룹 이름 |
| `61-payment-mock` | network → Payment app-a 서브넷, 고정 IP 대역<br>security → pg-mock SG<br>payment-endpoints → 순서만 | pg-mock URL (결제 서버 `PG_MOCK_SERVICE_URL`) |
| `70-main-cluster-kubeadm` (⛔ 사용 중단) | global → OIDC issuer URL · 버킷 이름 (자체 IRSA), 로그 버킷 이름 (Fluent Bit), 배포 알림 토픽 이름 · KMS 키 ID (deploy-notify)<br>frontend → 사진 버킷 이름 (hotel-service · seed 쓰기)<br>chatbot-vectors → 벡터 버킷 · 인덱스 이름 (llm-service 조회 · llm-ingest 쓰기)<br>network → Main VPC 객체<br>observability-base → 클러스터 로그 그룹 이름<br>security → 워커 SG, CP SG, 내부 NLB SG<br>main-data → Secret 이름 (ESO), DynamoDB 테이블 이름 (chat-bot-service)<br>messaging → 큐 이름 (booking-service 소비)<br>(ECR pull 은 워커 Role 이 `team04-hotel/*` 패턴으로 — registry 의존 없음) | kube-apiserver 내부 endpoint, CP ASG 이름, 워커 ASG 이름 |
| `71-payment-link` | network → Main VPC, 워커 서브넷 (결제 NLB 와 같은 AZ a · b)<br>security → PrivateLink ENI SG<br>payment-app → endpoint service name, gRPC 포트 | 결제 고정 주소 `payment.team04-hotel.internal:3004` (gitops `PAYMENT_SERVICE_HOST`) |
| `72-main-cluster-eks` | network → Main VPC ID, 워커 서브넷 (전체 · AZ 별)<br>security → 워커 SG (노드에 클러스터 SG 와 함께 붙임)<br>pod-roles → `pod_role_bindings` (Pod Identity Association)<br>(`80` 의 Target Group 은 이름 변수로 맞춤 — TargetGroupBinding 이 클러스터 안에서 조회, 의존 없음) | 클러스터 이름, 노드 그룹 이름 (AZ 별 platform · app) |
| `73-load-generator` | global → 로그 버킷 이름 (결과 업로드)<br>network → Main public 서브넷<br>security → 부하 생성기 SG | WAF 예외 CIDR (`waf_exempt_cidrs`, 꺼져 있으면 빈 목록), 인스턴스 ID |
| `80-main-edge` | global → 도메인 이름 · zone · 인증서 (`api.` 도메인, null 이면 HTTP 만), 로그 버킷 이름 (ALB 액세스 로그)<br>network → Main VPC 객체 (public 서브넷)<br>security → ALB SG<br>load-generator → WAF 예외 CIDR<br>(클러스터 스택 의존 없음 — Target Group 대상은 클러스터가 등록) | ALB DNS, API URL, Grafana URL, ALB · Target Group ARN suffix (클러스터별 map) |
| `90-observability-alarms` | global → 알람 토픽 이름, 결제 AMP 워크스페이스 ID<br>messaging → 큐 이름<br>main-data · payment-data → RDS 식별자, Valkey 클러스터<br>payment-webhook → 웹훅 DLQ 이름, Lambda 함수 이름, API ID<br>payment-app → NLB · Target Group ARN suffix, 배포 로그 그룹 이름<br>main-edge → ALB · Target Group ARN suffix | 없음 |

### 의존 그래프

```mermaid
flowchart LR
  global[10-global]
  fe[13-frontend]
  vec[15-chatbot-vectors]
  network[20-network]
  obs[21-observability-base]
  sec[30-security]
  mdata[41-main-data]
  pdata[42-payment-data]
  msg[43-messaging]
  pend[44-payment-endpoints]
  hook[50-payment-webhook]
  papp[60-payment-app]
  mock[61-payment-mock]
  roles[51-pod-roles]
  cluster[72-main-cluster-eks]
  link[71-payment-link]
  lg[73-load-generator]
  edge[80-main-edge]
  alarms[90-observability-alarms]

  global --> network & hook & roles & papp & lg & edge & alarms
  fe --> roles
  vec --> roles
  network --> sec
  sec --> mdata & pdata & pend & hook & papp & mock & cluster & link & lg & edge
  pend -. 순서 · 사설 DNS .-> papp & mock
  pdata --> papp & alarms
  hook -- 웹훅 큐 --> papp
  hook --> alarms
  msg --> papp & roles & alarms
  obs --> roles
  mdata --> roles & alarms
  roles --> cluster
  papp -- endpoint service --> link
  papp --> alarms
  lg -- WAF 예외 IP --> edge
  edge --> alarms
  cluster -. Target Group 이름 · TargetGroupBinding .-> edge
```

> `11-registry` · `12-secrets` 는 다른 스택이 이름 규칙으로만 참조해 그래프에서 뺐습니다. `14-gcp-llm` 은 다른 스택과 `dependency` 가 없습니다 (OIDC 버킷 이름 · 파드 Role 이름을 변수 기본값으로 맞춤).
> `network` 를 직접 참조하는 화살표(`41` · `42` · `44` · `50` · `60` · `61` · `71` · `72` · `73` · `80`)는 `security` 를 거치는 것으로 단순화했습니다.
> `72` → `80` 점선은 Terraform 의존이 아닙니다. `80` 이 만든 Target Group 에 클러스터 안 TargetGroupBinding 이 Traefik 파드 IP 를 등록하는 런타임 연결입니다. 그래서 `80` 은 `72` 보다 먼저 떠도 되고, 대상이 없는 동안은 unhealthy 알람도 울리지 않습니다.
> 사용 중단된 `70-main-cluster-kubeadm` 은 그래프에서 뺐습니다.

### 주요 의존 흐름

```
결제:  20-network → 30-security → 42-payment-data · 43-messaging · 44-payment-endpoints · 50-payment-webhook → 60-payment-app
                                  44-payment-endpoints → 61-payment-mock
메인:  20-network → 30-security → 41-main-data · 43-messaging → 51-pod-roles → 72-main-cluster-eks
       13-frontend · 15-chatbot-vectors · 21-observability-base → 51-pod-roles
진입:  30-security · 73-load-generator → 80-main-edge → 90-observability-alarms   (72 와 병렬)
연결:  60-payment-app ─(VPC endpoint service)→ 71-payment-link   (72 와 병렬, 72 는 60 · 71 을 기다리지 않음)
알람:  41-main-data · 42-payment-data · 43-messaging · 50-payment-webhook · 60-payment-app · 80-main-edge → 90-observability-alarms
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
41-main-data   42-payment-data   43-messaging   44-payment-endpoints
50-payment-webhook   51-pod-roles
60-payment-app   61-payment-mock
71-payment-link   72-main-cluster-eks   73-load-generator
80-main-edge
90-observability-alarms
```

- **매일 apply:** `terragrunt run --all apply` — `dependency` 를 따라 순서가 정해지고, 의존이 없는 스택은 병렬로 돕니다 (대체로 `20` → `90`)
- **매일 destroy:** `terragrunt run --all destroy` — 역순
- 🔒 스택은 `exclude` 로 빠집니다.
  - `10` · `11` · `13` · `14` · `15`: destroy 에서만 빠짐 (`actions = ["destroy"]`). plan · apply 에는 포함되어 변경이 있으면 함께 반영됩니다.
  - `12-secrets`: plan · apply · destroy 모두에서 빠짐 (`actions = ["all"]`, 값이 있어야 plan 할 수 있음).
  - `bootstrap` 은 `live/prod` 밖이라 `run --all` 대상이 아닙니다.
- 사용 중단된 `70-main-cluster-kubeadm` 은 `exclude { actions = ["all"], no_run = true }` 로 빠집니다. `actions = ["all"]` 만으로는 디렉터리에서 직접 실행하는 것이 막히지 않아 `no_run` 을 함께 둡니다.
- `72` 의 helm provider 가 PC 에서 API endpoint 로 연결하므로, apply 전에 `public_access_cidrs`(작업자 IP/32)가 지금 IP 와 맞는지 확인합니다.
- 일부만 올릴 때는 `--filter '<스택>...'`(그 스택과 의존 스택)로 고릅니다. 예: 결제 서버 · PrivateLink 검증은 `--filter './71-payment-link...' --filter './61-payment-mock...' --filter './72-main-cluster-eks...'` (80 제외).

---

## 6. 설계 규칙

### 순환 참조를 끊는 규칙

| 문제 | 규칙 |
|---|---|
| 워커 SG → Main DB SG 처럼 스택을 넘나드는 SG 참조 | SG 와 SG 규칙은 **`30-security` 에서만** 만든다 ([보안 그룹 계층 설계](보안-그룹-계층-설계)) |
| 앱은 로그 그룹이 필요하고, 알람은 앱 리소스 이름이 필요함 | 수집 기반(`21-observability-base`)은 앞, 알람(`90-observability-alarms`)은 맨 뒤 |
| 결제 서버(`60`)를 새 이미지로 바꾸려면 릴리스 주체(모노레포 `release.yml`)가 결제 리소스를 알아야 할 것처럼 보임 | 릴리스 Role 에 결제 쪽 권한을 주지 않는다. 결제 서버가 Parameter Store release(`11-registry`)를 보고 스스로 갱신(pull agent)하고, release 는 gitops merge 후 GitHub Actions(OIDC)만 쓴다 |
| 인터페이스 엔드포인트는 SG 가 필요한데 SG 는 `30-security` 에서만 만들고, `20-network` 는 `30` 을 참조할 수 없음 | 엔드포인트를 **`44-payment-endpoints`** 로 분리 (SG 가 필요 없는 DNS Firewall 은 `20-network` 에 둠) |
| SQS 큐 정책, ASG ↔ Target Group 연결, KeyValueStore 갱신 권한 | 두 리소스를 잇는 리소스(정책, attachment, association)는 **사용하는 쪽 스택** 에 둔다 (예: `13-frontend` 가 `10-global` Role 에 KeyValueStore 권한을 붙임) |
| 🔁 스택이 매일 다시 만드는 Role 을 🔒 리소스 정책이 허용해야 함 (알림 토픽, Secret) | Role ARN principal 대신 고정 이름 + `aws:PrincipalArn` 조건으로 허용한다 (다시 만든 Role 은 내부 ID 가 달라짐) |
| 같은 1x 끼리 값이 필요함 (`13` ← `10` Zone · 인증서) | `dependency` 대신 이름으로 data source 조회 |

### 매일 재생성을 위한 설정

| 대상 | 설정 | 이유 |
|---|---|---|
| Secrets Manager | `recovery_window_in_days = 0` | 복구 대기 기간 때문에 같은 이름으로 다시 만들 때 충돌 |
| RDS | `skip_final_snapshot = true`, `deletion_protection = false` | destroy 실패 방지 |
| Route53 private zone (`71`) | `force_destroy = true` | 레코드가 남아 있으면 destroy 실패 |
| 웹훅 큐 (`50`) | destroy 전에 큐 · DLQ 가 비었는지 확인 (사람) | 200 을 응답한 메시지는 토스가 다시 보내지 않아 destroy 하면 유실 |
| Prometheus EBS (`72`, PVC 로 생성) | destroy 때 클러스터 · 노드 그룹이 지워진 뒤 태그로 볼륨을 찾아 삭제 (`terraform_data` + 스크립트) | 클러스터를 통째로 지우면 EBS CSI 가 PVC 볼륨을 지우기 전에 사라져 볼륨이 남음 |
| Managed Node Group 노드 수 | `ignore_changes = [desired_size]` | Cluster Autoscaler 가 바꾼 노드 수를 다음 apply 가 되돌리지 않게 함. min · max 를 바꿀 때 desired 가 범위를 벗어나면 EKS 가 거절하므로 `aws eks update-nodegroup-config` 로 먼저 맞춤 |
| 가용성 구성 (AZ 별 NAT, 결제 NFW, RDS Multi-AZ, Valkey 2대) | 기본 켬 (LDP-259, 아키텍처 도면 기준). 비용을 줄일 때만 `TF_VAR_single_nat_gateway=true` · `TF_VAR_enable_payment_network_firewall=false` · `TF_VAR_db_multi_az=false` · `TF_VAR_valkey_num_nodes=1` 로 끔 | 한 AZ 장애에도 egress · 결제 · DB 가 이어지게. 매일 재생성이라 끈 채로 만드는 것은 문제없음 (켜진 NFW 를 바로 false 로 apply 하면 라우트 순서 때문에 실패) |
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

## 7. EKS 전환

2026-11-03 `70-main-cluster-kubeadm` → `72-main-cluster-eks` 블루/그린 전환을 마쳤습니다 (LDP-202).
진행 순서, 구성 결정과 이유, 전환 기록은 [운영환경 EC2 kubeadm → EKS 전환 계획](운영환경-EC2-kubeadm-→-EKS-전환-계획) 에 있습니다.

목표는 **바뀌는 스택을 클러스터 스택과 `80-main-edge` 로 제한** 하는 것이었습니다. 실제로 바뀐 스택은 아래와 같습니다.

| 전환 전 (kubeadm) | 전환 후 (EKS) | 바뀐 스택 |
|---|---|---|
| `70-main-cluster-kubeadm`: CP ASG ×3, 내부 NLB, 워커 ASG | `72-main-cluster-eks`: EKS + Managed Node Group 4개 (`71` 번호는 `71-payment-link` 가 사용) | `72` 추가, `70` exclude |
| 파드 Role 이 `70` 안에 있음 (자체 IRSA 신뢰) | `51-pod-roles` 로 옮기고 Role 하나에 신뢰 2개 (IRSA + Pod Identity). 이름으로 허용하는 리소스 정책(Secret · 큐 · 버킷 · 알림 토픽)을 고치지 않으려고 Role 이름을 유지 | `51` 추가 |
| `80` 이 instance Target Group (NodePort 30080) + 워커 ASG attachment | `80` 이 ip 타입 Target Group (Traefik `:8000`)을 관리하고, AWS Load Balancer Controller 는 TargetGroupBinding 으로 파드 IP 만 등록. 병행 기간에는 리스너 가중치(100/0 → 90/10 → 0/100)로 옮긴 뒤 kubeadm TG · 가중치 제거 | `80` |
| ALB → 워커 30080 규칙 (M2) | ALB → 워커 Traefik 컨테이너 포트 규칙 (M16) **추가**. M2 는 정리 대기 | `30` |
| `90` 의 ALB unhealthy 알람 1개 | Target Group 별 알람 (`main-alb-<클러스터>-unhealthy`), `CPUSurplusCreditsCharged` 계정 합계 알람 | `90` |
| GCP WIF 가 자체 OIDC 발급자 신뢰 | EKS 는 발급자 URL 이 매일 바뀌어 AWS Provider 추가 (Pod Identity 자격 증명 → GCP STS) | `14` (🔒, 직접 apply) |

전환하면서 계획을 바꾼 것:
- **서브넷 role 태그는 쓰지 않습니다.** TargetGroupBinding 만 써서 컨트롤러가 LB 를 만들지 않기 때문입니다. `20-network` 의 `main_public_subnet_tags` · `main_worker_subnet_tags` 변수는 기본 빈 값으로 남아 있습니다.
- **권한 정책을 모듈로 나누지 않았습니다.** Role 을 클러스터별로 따로 만들지 않고 하나에 신뢰를 추가하는 방식으로 바꿨기 때문입니다.

`71-payment-link` 는 클러스터가 아니라 Main VPC · 워커 서브넷 · 워커 SG 만 참조하므로 전환해도 그대로입니다. EKS 노드에 워커 SG(`main_worker`)를 클러스터 SG 와 함께 붙여, DB · Valkey · PrivateLink 규칙도 그대로 씁니다.

### 정리 대기

전환 후 코드에 남아 있는 kubeadm 전용 구성입니다. 재생성 검증을 마친 뒤 지웁니다.

| 대상 | 상태 | 지울 때 주의 |
|---|---|---|
| `70-main-cluster-kubeadm` | `exclude` + `no_run` 으로 실행만 막음 | 되돌릴 때는 `80` 의 kubeadm Target Group 과 함께 되돌려야 함 |
| `10-global` 자체 OIDC (S3 발급자 + IAM OIDC Provider) | 남아 있음 | `prevent_destroy` 해제 후 apply. `51` IRSA 신뢰 · `14` OIDC Provider 를 먼저 지움 |
| `14-gcp-llm` OIDC Provider `main-cluster` | 남아 있음 | Pool · Provider ID 는 30일 soft-delete 라 같은 ID 를 다시 쓸 수 없음 |
| `51-pod-roles` IRSA 신뢰 statement | 남아 있음 | Pod Identity statement 만 남김 |
| `20` `enable_control_plane_subnets`, `30` `enable_control_plane` | **기본값 true** — CP 서브넷 · CP SG · 내부 NLB SG 가 매일 생성됨 | 둘을 함께 false 로 |
| `30` M2 (30080) · M9 · M10 (Calico) · M19 규칙 | 남아 있음 | [보안 그룹 계층 설계](보안-그룹-계층-설계) 표도 함께 정리 |
| Ansible `aws_control_plane` · `aws_worker` · `aws_node_lifecycle` · `aws_ecr_credential_provider` 등 AWS 전용 역할 | 남아 있음 | 온프레미스가 쓰는 공용 역할(`kubernetes` · `containerd` · `calico` 등)은 남김 |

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
8. 확장: `41-main-data` → `43-messaging` → `40-cicd` (`12-secrets` 포함, LDP-191 에서 제거) → `42-payment-data` · `44-payment-endpoints` → `60-payment-app` · `61-payment-mock` · `71-payment-link` → `13-frontend` → `14-gcp-llm` · `15-chatbot-vectors` → `21-observability-base` · `90-observability-alarms` → `50-payment-webhook` (LDP-206)
9. `70` 운영 자동화: CP 교체 자동화, 워커 수명주기 (drain · Node 정리 · 헬스체크)
10. EKS 전환 준비: `51-pod-roles` (파드 Role 을 `70` 밖으로), `30` · `80` · `90` 사전 변경 (ip Target Group · 가중치 리스너, 운영 변화 0)
11. `72-main-cluster-eks` → 블루/그린 전환 (2026-11-03) → `70` exclude
12. 부하 테스트 대비: `73-load-generator`, `72` Cluster Autoscaler · 노드 그룹 성격별 분리 (platform · AZ 별 app)
13. 부하 테스트 4차 결과 반영 (LDP-259): platform 노드 AZ 별 2대, 가용성 구성(AZ 별 NAT · 결제 NFW · RDS Multi-AZ · Valkey 2대)을 기본값으로, 메인 RDS `db.t4g.medium`
