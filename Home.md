# 🏠 AutoOps Wiki
 
> 자연어로 AWS 인프라를 설계·배포함과 동시에, GCP 재해복구(DR) 환경이 자동으로 준비되는 멀티클라우드 자동화 플랫폼
 
---
 
## 프로젝트 개요
 
| 항목 | 내용 |
|------|------|
| 서비스명 | AutoOps |
| 한 줄 정의 | 자연어 입력 → AWS 인프라 자동 배포 → GCP DR 자동 준비 |
| 목표 RTO | 12분 이내 |
| 목표 RPO | 3분 이내 |
| 주요 리전 | AWS `us-west-2` / GCP `us-west1` |
 
---
 
## 팀 구성 및 역할

역할 | 이름 | 담당 파트 | 주요 책임
-- | -- | -- | --
팀장 (PM) | 김태승 | 전체 | 일정 관리 · 문서화 · 두 파트 통합 조율 · 발표 주도
아키텍트 | 김태승 | MirrorOps | 멀티클라우드 시스템 구조 설계 · 인프라 아키텍처 결정 · 이벤트 파이프라인 설계
테크 리드 | 김영찬 | CraftOps | 핵심 기술 구현 주도 · DAG 엔진 · LLM 파이프라인 · Terraform Runner
QA/DevOps 리드 | 김영찬 | CraftOps | CI/CD 파이프라인 · 보안 스캔 통합 · 코드 품질 관리 · 배포 자동화


---
 
## Wiki 구성 안내
 
### 프로젝트 이해
- [🎯 Project Story & Features](Project-Story-and-Features) — 기획 의도와 서비스 전체 흐름
- [🛠️ Tech Stack & Decisions](Tech-Stack-and-Decisions) — 기술 선정 이유와 대안 비교
- [🏛️ Architecture](Architecture) — 시스템 아키텍처 및 모듈 연동 구조
### 모듈 상세
- [⚙️ CraftOps](CraftOps-Overview) — 인프라 프로비저닝 모듈
- [🪞 MirrorOps](MirrorOps-Overview) — DR 자동화 모듈
### 운영 및 협업
- [🖥️ Infrastructure Setup](Infrastructure-Setup)
- [🚀 CI/CD Pipeline](CI-CD-Pipeline)
- [🤝 Collaboration Guide](Collaboration-Guide)
- [📈 Scenario & Testing](Scenario-and-Testing)
- [⚡ Performance & Cost](Performance-and-Cost)
- [🔥 Troubleshooting](Troubleshooting)
### 기록
- [📝 Meetings & Feedback](Meetings-and-Feedback)
- [🌟 Retrospective & Vision](Retrospective-and-Vision)
---
 
> 마지막 업데이트: 🚧 작성 예정