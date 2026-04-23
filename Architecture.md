# 🏛️ Architecture
 
---
 
## 전체 시스템 흐름도
 
```
[사용자 — 브라우저]
        │ HTTPS
        ▼
[S3 + CloudFront — React SPA]
        │ REST API / WebSocket
        ▼
[ALB → ECS Fargate — FastAPI]
  비즈니스 로직 · AI 호출 · Runner 오케스트레이션
        │
   ┌────┴──────────────────────────┐
   ▼                               ▼
[CraftOps]                    [MirrorOps]
Ephemeral ECS Task            AWS Config + boto3
 → terraform init              → 리소스 감지
 → Validation Loop 4단계       → 룰 기반 매핑
 → terraform apply             → Bedrock 보완
 → CloudWatch 스트리밍         → GCP Terraform 생성
 → EventBridge 이벤트 발행     → DR Package → S3
```
 
---
 
## CraftOps ↔ MirrorOps 연동 구조
 
| 항목 | 값 |
|------|----|
| 연동 방식 | AWS EventBridge |
| EventBridge source | `autoops.craftops` |
| 디바운싱 | SQS 5분 |
| 트리거 조건 | CraftOps terraform apply 완료 이벤트 |
 
---
 
## EventBridge 이벤트 설계
 
🚧 작성 예정
 
---
 
## API 명세
 
🚧 작성 예정 — 상세 내용은 별도 문서 또는 Swagger 참조
 
---
 
## DB 스키마 (ERD)
 
🚧 작성 예정