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
        ├── backend.hcl            # 공통 backend 설정
        ├── 10-global/             🔒
        ├── 11-registry/           🔒
        ├── 20-network/            🔁 ── 여기부터 매일 재생성
        ├── 21-observability-base/ 🔁
        ├── 30-security/           🔁
        ├── 40-cicd/               🔁
        ├── 41-main-data/          🔁
        ├── 42-payment-data/       🔁
        ├── 43-messaging/          🔁
        ├── 50-payment-webhook/    🔁
        ├── 60-payment-app/        🔁
        ├── 70-main-cluster-kubeadm/ 🔁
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
- 번호는 띄엄띄엄 매깁니다. 같은 단계에 스택이 추가되면 일의 자리만 늘립니다 (예: `44-...`).
- 번호는 "가장 빨리 실행할 수 있는 단계" 가 아니라 계층 기준으로 묶은 것입니다.
  예를 들어 `43-messaging` 은 의존하는 스택이 없어 10번대에서도 실행할 수 있습니다.

### state key 규칙

state key 에는 **번호를 넣지 않습니다.** 디렉터리 번호가 바뀌어도 state 는 옮기지 않기 위해서입니다.

| 스택 | state key |
|---|---|
| `live/bootstrap` | `bootstrap/terraform.tfstate` |
| `live/prod/20-network` | `prod/network/terraform.tfstate` |
| `live/prod/<번호>-<스택>` | `prod/<스택>/terraform.tfstate` |

```hcl
# live/prod/backend.hcl
bucket       = "team04-hotel-tfstate"
region       = "us-east-1"
encrypt      = true
use_lockfile = true   # S3 네이티브 락. DynamoDB 락 테이블은 쓰지 않음
```

```hcl
# live/prod/20-network/backend.tf
terraform {
  backend "s3" {
    key = "prod/network/terraform.tfstate"
  }
}
```

```bash
cd infra/terraform/live/prod/20-network
terraform init -backend-config=../backend.hcl
```

---

## 3. 스택 목록

🔒 상시 유지 (destroy 하지 않음) / 🔁 매일 재생성

| 스택 | 수명 | 주요 리소스 |
|---|---|---|
| `bootstrap` | 🔒 | Terraform state S3 버킷 (버저닝, 암호화, HTTPS 강제) |
| `10-global` | 🔒 | Route53 Hosted Zone, ACM 인증서, 자체 IRSA (OIDC 발급자 S3 + IAM OIDC Provider), CloudTrail, 로그 S3 (Object Lock) |
| `11-registry` | 🔒 | ECR 리포지토리, 이미지 태그용 Parameter Store |
| `20-network` | 🔁 | VPC 3개 (Main / Payment / Deployment), 서브넷, IGW, NAT, 게이트웨이 엔드포인트 (S3·DynamoDB), 결제 VPC 인터페이스 엔드포인트, Route53 Resolver DNS Firewall (결제 VPC), VPC Flow Logs |
| `21-observability-base` | 🔁 | Amazon Managed Prometheus workspace, SNS → Slack, CloudWatch Log Group, X-Ray |
| `30-security` | 🔁 | 스택 사이에서 참조되는 Security Group 과 SG 규칙 전체 |
| `40-cicd` | 🔁 | GitLab Runner EC2 (Deployment VPC), Runner IAM |
| `41-main-data` | 🔁 | Main RDS MariaDB (Multi-AZ), Valkey (Primary / Replica), Secrets Manager |
| `42-payment-data` | 🔁 | 결제 RDS MariaDB (Multi-AZ), Secrets Manager |
| `43-messaging` | 🔁 | SQS FIFO + DLQ (메인 ↔ 결제 결제결과 큐) |
| `50-payment-webhook` | 🔁 | WAF, API Gateway (REST), Lambda (VPC 안), SQS Standard + DLQ |
| `60-payment-app` | 🔁 | 결제 ASG + Launch Template, NLB + VPC Endpoint Service (PrivateLink 제공) |
| `70-main-cluster-kubeadm` | 🔁 | Control Plane EC2 ×3 (AZ a·b·c), 내부 NLB (6443), 워커 ASG (Graviton, user-data join), join 토큰 파라미터, PrivateLink 소비자 ENI, 파드용 IAM Role |
| `80-main-edge` | 🔁 | 인터넷용 ALB + WAF, Target Group (NodePort 30080), ASG attachment, `api.` 레코드 |
| `81-frontend` | 🔁 | 정적 호스팅 S3, CloudFront (OAC), 루트 도메인 레코드 |
| `82-gcp-llm` | 🔁 | Cloud Run (llm-service), Vertex AI 권한, Workload Identity Federation Pool |
| `90-observability-alarms` | 🔁 | CloudWatch 알람 (ASG, ALB, RDS, SQS / DLQ, Lambda, API Gateway), AMP 알람 규칙 |

