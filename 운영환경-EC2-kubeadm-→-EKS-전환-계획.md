# 운영환경 EC2 kubeadm → EKS 전환 계획

운영(prod) 메인 클러스터를 **EC2 + kubeadm(1단계)** 에서 **EKS(2단계)** 로 옮긴 계획과 기록입니다.
무엇을 어떤 순서로 바꿨는지, 각 결정의 이유, 전환 결과를 정리합니다.

> **2026-11-03 전환 완료** (LDP-202, v1.0.2 릴리스 직후). 지금 운영 메인 클러스터는 `72-main-cluster-eks` 입니다. 전환 기록은 [3장 단계 5](#단계-5-블루그린-전환), 결과는 [8장](#8-before--after-기록)에 있습니다.

- 대상: AWS `us-east-1` 운영 환경 메인 클러스터. 결제 VPC(`60` · `61`)와 온프레미스 개발 환경은 범위 밖입니다.
- 스택 경계(어떤 스택이 바뀌었는지)는 [AWS 인프라 Terraform 스택 설계 — 7. EKS 전환](AWS-인프라-Terraform-스택-설계#7-eks-전환) 을 따릅니다.
- 도면: [cloud-architecture-EKS.png](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team04/blob/develop/docs/images/cloud-architecture-EKS.png) (전환 전: [cloud-architecture-EC2-kubeadm.png](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team04/blob/develop/docs/images/cloud-architecture-EC2-kubeadm.png))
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
| 4 | EKS 스택 구현 | 플랫폼 | 준비: `51-pod-roles` · `30` · `80` · `90` 사전 변경 (LDP-200, #410). 구현: `72-main-cluster-eks` ([4장](#4-eks-구성)), GCP WIF AWS Provider (LDP-201) | 완료 |
| 5 | 블루/그린 전환 · 정리 | 트래픽 | ALB 가중치 이동 후 `70` 제거 (LDP-202). 관련 Ansible 역할 · 자체 OIDC 코드 삭제는 남음 | 전환 완료 (11-03), 코드 정리 대기 |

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
  - 병행 기간 RDS 연결이 두 배가 되므로 메인 RDS 를 `db.t4g.micro` → `small` 로 올렸습니다 (`max_connections` 실측 68). 이후 부하 테스트 4차 결과로 HPA 최대일 때 연결 수(약 135)에 맞춰 `medium`(151)으로 다시 올렸습니다 (LDP-259).
  - 한쪽에서만 돌아야 하는 작업(마이그레이션 hook · seed · llm-ingest · 배포 알림 · Alertmanager)은 `72` 의 `enable_singleton_workloads` 토글로 0/100 이후에 EKS 쪽을 켰습니다 (LDP-214). 지금 기본값은 true 입니다.
- 되돌릴 때는 가중치만 이전 값으로 apply 합니다.
- 전환이 끝나면 `80` 의 kubeadm Target Group · 가중치를 지우고 `70` 을 제거합니다.

**실제 진행 (2026-11-03)**

| 시각 | 단계 | 내용 |
|---|---|---|
| — | `72` apply | 15분 35초 (클러스터 생성 10분 58초), 첫 root sync 20분 53초 |
| 12:28:54 | 90 / 10 | EKS 실제 비중 11.5% |
| 12:42:57 | 0 / 100 | |
| 12:54 | 싱글턴 토글 | root 자동 sync 2분. 마이그레이션 hook · seed · llm-ingest 성공, 파드 재시작 없음 |
| 이후 | `80` · `90` 분리 | kubeadm Target Group · 가중치 · 알람 제거 |
| 13:14 – 13:17 | `70` destroy | 리소스 315개 |

- 전환 중 k6 로 조회 요청(GET)을 계속 보냈습니다. **3013건 중 실패 0**, 응답 시간 kubeadm 9–12ms ≈ EKS 11–12ms, RDS 연결 최대 20.
- kubeadm ↔ EKS 부하 테스트 비교는 하지 않기로 했습니다. 부하 테스트는 EKS 에서만 진행합니다 ([성능 테스트](성능-테스트)).

**전환 중 만난 문제**

| 문제 | 원인 | 조치 |
|---|---|---|
| `80` apply 가 `ResourceInUse` 로 실패 | Terraform 이 지워지는 Target Group 을 그것을 참조하던 리스너 수정보다 먼저 삭제 | `-target=aws_lb_listener.https[0]` 을 먼저 apply 한 뒤 나머지 apply |
| 90/10 구간에 eks Target Group 4xx 증가 | `grafana.` 도 같은 가중치로 갈려 EKS Grafana 401 이 잡힘 | 서비스와 무관. 0/100 이후 kubeadm Grafana 는 SSM 포트 포워딩으로만 접속 |
| `70` 을 exclude 했는데 디렉터리에서 직접 실행하면 315개 생성 plan | `exclude { actions = ["all"] }` 는 `run --all` 에서만 빠짐 | `no_run = true` 추가 |
| 첫 root sync 가 15분 시간 제한으로 Failed (11-02 사전 apply) | 대기 대부분이 파드 기동이 아니라 다음 wave 까지의 간격 | `argocd_sync_timeout_seconds` 1800 |

---

## 4. EKS 구성

| 항목 | kubeadm (전환 전) | EKS | 이유 |
|---|---|---|---|
| 버전 | 1.35 (단계 2 완료) | **1.35** (`upgrade_policy = STANDARD`) | 아래 [버전 선택](#버전-선택). 연장 지원 요금으로 넘어가지 않게 고정 |
| Control Plane | EC2 3대 + 내부 NLB | AWS 관리 | etcd · CP 운영 부담 제거 |
| 노드 | Ubuntu 22.04, ASG | **AL2023 amd64, Managed Node Group** | 이미지 호환은 CPU 아키텍처만 같으면 됨. EKS 에서는 Ansible 이 노드를 다루지 않아 OS 를 맞출 이유가 없음 |
| 인스턴스 | 워커 `t3a.large` × 2 (단계 1 이후) | **`t3a.large`, unlimited 명시.** 노드 그룹 4개 — 아래 [노드 그룹](#노드-그룹) | [6장](#6-인스턴스-타입-근거) |
| 노드 수 조절 | 고정 (ASG desired) | **Cluster Autoscaler** (app 노드 그룹, Pending 파드 기준) | 부하 테스트에서 HPA 로 늘어난 파드가 들어갈 자리 확보 (LDP-227) |
| CNI | Calico VXLAN (pod CIDR `10.0.0.0/16`) | **VPC CNI + prefix delegation** | 아래 [CNI](#cni-calico--vpc-cni) |
| 파드 권한 | 자체 OIDC(S3) + IRSA | **EKS Pod Identity** | 아래 [파드 권한](#파드-권한-pod-identity) |
| 진입점 | ALB → instance TG `:30080` → NodePort → Traefik | ALB → **ip TG → Traefik 파드** | 아래 [진입점](#진입점-targetgroupbinding) |
| API 접근 | SSM 으로 CP 노드 접속 | **public + private endpoint, 작업자 IP/32 만 허용** | 아래 [API 접근](#api-접근) |
| 클러스터 부트스트랩 | Ansible (노드 안에서 실행) | **Terraform helm provider 로 ArgoCD 까지만 설치, 나머지는 ArgoCD** | 운영 수동 작업 0 |
| 애드온 | Ansible (Calico, CCM, NTH, ECR credential provider) | EKS 애드온 (vpc-cni, coredns, kube-proxy, eks-pod-identity-agent, aws-ebs-csi-driver) + AWS Load Balancer Controller | 버전 호환을 AWS 가 관리. NTH · lifecycle hook · join 이 필요 없어짐 |
| 결제 서버 연결 | `71-payment-link` private zone 이름 | 같음 | 메인 VPC Resolver 가 해석하므로 변경 없음 |
| GCP Vertex AI 인증 | WIF OIDC Provider (자체 발급자) | **WIF AWS Provider** | 아래 [GCP 인증](#gcp-인증-wif-aws-provider) |

### 노드 그룹

처음에는 노드 그룹 하나(2~4대)로 시작했습니다. 부하 테스트 3차(11-06)에서 나온 문제 때문에 성격별로 나눴고 (LDP-248, #522), 4차(11-09) 뒤 platform 을 AZ 별 2대로 늘렸습니다 (LDP-259, #545).

| 노드 그룹 | 서브넷 | 노드 수 | 올라가는 파드 | 구분 |
|---|---|---|---|---|
| `platform-a` · `platform-b` | worker a · b | **AZ 별 1대 고정** (min = max = 1, Autoscaler 대상 아님) | 운영 도구 · 챗봇 | 라벨 `role=platform`, taint `dedicated=platform:NoSchedule` |
| `app-a` · `app-b` | worker a · b | AZ 별 1~3대 (Autoscaler) | 앱 서비스, Traefik | 라벨 `role=app` |

평소 최소 4대(platform 2 + app 2), 최대 8대입니다. platform 위 운영 도구는 두 종류로 나눠 둡니다.

| 배치 | 대상 |
|---|---|
| 2개 · AZ 마다 1개 + PDB | Cluster Autoscaler · LB Controller · ESO · cert-manager · ArgoCD server / repo-server · Alertmanager · chat-bot · llm |
| 1개 | Prometheus (EBS 가 AZ 에 묶임) · Grafana · kube-state-metrics · mysql-exporter · Prometheus Operator · n8n · ArgoCD application-controller / redis |

platform 을 2대로 늘린 이유: 1대일 때는 그 노드가 사라지면 Autoscaler · LB Controller(대상 등록) · ESO 가 함께 멈췄습니다. 한 AZ 장애에도 이 도구들이 계속 돌게 하려는 것으로, 아키텍처 도면의 구성과도 맞춥니다.

나눈 이유:
- **시스템 파드 쏠림:** 한 노드에 몰린 운영 도구 파드가 앱 분산 규칙(`DoNotSchedule`) 계산에 섞여, 확장한 파드가 Pending 되거나 노드가 필요 이상 늘었습니다. platform 노드를 분산 계산에서 빼서(`nodeTaintsPolicy: Honor`) 해결했습니다.
- **AZ 재조정으로 노드 종료:** 노드 그룹 하나가 두 AZ 에 걸치면 ASG `AZRebalance` 가 AZ 균형을 맞추려고 노드를 종료합니다. 11-06 에 이 때문에 Prometheus 노드가 종료되어 지표가 사라졌습니다. app 그룹을 AZ 마다 하나씩 두고, Autoscaler `balance-similar-node-groups` 로 두 그룹 크기를 비슷하게 맞춥니다.
- **축소 막힘:** emptyDir 을 쓰는 파드(배포 알림 CronJob · Alertmanager, 4차에서 traefik · ebs-csi-controller)가 Autoscaler 의 노드 축소를 막았습니다. `safe-to-evict` 를 붙이고 Prometheus 는 EBS PVC 로 옮겼습니다. ebs-csi-controller 는 EKS 애드온이라 `72` 의 애드온 설정(`configuration_values`)으로 붙입니다.
- taint 키로 `CriticalAddonsOnly` 를 쓰지 않습니다. coredns · ebs-csi-controller 가 허용하는 taint 라 둘 다 platform 노드로 몰릴 수 있기 때문입니다.

노드 수는 고정 목표(예: "평소 2대")로 두지 않고, requests 여유 · 비용 · 급증 구간 p95 를 보고 정합니다.

운영에서 주의할 점:
- Autoscaler 가 바꾼 desired 를 apply 가 되돌리지 않게 `ignore_changes = [desired_size]` 를 둡니다.
- min · max 를 바꿀 때 지금 desired 가 새 범위 밖이면 EKS 가 거절합니다. `aws eks update-nodegroup-config` 로 min · max · desired 를 먼저 맞춘 뒤 `72` 를 apply 합니다.
- destroy 하면 Prometheus EBS 가 남습니다(클러스터가 통째로 지워져 EBS CSI 가 볼륨을 지우지 못함). `72` 가 클러스터 삭제 뒤 태그로 볼륨을 찾아 지웁니다.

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

| | Calico VXLAN (전환 전) | VPC CNI |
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
- **구현:** 처음에는 권한 정책을 모듈로 나누고 클러스터별 Role 을 만들 계획이었지만, **Role 하나에 신뢰 정책 두 개**(IRSA + Pod Identity)로 바꿨습니다 (LDP-200). Role 은 `70` 에서 새 스택 `51-pod-roles` 로 옮겼습니다.
  - 이유: Secret · 큐 · 버킷 · 알림 토픽의 리소스 정책이 Role **이름**으로 허용합니다. 클러스터별 Role 을 만들면 이 정책들(🔒 스택 포함)을 모두 고쳐야 합니다. GCP WIF 조건도 Role 하나로 단순해집니다.
  - Pod Identity 신뢰는 `pods.eks.amazonaws.com` 의 AssumeRole · TagSession 을 허용하고, 요청 태그의 namespace · ServiceAccount 와 `72` 클러스터 ARN 으로 제한합니다.
  - `72` 는 `51` 의 Role 에 Pod Identity Association 만 만듭니다. LB Controller · EBS CSI · Cluster Autoscaler 처럼 EKS 에만 있는 Role 은 `72` 안에 둡니다.
- 노드 launch template 의 IMDS hop limit 을 1 로 두어 컨테이너가 노드 Role 을 쓰지 못하게 합니다. 파드는 Pod Identity 로만 권한을 받습니다.
- `10-global` 의 자체 OIDC(S3 discovery 문서, IAM OIDC Provider)와 `51` 의 IRSA 신뢰는 아직 코드에 남아 있습니다 (정리 대기). 쓰지 않는 신뢰 진입점을 남기지 않기 위해 지울 예정입니다.

### GCP 인증: WIF AWS Provider

kubeadm 에서는 llm-service 의 ServiceAccount 토큰을 GCP WIF OIDC Provider 가 자체 발급자(`10-global` S3)로 검증했습니다. EKS 는 클러스터마다 발급자 URL 이 바뀌어 같은 방식을 쓸 수 없습니다.

| 방식 | 판단 |
|---|---|
| 매일 바뀌는 EKS 발급자로 OIDC Provider 갱신 | 🔒 `14-gcp-llm` 을 매일 바꿔야 하고 `72` 가 Google provider 를 가져야 함 — 기각 |
| **WIF AWS Provider (선택)** | 파드가 Pod Identity 로 받은 AWS 자격 증명으로 GCP STS 를 호출 → `llm-service-prod` 서비스 계정 impersonate. 조건은 assumed-role `team04-hotel-llm-service` · `llm-ingest` |

- google-auth 의 기본 AWS 자격 증명 조회는 환경변수와 IMDS 만 읽고 Pod Identity 를 읽지 못합니다. 그래서 llm-service 에 boto3 로 자격 증명을 넘기는 supplier 를 추가했습니다. 온프레미스(SA 키)는 분기 순서상 영향이 없습니다.
- AWS Provider 는 새 ID `main-cluster-aws` 로 추가했습니다. 기존 OIDC Provider `main-cluster` 는 남아 있습니다 (Pool · Provider ID 는 삭제 후 30일 동안 다시 쓸 수 없음).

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
- VPC CNI 파드는 노드 ENI 의 SG 를 씁니다. 노드에 클러스터 SG 와 `main_worker` SG 를 함께 붙여서, ALB → Traefik 파드(`:8000`, M16) · 파드 → DB · Valkey · PrivateLink 규칙을 `main_worker` 기준 그대로 씁니다. launch template 에 SG 를 지정하면 클러스터 SG 가 자동으로 붙지 않아 둘 다 적습니다.
- Target Group 에 대상이 없으면 `UnHealthyHostCount` 지표도 없어, 클러스터가 뜨기 전에는 `90` 의 unhealthy 알람이 울리지 않습니다.

### API 접근

Terraform 은 `terragrunt apply` 를 실행한 PC 에서 돌아갑니다.

| provider | 접속 대상 | PC 에서 접근 |
|---|---|---|
| AWS (클러스터, 노드 그룹, Access Entry, Pod Identity) | AWS 서비스 API | 항상 가능 |
| helm / kubernetes (ArgoCD 설치) | **클러스터 API 서버** | endpoint 설정에 따라 다름 |

kubeadm 에서는 클러스터 내부 설치를 노드 위의 Ansible 이 해서 이 문제가 없었습니다.
EKS 에서는 helm provider 가 PC 에서 API 서버로 직접 연결하므로 다음과 같이 구성합니다.

- endpoint 를 **public + private** 으로 열고, `public_access_cidrs` 는 **작업자 IP/32** 를 변수로 받습니다.
- 인증은 **Access Entry 를 명시적으로 등록**합니다 (`authentication_mode = "API"`, `bootstrap_cluster_creator_admin_permissions = false`). 클러스터 생성자에게 자동으로 관리자 권한을 주는 기본 설정에 맡기지 않습니다.
- 노드와 파드는 private endpoint 를 씁니다.
- 작업자 PC 의 kubectl 접속은 `infra/terraform/live/prod/eks-kubeconfig.sh` 로 kubeconfig 를 만듭니다. 클러스터를 매일 다시 만들므로 재생성 후 다시 실행합니다. Access Entry 에 등록된 주체만 접속할 수 있습니다.

검토 후 제외한 방식:
- private only + SSM 포트 포워딩: apply 중 터널을 유지해야 하고 provider 주소를 바꿔야 해서 일괄 apply 와 맞지 않습니다.
- Tailscale subnet router: 운영 환경은 tailnet 에 등록하지 않는다는 원칙에 어긋납니다.
- EKS Capabilities 의 관리형 Argo CD: IAM Identity Center 가 필수이고 시간당 추가 요금이 있으며, kubeadm 의 직접 설치 ArgoCD 와 구성이 달라집니다.

---

## 5. 다른 스택의 변경

| 스택 | 변경 | 상태 |
|---|---|---|
| `20-network` | 서브넷 role 태그는 **쓰지 않음** (TargetGroupBinding 만 써서 컨트롤러가 LB 를 만들지 않음). 변수만 기본 빈 값으로 유지. CP 서브넷 토글 `enable_control_plane_subnets` 를 false 로 | 태그 제외 확정 (10-30), CP 서브넷 토글은 정리 대기 (기본값 true) |
| `30-security` | ALB SG ↔ 워커 SG Traefik 컨테이너 포트(`8000`) 규칙 M16 **추가** (30080 규칙 M2 는 교체하지 않고 병행). CP SG 토글 `enable_control_plane` 을 false 로 | M16 완료, M2 · CP SG 정리 대기 |
| `51-pod-roles` | 새 스택. 파드 Role 을 `70` 에서 옮기고 Pod Identity 신뢰 추가 | 완료 |
| `80-main-edge` | ip 타입 TG 추가, 리스너 가중치(kubeadm 100 / eks 0) → 전환 후 kubeadm TG · 가중치 제거 | 완료 |
| `90-observability-alarms` | Target Group 별 unhealthy 알람, `CPUSurplusCreditsCharged` 계정 합계 알람 (Metrics Insights). 노드 평균 CPU 는 Prometheus 규칙 `WorkerCpuAboveT3aBreakEven` | 완료 |
| `41-main-data` | 병행 기간 연결 수 대비 RDS `db.t4g.micro` → `small` (이후 LDP-259 에서 `medium` · Multi-AZ 기본) | 완료 |
| `14-gcp-llm` | WIF AWS Provider `main-cluster-aws` 추가 | 완료 |
| `10-global` | 자체 OIDC 제거 (`prevent_destroy` 해제 후 apply) | 정리 대기 |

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
- 처음에는 같은 시나리오를 `m6a.large` 로 한 번 비교 측정하려 했지만, **하지 않기로 했습니다 (11-04).** unlimited 모드라 처리량은 같고 차이는 비용뿐입니다. 상시 운영을 가정하거나 손익분기 알람이 계속 울릴 때만 다시 봅니다.

> 실측값은 실제 트래픽이 거의 없는 상태의 9시간입니다. arm64 → amd64 변경 후 첫 주 값을 새 기준으로 다시 기록합니다.

---

## 7. 남은 결정

| 항목 | 선택지 | 결정 시점 |
|---|---|---|
| 배포 결과 SNS 알림 | **결정 (단계 3)**: ② 계열. 성공은 root PostSync hook Job, 실패는 CronJob `deploy-notify-watch`(1분, root Failed · Error 감지)가 SNS 발행. SyncFail hook 은 시간 제한 · 수동 종료 sync 에서 실행되지 않아 CronJob 으로 대체 | 단계 3 (완료) |
| 병행 기간 CronJob 중복 실행 | **결정 (단계 5)**: `72` 의 `enable_singleton_workloads` 토글. 마이그레이션 hook · seed · llm-ingest · 배포 알림 · Alertmanager SNS 를 0/100 이후 EKS 에서 켬 (LDP-214). 70 제거 후 기본값 true | 단계 5 (완료) |
| 인스턴스 가격 | Pricing API 로 재확인 | 확인 기록 없음 — 비용 추정은 온디맨드 근사치(`t3a.large` $0.0752/h)를 씀. Pricing Calculator 재확인 필요 |

### 전환 후 남은 일

| 항목 | 내용 |
|---|---|
| 코드 정리 | `70` 코드, Ansible AWS 전용 역할, `10-global` 자체 OIDC, `14` OIDC Provider, `51` IRSA 신뢰, `20` · `30` CP 토글 · 규칙 ([스택 설계 — 정리 대기](AWS-인프라-Terraform-스택-설계#정리-대기)) |
| 알림 오탐 | `KubeCPUOvercommit` (EKS requests 가 N-1 노드 용량 초과, kube-system 만 0.73 코어), `WorkerCpuAboveT3aBreakEven` (3시간 창이 기동 직후 구간을 포함해 매일 울림), Alertmanager SNS `Invalid parameter: Subject` (subject 미지정) — **3건 모두 처리**: SNS 제목 템플릿 고정 (#466), CPU 규칙을 같은 창의 비율로 바꿔 기동 직후 오탐 제거 · `KubeCPUOvercommit` 를 info 로 낮춰 Slack 에서 뺌 (#468, LDP-220). `KubeCPUOvercommit` 은 부하 테스트로 노드 · requests 를 정한 뒤 warning 으로 되돌릴 예정 |

---

## 8. Before / After 기록

| 항목 | kubeadm | EKS |
|---|---|---|
| 매일 apply 소요 시간 (클러스터 스택) | `70` 3분 16초 – 4분 05초. 노드 안 Ansible 부트스트랩이 apply 뒤에도 이어져, apply 시작부터 ALB 대상 전부 healthy 까지 약 7 – 8분 | `72` 15분 35초 (클러스터 생성 10분 58초, 11-03). 노드 합류 · 애드온 · ArgoCD 설치까지 apply 안에서 끝남 |
| 첫 배포 완료 (root sync) | 4분 57초 (10-27, 1.35, 앱 10개) | 20분 53초 (11-03, 앱 15개 — LB Controller · Autoscaler · kps 등 EKS 전용 앱 추가, wave 사이 대기가 대부분) |
| 매일 destroy 소요 시간 (클러스터 스택) | `70` 1분 40초 – 2분 33초 (README 실측), 11-03 전환 뒤 destroy 약 3분 (리소스 315개) | {{72 단독 실측 없음 — README 실측표에 72 행 추가 필요}} |
| 수동 명령 수 (재생성) | `terragrunt run --all apply` 1개. CP init · join, 워커 join, ArgoCD 설치는 user-data + Ansible 이 자동 | `terragrunt run --all apply` 1개. apply 전에 작업자 IP 가 `public_access_cidrs` 와 맞는지 확인 (helm provider 가 PC 에서 API 서버로 연결) |
| Ansible 역할 수 (메인 클러스터) | 13개 (`preflight` · `common` · `containerd` · `kubernetes` · `aws_control_plane` · `control_plane` · `calico` · `helm` · `aws_node_lifecycle` · `argocd` · `aws_ecr_credential_provider` · `aws_worker` · `worker_join`) | 0 (노드 · 클러스터 구성에 Ansible 을 쓰지 않음) |
| 비용 (상시 가동 추정, 시간당) | 약 $1.81 (CP 3대 · 내부 NLB 포함) | 약 $1.95 (EKS 클러스터 요금 포함, 노드 최소 4대 · RDS medium) — [비용 추정 2단계](운영환경-클라우드-비용-추정#운영환경-2단계-eks) |
| 노드 평균 CPU | 워커 10.4%, CP-a 26.0% (10-22 – 24, arm64 `t4g`, 트래픽 거의 없음 — [6장](#6-인스턴스-타입-근거)) | platform 노드 약 15% (11-10, 4차 이후 평소 상태). app 노드 평소 평균 {{실측 필요}} |
| 전환 중 응답 시간 (k6 조회) | 9–12ms | 11–12ms (3013건 실패 0) |
| 부하 테스트 처리량 · p95 | 비교하지 않음 | 4차 최종 구성 stress 1,000 요청/초 조회 p95 172ms ([성능 테스트 결과 1~4차](성능-테스트)) |

- 재생성 시간은 EKS 가 더 깁니다(클러스터 생성만 약 11분). 대신 클러스터 · 노드 구성 코드(Ansible 역할 13개, CP 교체 · drain 자동화)를 직접 운영하지 않게 됐고, 수동 명령 수는 같습니다.
- 비용은 클러스터 자체로는 줄었고(약 −$37/월), 늘어난 것은 운영 도구 전용 노드 · RDS 등급 상향 등 구성을 바꾼 결과입니다.

### [1장](#1-배경-왜-eks-로-옮기는가) 제약의 해결 확인

| 제약 | EKS 에서 | 확인 |
|---|---|---|
| etcd 쿼럼 상실 | AWS 관리 | 해당 없음 (Control Plane 없음) |
| etcd 백업 | AWS 관리 | 해당 없음 |
| CP 1대 교체 | CP ASG · reconcile timer · join token timer 제거 | `70` 제거로 함께 사라짐 |
| 워커 수명주기 | Managed Node Group 이 drain · 교체, Cluster Autoscaler 가 증설 · 축소 | 증설 확인 (11-05: Pending → 노드 추가 약 1분 24초), 축소는 emptyDir 파드 때문에 막혔다가 #522 · #545 로 해소 (4차: platform 노드 7시간 24분 종료 0). 노드 강제 종료 시험은 {{미실시}} |
