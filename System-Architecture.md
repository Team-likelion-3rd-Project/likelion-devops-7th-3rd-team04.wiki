# System Architecture

## 개요
![아키텍처]({{이미지 경로}})

{{전체 구조 요약}}

## 단계별 환경
| 단계 | 환경 | 배포 대상 | 배포 방식 |
|------|------|-----------|-----------|
| 1 | 온프레미스 VM (kubeadm 멀티노드) | {{develop}} | {{GitHub Actions → Gitlab → Gitlab Container Registry → Service}} |
| 2 | AWS 3Tier (EC2 + kubeadm) | {{main}} | {{GitHub Actions → Gitlab + ArgoCD → ECR → EKS + GitOps}} |
| 3 | AWS EKS/ECS (Terraform) | {{main}} | {{GitHub Actions + Terraform}} |

## 네트워크 구조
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
