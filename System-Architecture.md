# System Architecture

## 개요
![온프레미스 아키텍처](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team04/blob/develop/docs/images/Onpremise-Architecture.jpg)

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
| 개발자 → kubectl, DB 관리 | Tailscale |
| 파드 → DB VM, 노드 간 통신 | Tailnet (kubelet `node-ip`를 Tailnet IP로 고정) |
| chat-bot-service → GCP llm-service | 인터넷 (HTTPS, WIF 인증) |
| 결제 → 토스 API | 인터넷 (HTTPS) |

- 각 노드들은 Tailscale에서 자동으로 부여하는 IP 주소를 가지게 됩니다.
- 각 pod들은 10.0.0.0/16 대역의 네트워크 주소를 가지게 됩니다.



## 컴퓨트
## 데이터 계층
## 인증
## 프론트엔드
## CI/CD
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
