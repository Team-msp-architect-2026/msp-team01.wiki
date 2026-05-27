# 🏛️ Architecture
 
---
 
## 전체 시스템 흐름도
 
<img width="1081" height="1089" alt="제목 없는 다이어그램 drawio-2" src="https://github.com/user-attachments/assets/7c02049d-d5bd-416e-b319-50685c508cc9" />
 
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