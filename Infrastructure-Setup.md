# 🖥️ Infrastructure Setup
 
---
 
## 리전 정책
 
| 구분 | 리전 | 비고 |
|------|------|------|
| AutoOps 플랫폼 인프라 | `us-west-2` (오레곤) | 고정 |
| 사용자 인프라 배포 | 자유 선택 (기본값 `us-west-2`) | CraftOps 위저드에서 선택 |
| GCP DR | `us-west1` (오레곤) | actual 페일오버 시 리소스 생성 |
 
> 서울 리전은 타 프로젝트 팀 사용 중으로 오레곤 리전 사용
 
---
 
## AWS 리소스 구성
 
🚧 작성 예정
 
---
 
## GCP DR 환경
 
🚧 작성 예정
 
---
 
## IAM / 보안 설계
 
### Cross-Account IAM Role
 
🚧 작성 예정
 
### ECS Task IAM 체계
 
| Role | 주체 | 역할 |
|------|------|------|
| AutoOpsExecutionRole | ECS 에이전트 | ECR pull · CW 로그 스트림 생성 |
| AutoOpsTaskRole | 컨테이너 내 애플리케이션 | S3 State · sts:AssumeRole · ECS RunTask |
 
🚧 상세 정책 작성 예정