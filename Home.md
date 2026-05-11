# 🏠 AutoOps Wiki

> **"자연어로 설계하고, 이벤트로 동기화하며, 데이터로 복구한다."**
> 
> AutoOps는 인프라 구축의 병목, 반복적인 IaC 작성, 그리고 방치되는 재해복구(DR) 문제를 해결하기 위해 탄생했습니다. 본 위키 공간은 단순한 기능 설명을 넘어, **멀티클라우드 자동화 플랫폼을 구축하며 마주한 기술적 치열함과 모든 엔지니어링 의사결정의 기록**을 담고 있습니다.

프로젝트의 요약된 정보와 핵심 성과는 [README](../)에서 확인하실 수 있으며, 본 위키에서는 각 엔지니어링 단계별 상세한 딥다이브(Deep-dive) 문서를 제공합니다.

---

## 👥 팀원 및 역할 (The Team)

저희는 인프라 아키텍처의 자동화와 회복 탄력성(Resiliency)을 목표로 협업하는 **뚝딱**입니다.

| 역할 | 이름 | 담당 파트 | 주요 책임 | 깃허브 |
| :--- | :--- | :--- | :--- | :--- |
| **팀장 (PM) · 아키텍트** | 김&nbsp;태&nbsp;승| **MirrorOps** | 일정 관리 · 멀티클라우드 아키텍처 설계 · 이벤트 파이프라인 및 DR 전략 수립 | [@ashtonkim0302](https://github.com/ashtonkim0302) |
| **테크 리드 · DevOps 리드** | 김&nbsp;영&nbsp;찬 | **CraftOps** | DAG 엔진 및 LLM 파이프라인 설계 · Terraform Runner 구축 · CI/CD 및 보안 스캔 통합 | [@chan0896](https://github.com/chan0896) |

---

## 🗺️ 문서 안내 (Wiki Index)

원하시는 주제를 클릭하여 AutoOps의 상세한 엔지니어링 기록을 확인해 보세요.

### 🎯 기획 및 서비스 소개 (Project Story)
* **[Project Story & Features](Project-Story-and-Features):** 인프라 구축 병목과 방치되는 DR이라는 실무적 난제를 해결하기 위한 AutoOps의 탄생 배경과 9단계 사용자 여정을 소개합니다.

### 🏗️ 설계 및 환경 구성 (Design & Setup)
* **[Tech Stack & Decisions](Tech-Stack-and-Decisions):** LLM(Gemini)과 룰 기반 엔진의 하이브리드 전략을 선택한 이유, Warm Standby DR 전략의 경제적 가치 등 아키텍트로서의 치열한 기술 선정 배경을 다룹니다.
* **[Architecture](Architecture):** CraftOps와 MirrorOps가 EventBridge를 통해 유기적으로 연결되는 전체 시스템 흐름도와 멀티클라우드 통신 구조를 도면과 함께 설명합니다.
* **[Infrastructure Setup](Infrastructure-Setup):** AWS 공용 리소스와 GCP DR 환경 명세, 그리고 Cross-Account IAM Role을 통한 보안 설계 방식을 상세히 기술합니다.

### ⚙️ 핵심 모듈 딥다이브 (Core Modules)
* **[CraftOps (지능형 프로비저닝)](CraftOps-Overview):** Gemini 2.5 Flash 기반의 의도 분석, 리소스 선행 관계를 보장하는 DAG 엔진, 그리고 Ephemeral ECS Task 기반의 격리된 배포 환경을 파헤칩니다.
* **[MirrorOps (실시간 DR 자동화)](MirrorOps-Overview):** 리소스 변경 자동 감지(AWS Config), 룰 기반+Bedrock 하이브리드 매핑, 그리고 2단계 비동기 DR Package(Skopeo + RDS Export) 구조를 다룹니다.

### 🚀 자동화 및 협업 가이드 (Automation & Collaboration)
* **[CI/CD Pipeline](CI-CD-Pipeline):** GitHub Actions를 활용한 백엔드/프론트엔드 자동 배포와 멀티 아키텍처(amd64/arm64) 대응 빌드 파이프라인을 설명합니다.
* **[Collaboration Guide](Collaboration-Guide):** 팀원별 개발 환경 설정(Mac/WSL2), Alembic을 활용한 DB 마이그레이션 협업 규칙 등 팀의 효율적인 개발 프로세스를 기록합니다.

### 📈 검증 및 최적화 (Testing & Optimization)
* **[Scenario & Testing](Scenario-and-Testing):** 재해 상황을 가정한 페일오버 시나리오와 시뮬레이션 모드 vs Actual 모드 비교를 통해 목표 RTO(12분)와 RPO(3분)를 검증한 결과입니다.
* **[Performance Improvement](Performance-Improvement):** 시스템의 병목을 진단하고 리소스 프로비저닝 속도 및 데이터 동기화 효율을 개선한 엔지니어링 기록입니다.
* **[Cost & Policy](Cost-and-Policy):** Infracost 기반의 비용 예측과 Warm Standby 전략을 통한 90% 이상의 비용 절감 근거, 그리고 야간 중지 운영 정책을 다룹니다.

### 🔥 문제 해결 및 회고 (Retrospective)
* **[Troubleshooting](Troubleshooting):** Partial Failure 대응 설계, Terraform State Lock 충돌, Mac 환경 빌드 이슈 등 구축 과정에서 마주친 치명적인 에러들을 근본적으로 해결한 기록입니다.
* **[Meetings & Feedback](Meetings-and-Feedback):** 멘토링과 주간 회의를 통해 아키텍처를 고도화한 과정과 논의된 핵심 액션 아이템들을 정리합니다.
* **[Retrospective & Vision](Retrospective-and-Vision):** 멀티클라우드 자동화 플랫폼을 구축하며 얻은 엔지니어링적 통찰과, 향후 EKS/GKE 및 타 클라우드 확장을 향한 비전을 담고 있습니다.