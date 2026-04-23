# ⚙️ CraftOps
 
> **담당**: 김영찬
> **철학**: "자연어로 설계하고, AI가 검증하며, 사람이 최종 결정한다" (Guided, Not Magic)
 
---
 
## 모듈 개요
 
🚧 작성 예정
 
---
 
## DAG 의존성 엔진
 
> 리소스 간 관계를 그래프 구조로 관리하여 선행 리소스 누락을 방지
 
### 동작 방식
 
🚧 작성 예정
 
### 지원 리소스 (16개)
 
🚧 작성 예정
 
---
 
## Validation Loop (4단계)
 
| 단계 | 도구 | 설명 |
|------|------|------|
| 1. Validate | terraform validate | 문법 검사 |
| 2. 보안 스캔 | tfsec + checkov | CIS Benchmark 기반 |
| 3. 비용 예측 | Infracost | 월 비용 산출 |
| 4. Plan | terraform plan | 변경 사항 사전 확인 |
 
### Self-Correction Loop
 
🚧 작성 예정
 
---
 
## Terraform Runner (Ephemeral ECS Task)
 
### 실행 흐름
 
🚧 작성 예정
 
### State 관리
 
| 항목 | 값 |
|------|----|
| Backend | S3 (`autoops-terraform-state`) |
| Lock | DynamoDB (`autoops-terraform-lock`) |
 
### Partial Failure 대응
 
| 옵션 | 설명 |
|------|------|
| Resume | 현재 State 보존 후 재실행 |
| Fix & Retry | 수정 후 재시도 |
| Full Destroy | 전체 정리 |
 
---
 
## Gemini API 연동
 
🚧 작성 예정