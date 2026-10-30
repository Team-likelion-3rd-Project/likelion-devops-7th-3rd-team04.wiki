# 운영환경 EC2 kubeadm → EKS 전환 계획

운영(prod) 메인 클러스터를 **EC2 + kubeadm(1단계)** 에서 **EKS(2단계)** 로 옮기는 계획입니다.
무엇을 어떤 순서로 바꾸는지, 각 결정의 이유, 아직 정하지 않은 것을 정리합니다.

- 대상: AWS `us-east-1` 운영 환경 메인 클러스터. 결제 VPC(`60` · `61`)와 온프레미스 개발 환경은 범위 밖입니다.
- 스택 경계(어떤 스택이 바뀌는지)는 [AWS 인프라 Terraform 스택 설계 — 7. EKS 전환 대비](AWS-인프라-Terraform-스택-설계#7-eks-전환-대비) 를 따릅니다.
- 비용 계산은 [운영환경 클라우드 비용 추정](운영환경-클라우드-비용-추정) 에 둡니다.

---

## 1. 배경: 왜 EKS 로 옮기는가

kubeadm 클러스터를 매일 apply / destroy 하며 운영하면서, **클러스터를 직접 운영하는 데서 오는 제약**을 확인했습니다.
CP 1대 교체와 워커 수명주기는 직접 구현했지만, 그 과정에서 만든 구성 요소가 그대로 운영 부담이 됩니다.
etcd 쿼럼 복구와 백업은 kubeadm 에서 일부러 구현하지 않고 전환 근거로 남겨 두었습니다.

| 제약 | kubeadm 에서 필요한 일 | 상태 | EKS 에서 |
|---|---|---|---|
| etcd 쿼럼 상실 (CP 2대 이상 장애) | 스냅샷 복구, 멤버 재구성을 직접 수행 | 미구현 (전환 근거) | AWS 가 관리 |
| etcd 백업 | 스냅샷 주기 실행, S3 업로드, 복구 리허설 | 미구현 (전환 근거) | AWS 가 관리 |
| CP 1대 교체 | AZ 별 CP ASG(1대 고정) 자동 교체 · 재합류, reconcile timer(1분, CP 3대)로 사라진 CP 의 etcd 멤버 제거 · kubeadm-certs Secret 재업로드, join token 갱신 timer | **구현 (#120)** | Control Plane 이 없어 해당 없음. CP ASG · reconcile · join token timer 가 필요 없어짐 |
| 워커 수명주기 | 종료 전 drain(NTH 큐 모드 · ASG lifecycle hook · EventBridge · SQS), Node 객체 정리(CCM), 헬스체크(ASG ELB health check) | **구현 (#117)** | Managed Node Group 이 drain · 교체를 처리. NTH · CCM · SQS · EventBridge 규칙 · lifecycle hook 이 필요 없어짐 |

---

## 2. 원칙

1. **한 번에 하나만 바꿉니다.** OS · 아키텍처 → K8s 버전 → 배포 도구 → 플랫폼 순서로 나눠, 문제가 생기면 원인을 바로 좁힐 수 있게 합니다.
2. **바뀌는 스택은 `70` · `80` 으로 제한합니다.** `70-main-cluster-kubeadm` 옆에 `72-main-cluster-eks` 를 띄우는 블루/그린 전환입니다.
3. **다른 스택은 클러스터 종류를 모르게 둡니다.** 클러스터에서 받는 값은 워커 SG, 노드 / 파드 Role 정도입니다.
4. **매일 재생성 · 운영 수동 작업 0 을 유지합니다.** 새 구성도 `destroy → apply` 후 사람 손이 들어가지 않아야 합니다.

---

## 3. 진행 순서

| # | 단계 | 바뀌는 것 | 주요 작업 | 상태 |
|---|---|---|---|---|
| 1 | OS · 아키텍처 통일 | arm64 → **amd64** (Ubuntu 22.04 유지) | 개발 환경에서 검증한 이미지를 그대로 승격 배포. 운영용 arm64 별도 빌드 제거. 인스턴스 `t4g` → `t3a` | 완료 (LDP-173, #350) |
| 2 | K8s 버전 | 1.33 → **1.35** | `kube_version`, CCM 이미지 태그 변경. 올리기 전 제거된 API 점검 (kubent · pluto) | 완료 (LDP-166, #344) |
| 3 | ArgoCD 도입 | 자체 `gitops_sync` agent → **ArgoCD** (kubeadm 위에서) | 계정 ID 주입, 배포 결과 알림, gitops-sync 권한 이전 | 완료 (LDP-166, #344) |
| 4 | EKS 스택 구현 | 플랫폼 | `72-main-cluster-eks` ([4장](#4-eks-구성)) | 예정 |
| 5 | 블루/그린 전환 · 정리 | 트래픽 | ALB 가중치 이동 후 `70` · 관련 Ansible 역할 · 자체 OIDC 제거 | 예정 |

### 단계 3 을 EKS 보다 먼저 하는 이유
- ArgoCD 정의(root 앱 `prod-apps` + gitops `envs/prod` root Helm 차트, app-of-apps)를 Git 에 **한 벌** 두고 `70` · `72` 가 같이 씁니다. 블루/그린 기간에 두 클러스터의 차이는 클러스터별 values 뿐입니다.
- 배포 도구 교체를 kubeadm 위에서 먼저 검증하면, EKS 전환 중 문제가 배포 방식 탓인지 플랫폼 탓인지 구분할 수 있습니다.
- 설치 방식만 클러스터별로 다릅니다. kubeadm 은 Ansible(`argocd` 역할 재사용), EKS 는 Terraform helm provider 가 설치합니다.

### 단계 5: 블루/그린 전환
```
80-main-edge ALB 리스너 (weighted forward)
  ├─ TG kubeadm (instance, NodePort)  weight 100 → 90 → 0
  └─ TG eks     (ip, Traefik 파드)    weight   0 → 10 → 100
```
- 두 클러스터는 **같은 RDS · SQS** 를 사용합니다. 일부 트래픽만 옮긴 구간에서도 데이터가 갈리지 않습니다.
- 되돌릴 때는 가중치만 이전 값으로 apply 합니다.
- 전환이 끝나면 `80` 의 의존을 `72` 로 바꾸고 `70` 을 제거합니다.

---

## 4. EKS 구성

| 항목 | kubeadm (현재) | EKS | 이유 |
|---|---|---|---|
| 버전 | 1.35 (단계 2 완료) | **1.35** | 아래 [버전 선택](#버전-선택) |
| Control Plane | EC2 3대 + 내부 NLB | AWS 관리 | etcd · CP 운영 부담 제거 |
| 노드 | Ubuntu 22.04, ASG | **AL2023 amd64, Managed Node Group** | 이미지 호환은 CPU 아키텍처만 같으면 됨. EKS 에서는 Ansible 이 노드를 다루지 않아 OS 를 맞출 이유가 없음 |
| 인스턴스 | 워커 `t3a.large` × 2 (단계 1 이후) | **`t3a.large` × 2 (최대 4), unlimited 명시** | [6장](#6-인스턴스-타입-근거) |
| CNI | Calico VXLAN (pod CIDR `10.0.0.0/16`) | **VPC CNI + prefix delegation** | 아래 [CNI](#cni-calico--vpc-cni) |
| 파드 권한 | 자체 OIDC(S3) + IRSA | **EKS Pod Identity** | 아래 [파드 권한](#파드-권한-pod-identity) |
| 진입점 | ALB → instance TG `:30080` → NodePort → Traefik | ALB → **ip TG → Traefik 파드** | 아래 [진입점](#진입점-targetgroupbinding) |
| API 접근 | SSM 으로 CP 노드 접속 | **public + private endpoint, 작업자 IP/32 만 허용** | 아래 [API 접근](#api-접근) |
| 클러스터 부트스트랩 | Ansible (노드 안에서 실행) | **Terraform helm provider 로 ArgoCD 까지만 설치, 나머지는 ArgoCD** | 운영 수동 작업 0 |
| 애드온 | Ansible (Calico, CCM, NTH, ECR credential provider) | EKS 애드온 (vpc-cni, coredns, kube-proxy, eks-pod-identity-agent, aws-ebs-csi-driver) + AWS Load Balancer Controller | 버전 호환을 AWS 가 관리. NTH · lifecycle hook · join 이 필요 없어짐 |
| 결제 서버 연결 | `71-payment-link` private zone 이름 | 같음 | 메인 VPC Resolver 가 해석하므로 변경 없음 |

### 버전 선택

| 버전 | EKS 표준 지원 종료 | 판단 |
|---|---|---|
| 1.33 | 2026-07-29 (종료) | 연장 지원 요금(클러스터 시간당 $0.60, 표준의 6배) |
| 1.34 | 2026-12-02 | 전환 직후 다시 업그레이드 필요 |
| **1.35** | **2027-03-27** | 출시 9개월로 애드온 · 차트 호환이 충분히 검증됨 |
| 1.37 | 2027-12-01 | 출시 직후라 LB Controller · ESO · cert-manager · ArgoCD 지원 확인이 덜 됨 |

kubeadm 도 단계 2 에서 1.35 로 먼저 올려, EKS 와 같은 버전에서 앱을 검증합니다. 노드는 apt 로 containerd 2.2.1 이 설치되므로(#126 에서 확인) 1.36 이후의 containerd 2.x 요구 조건도 이미 충족합니다.
(출처: [Amazon EKS Kubernetes version lifecycle](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions.html))

### CNI: Calico → VPC CNI

| | Calico VXLAN (현재) | VPC CNI |
|---|---|---|
| 파드 IP | 클러스터 안에서만 쓰는 가상 대역 `10.0.0.0/16` | 노드 ENI 의 보조 IP (VPC 실제 IP) |
| 노드 간 통신 | VXLAN 으로 캡슐화 | VPC 라우팅 그대로 |
| VPC 에서 보이는 출발지 | 노드 IP | 파드 IP |

바꾸는 이유:
1. **EKS Control Plane 이 파드에 닿아야 합니다.** Control Plane 은 AWS 관리 VPC 에 있어 오버레이 대역으로는 경로가 없습니다. admission webhook(cert-manager, ESO, LB Controller)을 호출하지 못합니다.
2. **ALB 가 파드 IP 를 직접 대상으로 등록하려면** 파드 IP 가 VPC 주소여야 합니다.
3. **EKS 관리형 애드온**이라 클러스터 버전과 함께 호환 버전이 제공됩니다.

주의할 점:
- 노드당 최대 파드 수가 ENI 수와 IP 수로 정해집니다 (`t3a.large` 기본 35개). **prefix delegation 을 처음부터 켜서** 110개로 늘립니다. 노드 그룹을 만든 뒤에 켜면 노드를 교체해야 합니다.
- worker 서브넷이 `/19` × 2 라 IP 여유는 충분합니다.
- 지금 GitOps 에 NetworkPolicy 가 없어 Calico 정책 기능이 빠져도 영향이 없습니다. 필요해지면 VPC CNI 의 network policy agent 를 씁니다.

### 파드 권한: Pod Identity

- EKS 의 IRSA 는 클러스터마다 OIDC 발급자 URL 이 새로 생깁니다. 매일 재생성하면 OIDC Provider 와 모든 Role 의 신뢰 정책이 매일 바뀝니다.
- Pod Identity 는 신뢰 대상이 `pods.eks.amazonaws.com` 로 고정이고, 파드와 Role 의 연결은 namespace / ServiceAccount 단위 association 입니다.
- 권한 정책(booking, hotel, chat-bot, llm, fluent-bit, deploy-notify 등)은 **모듈로 분리해 `70` · `72` 가 같이 쓰고**, 신뢰 정책만 다르게 둡니다.
- `10-global` 의 자체 OIDC(S3 discovery 문서, IAM OIDC Provider)는 `70` 이 쓰는 동안 유지하고, 단계 5 에서 제거합니다. 쓰지 않는 신뢰 진입점을 남기지 않기 위해서입니다.

### 진입점: TargetGroupBinding

AWS Load Balancer Controller 는 두 가지로 쓸 수 있습니다.

| | Ingress 방식 | **TargetGroupBinding 방식 (선택)** |
|---|---|---|
| ALB 생성 주체 | 컨트롤러 | Terraform (`80-main-edge`) |
| 컨트롤러가 하는 일 | ALB · 리스너 · TG · 규칙 전부 | 이미 있는 TG 에 파드 IP 등록 · 해제만 |
| WAF · 인증서 · Route53 | 어노테이션, 클러스터 수명주기를 따름 | `80` 에 그대로 |
| `90` 알람의 ALB 참조 | 클러스터 생성 후에 값이 생겨 의존이 뒤집힘 | 지금과 같음 |

- Ingress 방식은 클러스터를 지우면 ALB 도 사라지고 Terraform 이 모르는 리소스가 생겨, 스택 순서와 매일 destroy 흐름이 깨집니다.
- Traefik 은 그대로 둡니다. TargetGroupBinding 이 Traefik Service 를 가리킵니다.
- `networking` 필드를 비워 컨트롤러가 SG 를 건드리지 않게 하고, SG 규칙은 계속 `30-security` 에서만 관리합니다.
- 컨트롤러 권한은 Pod Identity Role 로 주고, 대상 등록 · 해제는 태그 조건으로 해당 TG 에만 허용합니다.

### API 접근

Terraform 은 `terragrunt apply` 를 실행한 PC 에서 돌아갑니다.

| provider | 접속 대상 | PC 에서 접근 |
|---|---|---|
| AWS (클러스터, 노드 그룹, Access Entry, Pod Identity) | AWS 서비스 API | 항상 가능 |
| helm / kubernetes (ArgoCD 설치) | **클러스터 API 서버** | endpoint 설정에 따라 다름 |

kubeadm 에서는 클러스터 내부 설치를 노드 위의 Ansible 이 해서 이 문제가 없었습니다.
EKS 에서는 helm provider 가 PC 에서 API 서버로 직접 연결하므로 다음과 같이 구성합니다.

- endpoint 를 **public + private** 으로 열고, `public_access_cidrs` 는 **작업자 IP/32** 를 변수로 받습니다.
- 인증은 **Access Entry 를 명시적으로 등록**합니다. 클러스터 생성자에게 자동으로 관리자 권한을 주는 기본 설정에 맡기지 않습니다.
- 노드와 파드는 private endpoint 를 씁니다.

검토 후 제외한 방식:
- private only + SSM 포트 포워딩: apply 중 터널을 유지해야 하고 provider 주소를 바꿔야 해서 일괄 apply 와 맞지 않습니다.
- Tailscale subnet router: 운영 환경은 tailnet 에 등록하지 않는다는 원칙에 어긋납니다.
- EKS Capabilities 의 관리형 Argo CD: IAM Identity Center 가 필수이고 시간당 추가 요금이 있으며, kubeadm 의 직접 설치 ArgoCD 와 구성이 달라집니다.

---

## 5. 다른 스택의 변경

| 스택 | 변경 |
|---|---|
| `20-network` | EKS 서브넷 태그 변수 활성화 (`kubernetes.io/role/elb`, `kubernetes.io/role/internal-elb`) |
| `30-security` | ALB SG → 워커 SG 규칙 포트를 `30080` 에서 Traefik 컨테이너 포트로 변경, EKS API endpoint 규칙 추가 |
| `80-main-edge` | ip 타입 TG 추가, 리스너가 TG 별 가중치를 받도록 변경 (기본값 kubeadm 100 / eks 0) |
| `90-observability-alarms` | 노드 평균 CPU, `CPUSurplusCreditsCharged` 알람 추가 |
| `10-global` | 단계 5 에서 자체 OIDC 제거 (`prevent_destroy` 해제 후 apply) |

---

## 6. 인스턴스 타입 근거

### 실측 (2026-10-22 ~ 24, 클러스터 기동 9시간, 1시간 평균 CPU)

| ASG | 평균 | 가장 높은 시간 | 5분 최대 |
|---|---|---|---|
| 워커 (`t4g.large` × 2) | **10.4%** | 22.2% | 62% |
| CP-a (`t4g.medium`) | 26.0% | 47.5% | 82% |

5분 최대값은 매일 기동할 때 파드가 한꺼번에 뜨는 구간입니다.

### 버스트형(T)을 고른 이유
- 워커 평균 10% 로 `t3a.large` 기준선(30%)보다 훨씬 낮고, 짧게 튀는 패턴이 버스트형에 맞습니다.
- 같은 2 vCPU · 8 GiB 에서 고정 성능 타입보다 쌉니다 (`t3a.large` 약 $0.075/h, `m6a.large` 약 $0.086/h, us-east-1 온디맨드 근사치).
- 노드당 최대 파드 수도 더 많습니다 (`t3a.large` 35, `m6a.large` 29).
- 노드 평균 CPU 가 **약 41%** 를 넘으면 초과 크레딧 요금 때문에 `m6a.large` 가 더 싸집니다. `90` 알람으로 이 기준을 감시합니다.
- kubeadm CP(`t3a.medium`, 기준선 20%)는 CP-a 가 기준선을 넘지만, 하루 몇 시간 기동이라 초과 요금이 작고 EKS 전환 후 없어지므로 그대로 둡니다.

### 반드시 지킬 조건: unlimited 모드
standard 모드에서 크레딧이 떨어지면 CPU 가 기준선으로 묶입니다. 스케줄러는 vCPU 전체를 쓸 수 있다고 보고 파드를 배치하므로, liveness probe 실패와 연쇄 재시작으로 이어집니다.
launch template 에 `cpu_credits = "unlimited"` 를 명시합니다.

### 부하 테스트를 고려했을 때
- unlimited 모드에서는 크레딧과 관계없이 vCPU 를 100% 쓸 수 있어 측정값이 왜곡되지 않습니다.
- 매일 재생성이라 크레딧은 기동 시간 동안 쌓인 양과 쓴 양으로 정산됩니다. 8시간 기동 중 4시간을 100% 로 써도 초과 요금은 노드당 약 $0.20 입니다.
- 부하 생성기(k6 등)는 클러스터 노드 밖에서 실행합니다.
- CPU 외에 ENA 대역폭 지표(`bw_out_allowance_exceeded`)도 함께 기록합니다. T 계열은 네트워크도 버스트형입니다.
- 같은 시나리오를 **`m6a.large` 로 한 번 비교 측정**해 처리량 · p95 지연 · 비용을 나란히 기록합니다.

> 실측값은 실제 트래픽이 거의 없는 상태의 9시간입니다. arm64 → amd64 변경 후 첫 주 값을 새 기준으로 다시 기록합니다.

---

## 7. 남은 결정

| 항목 | 선택지 | 결정 시점 |
|---|---|---|
| 배포 결과 SNS 알림 | **결정 (단계 3)**: ② 계열. 성공은 root PostSync hook Job, 실패는 CronJob `deploy-notify-watch`(1분, root Failed · Error 감지)가 SNS 발행. SyncFail hook 은 시간 제한 · 수동 종료 sync 에서 실행되지 않아 CronJob 으로 대체 | 단계 3 (완료) |
| 병행 기간 CronJob 중복 실행 | 한쪽 클러스터만 활성화하는 values 토글 등 | 단계 4 |
| 인스턴스 가격 | Pricing API 로 재확인 | 단계 1 |

---

## 8. Before / After 기록

진행하면서 채웁니다.

| 항목 | kubeadm | EKS |
|---|---|---|
| 매일 apply 소요 시간 | | |
| 매일 destroy 소요 시간 | | |
| 수동 명령 수 | | |
| Ansible 역할 수 (메인 클러스터) | | |
| 하루 비용 (CP 또는 클러스터 요금 포함) | | |
| 노드 평균 CPU (amd64 첫 주) | | |
| 부하 테스트 처리량 · p95 (`t3a` / `m6a`) | | |
| [1장](#1-배경-왜-eks-로-옮기는가) 제약 4가지의 해결 확인 | | |