### Terraform 이 관리하지 않는 것

Terraform 은 **EC2 와 네트워크 계층까지만** 책임집니다. 클러스터 안쪽은 아래 도구가 관리합니다.

| 대상 | 관리 도구 |
|---|---|
| kubeadm init / join 세부 설정, containerd, Calico | Ansible (`infra/ansible`) |
| kube-prometheus-stack, ESO, Fluent Bit, 서비스 매니페스트 | ArgoCD (GitOps) |

---

## 4. 의존 관계

### 스택별 입력 / 출력

| 스택 | 의존 스택 → 받아오는 값 | 내보내는 값 (outputs) |
|---|---|---|
| `bootstrap` | 없음 (로컬로 생성 후 자기 버킷으로 state 이전) | 버킷 이름 |
| `10-global` | 없음 | `zone_id`, 인증서 ARN (CloudFront 용, ALB / API GW 용), OIDC issuer URL, OIDC provider ARN, 로그 버킷 ARN |
| `11-registry` | 없음 | ECR URL, 이미지 태그 파라미터 이름 |
| `20-network` | global → 로그 버킷 ARN (Flow Logs) | VPC ID·CIDR, 계층별 서브넷 ID (public / worker / cp / lb / app / db / runner), 라우트 테이블 ID |
| `21-observability-base` | global → 로그 버킷 ARN | AMP endpoint·ARN, SNS 토픽 ARN, Log Group 이름 |
| `30-security` | network → VPC ID, CIDR | SG ID 전부 (ALB, 워커, CP, 내부 NLB, Main DB, Valkey, PrivateLink ENI, 결제 NLB, 결제 앱, 결제 DB, Lambda, Runner, VPCE) |
| `40-cicd` | network → Deployment VPC 서브넷<br>security → Runner SG<br>registry → ECR URL, 태그 파라미터 | Runner Role ARN |
| `41-main-data` | network → Main DB 서브넷<br>security → Main DB SG, Valkey SG | RDS·Valkey endpoint, Secret ARN |
| `42-payment-data` | network → Payment DB 서브넷<br>security → 결제 DB SG | RDS endpoint, Secret ARN |
| `43-messaging` | 없음 (SQS 는 리전 리소스) | 큐 ARN·URL |
| `50-payment-webhook` | global → 인증서, zone (`pay-webhook` 도메인)<br>network → Payment App 서브넷<br>security → Lambda SG | 웹훅 큐 ARN·URL, API GW ID, Lambda 이름 |
| `60-payment-app` | network → App / LB 서브넷<br>security → 결제 앱 SG, 결제 NLB SG<br>payment-data → DB endpoint, Secret ARN<br>messaging → FIFO ARN (결제결과 발행)<br>payment-webhook → 웹훅 큐 ARN (polling)<br>registry → ECR URL, 태그 파라미터<br>observability-base → AMP remote write endpoint | **VPC endpoint service name**, ASG 이름, NLB ARN |
| `70-main-cluster-kubeadm` | global → OIDC issuer (자체 IRSA)<br>network → Worker / CP 서브넷<br>security → 워커 SG, CP SG, 내부 NLB SG, PrivateLink ENI SG<br>main-data → Secret ARN (ESO 용 IAM)<br>messaging → FIFO ARN (inbox 소비)<br>payment-app → endpoint service name<br>registry → ECR URL (pull 권한)<br>observability-base → AMP ARN (Grafana SigV4 조회) | 워커 ASG 이름, 워커 SG / Role ARN, PrivateLink 엔드포인트 DNS |
| `80-main-edge` | global → 인증서, zone (`api.` 도메인)<br>network → Public 서브넷<br>security → ALB SG<br>main-cluster → 워커 ASG 이름 | ALB ARN·DNS |
| `81-frontend` | global → zone, us-east-1 인증서 | CloudFront 배포 ID, S3 버킷 이름 |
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
  hook[50-payment-webhook]
  papp[60-payment-app]
  cluster[70-main-cluster-kubeadm]
  edge[80-main-edge]
  fe[81-frontend]
  gcp[82-gcp-llm]

  global --> network & obs & hook & cluster & edge & fe & gcp
  network --> sec
  sec --> cicd & mdata & pdata & hook & papp & cluster & edge
  registry --> cicd & papp & cluster
  pdata --> papp
  msg --> papp & cluster
  hook --> papp
  obs --> papp & cluster
  papp -- endpoint service --> cluster
  mdata --> cluster
  cluster --> edge
