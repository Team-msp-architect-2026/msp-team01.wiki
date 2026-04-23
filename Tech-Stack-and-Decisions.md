# 🛠️ Tech Stack & Decisions
 
---
 
## 기술 스택 요약
 
### Frontend
 
| 기술 | 역할 | 담당 |
|------|------|------|
| React + TypeScript + Tailwind CSS + shadcn/ui | 대시보드 + 위저드 UI | 공동 |
| S3 + CloudFront | 정적 SPA 호스팅 | 공동 |
| WebSocket (클라이언트) | terraform apply 실시간 로그 수신 | 공동 |
 
### Backend
 
| 기술 | 역할 | 담당 |
|------|------|------|
| Python FastAPI + ECS Fargate | 비즈니스 로직 · AI 호출 | 공동 |
| Python DAG (자체 구현) | 리소스 의존성 그래프 | 김영찬 |
| Gemini API 2.5 Flash | Terraform HCL 생성 + Self-Correction | 김영찬 |
| AWS Bedrock (Claude Sonnet) | AWS→GCP 리소스 변환 보완 | 김태승 |
| Ephemeral ECS Task | terraform init/validate/plan/apply 실행 | 김영찬 |
| AWS Config + boto3 | 실시간 리소스 상태 수집 | 김태승 |
| 룰 기반 매핑 엔진 | AWS→GCP 표준 리소스 변환 | 김태승 |
| Skopeo | ECR → GCR 이미지 복사 | 김태승 |
 
### Infrastructure
 
| 기술 | 역할 | 담당 |
|------|------|------|
| Terraform CLI v1.14.8 | 멀티클라우드 IaC | 공동 |
| EventBridge + SQS | CraftOps → MirrorOps 트리거 | 김태승 |
| RDS PostgreSQL | 서비스 메인 DB | 공동 |
| Cognito | 사용자 인증 | 공동 |
 
### CI/CD & 보안
 
| 기술 | 역할 |
|------|------|
| GitHub Actions | 플랫폼 자체 배포 자동화 |
| tfsec + checkov | CIS Benchmark 기반 보안 스캔 |
| Infracost | terraform plan 기반 월 비용 산출 |
 
---
 
## 기술 선정 배경
 
### Gemini 2.5 Flash 선택 이유
 
🚧 작성 예정
 
### Ephemeral ECS Task 선택 이유
 
🚧 작성 예정
 
### Warm Standby 전략 선택 이유
 
🚧 작성 예정
 
---
 
## 대안 비교
 
🚧 작성 예정