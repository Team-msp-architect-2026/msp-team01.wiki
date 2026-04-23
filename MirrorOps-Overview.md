# 🪞 MirrorOps
 
> **담당**: 김태승
> **철학**: "AWS 인프라가 배포되는 순간, GCP DR이 자동으로 준비된다" (Event-Driven)
 
---
 
## 모듈 개요
 
🚧 작성 예정
 
---
 
## 리소스 감지
 
> EventBridge 트리거 → AWS Config + boto3로 배포된 리소스 자동 수집
 
### 동작 방식
 
🚧 작성 예정
 
---
 
## AWS → GCP 매핑
 
### 매핑 전략
 
| 방식 | 대상 | 신뢰도 |
|------|------|--------|
| 룰 기반 매핑 엔진 | 표준 리소스 6개 | auto |
| Bedrock (Claude Sonnet) 보완 | 복잡한 리소스 5개 | review |
 
### 지원 GCP 리소스 (11개)
 
🚧 작성 예정
 
---
 
## DR Package 구조
 
> Terraform 코드 + 컨테이너 이미지 + DB 스냅샷을 패키징하여 S3에 저장
 
| 구성 요소 | 저장 위치 | 설명 |
|-----------|-----------|------|
| GCP Terraform 코드 | S3 (`autoops-dr-packages`) | 🚧 |
| 컨테이너 이미지 tar | S3 (`autoops-dr-packages`) | Skopeo로 ECR→GCR 복사 |
| RDS 스냅샷 | S3 (`autoops-dr-packages`) | Cross-Account Export |
 
---
 
## Warm Standby 전략
 
| 항목 | 값 |
|------|----|
| 목표 RTO | 12분 이내 |
| 목표 RPO | 3분 이내 (동기화 시점 기준) |
| GCP 상시 운영 여부 | X (DR Package 상시 최신화) |
| 비용 절감률 | Hot Standby 대비 약 90% 이상 |
 
### 페일오버 실행 흐름
 
🚧 작성 예정