```

> `90-observability-alarms` 는 거의 모든 스택을 참조하므로 그래프에서 뺐습니다. `network` 를 직접 참조하는 화살표도 `security` 를 거치는 것으로 단순화했습니다.

### 주요 의존 흐름

```
결제:  20-network → 30-security → 42-payment-data ──→ 60-payment-app
                                  50-payment-webhook ┘
메인:  20-network → 30-security → 41-main-data → 70-main-cluster-kubeadm → 80-main-edge
연결:  60-payment-app ─(VPC endpoint service)→ 70-main-cluster-kubeadm
```

### 스택 간 값 전달

- 순수 Terraform 단계에서는 `terraform_remote_state` 로 상위 스택의 output 을 읽습니다.
- 하위 스택이 상위 스택의 내부 구조를 알지 않도록 **꼭 필요한 값만 output 으로 공개** 합니다.
- 하위 스택을 plan 하려면 상위 스택이 먼저 apply 되어 있어야 합니다.

---

## 5. apply / destroy 순서

```
bootstrap                                  🔒 최초 1회
10-global   11-registry                    🔒 최초 1회, 이후 변경 시에만
─────────────────────── 매일 재생성 ───────────────────────
20-network   21-observability-base
30-security
40-cicd   41-main-data   42-payment-data   43-messaging
50-payment-webhook
60-payment-app
70-main-cluster-kubeadm
80-main-edge   81-frontend   82-gcp-llm
90-observability-alarms
```

- **매일 apply:** `20` → `90` (번호 오름차순, 같은 앞자리는 병렬 가능)
- **매일 destroy:** `90` → `20` (번호 내림차순)
- `bootstrap`, `10-global`, `11-registry` 는 destroy 하지 않습니다.
  - Hosted Zone 을 다시 만들면 NS 가 바뀌어 도메인 위임을 다시 해야 합니다.
  - Object Lock 이 걸린 로그 버킷은 삭제할 수 없습니다.
  - ECR 을 지우면 이미지가 매일 사라집니다.

---

## 6. 설계 규칙

### 순환 참조를 끊는 규칙

| 문제 | 규칙 |
|---|---|
| 워커 SG → Main DB SG 처럼 스택을 넘나드는 SG 참조 | SG 와 SG 규칙은 **`30-security` 에서만** 만든다 |
| 앱은 AMP endpoint 가 필요하고, 알람은 앱 리소스 이름이 필요함 | 수집 인프라(`21-observability-base`)는 앞, 알람(`90-observability-alarms`)은 맨 뒤 |
| Runner 는 결제 ASG 에 Run Command / Instance Refresh 권한이 필요함 | IAM 은 ARN 대신 **태그 조건** (`aws:ResourceTag/Service = payment`) |
| SQS 큐 정책, ASG ↔ Target Group 연결 | 두 리소스를 잇는 리소스(정책, attachment, association)는 **사용하는 쪽 스택** 에 둔다 |

### 매일 재생성을 위한 설정

| 대상 | 설정 | 이유 |
|---|---|---|
| Secrets Manager | `recovery_window_in_days = 0` | 복구 대기 기간 때문에 같은 이름으로 다시 만들 때 충돌 |
| RDS | `skip_final_snapshot = true`, `deletion_protection = false` | destroy 실패 방지 |
| 재생성 계층의 S3 (프론트 버킷 등) | `force_destroy = true` | 객체가 남아 있으면 destroy 실패 |
| NAT Gateway | VPC 당 1개로 줄이는 토글 변수 | 개발 기간 비용 절감 |
| 🔒 상시 유지 리소스 | `prevent_destroy = true` | 실수로 지우는 것 방지 |

### 공통 컨벤션

- 모든 스택은 provider 의 `default_tags` 로 `Project`, `Environment`, `Stack`, `ManagedBy` 태그를 붙입니다.
  IAM 태그 조건에 쓰는 리소스에는 `Service` 태그를 추가합니다.
- Terraform `>= 1.11`, AWS provider `~> 6.0` 으로 고정하고 `.terraform.lock.hcl` 은 커밋합니다.
- 모듈은 처음부터 만들지 않고, **두 번 이상 반복되는 패턴** 부터 `modules/` 로 추출합니다. (VPC, RDS, SQS + DLQ, ASG)
- 모듈 안에 모듈을 깊게 중첩하지 않습니다.

---

## 7. EKS 전환 대비

전환할 때 바뀌는 스택을 **`70-main-cluster-*` 와 `80-main-edge` 두 개로 제한** 하는 것이 목표입니다.

| 지금 (kubeadm) | EKS 전환 후 | 미리 해둘 것 |
|---|---|---|
| `70-main-cluster-kubeadm`: CP EC2, 내부 NLB, 워커 ASG | `71-main-cluster-eks`: EKS + Managed Node Group | 두 스택을 나란히 띄워 두고 트래픽을 옮기는 블루/그린 전환 |
| CP 서브넷, CP SG | 필요 없음 | `20-network`, `30-security` 에서 CP 리소스를 변수 하나로 켜고 끔 |
| 자체 IRSA (S3 OIDC) | EKS Pod Identity | 파드 IAM 권한 정책을 모듈로 분리해 두고 신뢰 정책만 교체 |
| `80-main-edge` 가 ALB 와 Target Group (NodePort) 관리 | AWS Load Balancer Controller 가 Ingress 로 ALB 생성 | WAF·인증서는 edge 스택에 남기고 ALB 부분만 교체 |
| 서브넷 태그 없음 | `kubernetes.io/role/elb`, `kubernetes.io/role/internal-elb` 필요 | `modules/vpc` 에 서브넷 태그 변수를 미리 열어 둠 |

다른 스택(data, payment, messaging, cicd, observability)은 **클러스터 종류를 몰라도 되게** 작성합니다.
클러스터에서 받는 값은 워커 SG ID, 노드 / 파드 Role ARN 으로 제한합니다.

---

## 8. 구현 순서

1. `bootstrap` apply → 자기 버킷으로 state 이전 (`terraform init -migrate-state`)
2. `live/prod/backend.hcl` 추가
3. `10-global`, `11-registry`
4. `modules/vpc` + `20-network` (EKS 서브넷 태그 변수, CP 토글, NAT 개수 토글 포함)
5. `30-security`
6. **수직 경로 하나 완성:** `70-main-cluster-kubeadm` (최소 구성) → `80-main-edge` 까지 연결해 ALB → 워커 NodePort 요청 확인
7. 매일 재생성 시작 (apply / destroy 소요 시간, 실패 사례 기록)
8. `41-main-data` → `43-messaging` → `42-payment-data` → `50-payment-webhook` → `60-payment-app` → `40-cicd` → `21` / `90` observability 순으로 확장
