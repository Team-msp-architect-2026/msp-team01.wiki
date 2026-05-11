# 🛠️ Tech Stack & Decisions (기술 스택 및 선정 배경)

본 프로젝트는 AI 기반의 인프라 자동화와 멀티클라우드 재해복구(DR)라는 복잡한 문제를 해결하기 위해, 각 기술의 **실무적 안정성**과 **확장성**을 최우선으로 고려하여 선정했습니다.

단순히 최신 기술을 나열하는 대신, 아키텍트 관점에서 직면했던 문제 상황과 대안 비교, 그리고 실제 Epic 구현 과정에서 결정된 사항들을 기록합니다.

---

## 🗂️ Tech Stack Overview

### 1. ⚛️ Frontend
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"> <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"> <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white"> <img src="https://img.shields.io/badge/shadcn/ui-000000?style=for-the-badge&logo=shadcnui&logoColor=white">

### 2. 🐍 Backend & AI
<img src="https://img.shields.io/badge/Python_3.11.9-3776AB?style=for-the-badge&logo=python&logoColor=white"> <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"> <img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=google&logoColor=white"> <img src="https://img.shields.io/badge/AWS_Bedrock-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white">

### 3. 🏗️ Infrastructure & IaC
<img src="https://img.shields.io/badge/Terraform_1.14.8-7B42BC?style=for-the-badge&logo=terraform&logoColor=white"> <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white"> <img src="https://img.shields.io/badge/GCP-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white"> <img src="https://img.shields.io/badge/ECS_Fargate-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white">

### 4. 💾 Database & Messaging
<img src="https://img.shields.io/badge/RDS_PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white"> <img src="https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white"> <img src="https://img.shields.io/badge/EventBridge-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white"> <img src="https://img.shields.io/badge/SQS-FF4F8B?style=for-the-badge&logo=amazonsqs&logoColor=white">

### 5. 🚀 CI/CD & Security
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"> <img src="https://img.shields.io/badge/tfsec-4A154B?style=for-the-badge&logo=security&logoColor=white"> <img src="https://img.shields.io/badge/Checkov-157EFB?style=for-the-badge&logo=bridgecrew&logoColor=white"> <img src="https://img.shields.io/badge/Infracost-7B42BC?style=for-the-badge&logo=terraform&logoColor=white">

---

## 1. 프론트엔드 (Frontend) - 담당: 김영찬, 김태승

### ⚛️ React + TypeScript + Tailwind CSS + shadcn/ui
* **🛑 직면한 문제:** 인프라 설정 위저드와 DR 대시보드 등 복잡한 상태 관리가 필요한 UI를 일관성 있게 구현하고, 개발 속도를 극대화해야 했습니다.
* **⚖️ 대안 비교:** * 스타일링: Vanilla CSS vs **Tailwind CSS(유틸리티 클래스 기반의 빠른 생산성)**
  * UI 컴포넌트: 직접 구현 vs **shadcn/ui(커스터마이징이 자유롭고 Radix UI 기반의 접근성 확보)**
* **🎯 의사결정:** 다크 테마(Dark Theme) 적용과 심플한 레이아웃 구성을 위해 `shadcn/ui`를 전면 채택하고, 타입 안정성을 위해 `TypeScript`를 결합했습니다.
* **💎 창출 가치:** **"복잡한 인프라 의존성 그래프와 실시간 로그 스트리밍을 사용자에게 직관적이고 깔끔한 다크모드 UI로 제공"**

---

## 2. 백엔드 및 AI (Backend & AI) - 담당: 김영찬, 김태승

### 🐍 Python + FastAPI
* **🛑 직면한 문제:** Terraform apply 로그를 실시간으로 스트리밍하기 위한 WebSocket 지원이 필수적이었으며, 비동기 처리가 많은 AI 호출 및 리소스 감지 파이프라인의 성능 최적화가 필요했습니다.
* **⚖️ 대안 비교:** Flask(동기 위주) vs **FastAPI(비동기 최적화, 자동 문서화, WebSocket 강력 지원)**
* **🎯 의사결정:** 고성능 비동기 처리를 위해 `FastAPI`를 채택하고, `boto3` 및 AI SDK와의 유연한 연동을 위해 `Python 3.11.9` 환경을 구축했습니다.
* **💎 창출 가치:** **"수십 분이 소요되는 인프라 배포 과정을 웹 브라우저에서 끊김 없이 실시간으로 모니터링할 수 있는 고성능 백엔드 구축"**

### 🧠 Gemini 2.5 Flash & AWS Bedrock (Claude Sonnet)
* **🛑 직면한 문제:** CraftOps의 빠른 코드 생성과 MirrorOps의 복잡한 멀티클라우드 리소스 매핑 보완이라는 서로 다른 목적에 최적화된 LLM이 필요했습니다.
* **⚖️ 대안 비교:** 단일 모델 사용 vs **하이브리드 전략(Gemini: 속도 및 분석 / Bedrock: 복잡한 변환 및 보안 정책)**
* **🎯 의사결정:** CraftOps의 Intent Analysis 및 HCL 생성에는 속도가 빠른 `gemini-2.5-flash`를 사용하고, SG→Firewall 변환처럼 신뢰도가 중요한 MirrorOps 매핑 보완에는 `AWS Bedrock(Claude Sonnet)`을 채택했습니다.
* **💎 창출 가치:** **"속도와 정확성이라는 두 마리 토끼를 잡아, AI 생성 코드의 실무적 신뢰도를 극대화"**

---

## 3. 데이터베이스 및 메시징 (Database & Messaging) - 담당: 공동

### 💾 RDS PostgreSQL & DynamoDB
* **🛑 직면한 문제:** 서비스의 메인 데이터(배포 이력, 리소스 인벤토리 등)를 위한 안정적인 RDBMS와 Terraform State의 동시성 제어를 위한 Lock 저장소가 각각 필요했습니다.
* **⚖️ 대안 비교:** * 메인 DB: MySQL(Phase 2 예정) vs **PostgreSQL(MVP 채택, JSON 데이터 처리 및 확장성 우수)**
  * Lock 관리: Redis vs **DynamoDB(AWS 관리형, 비용 효율성, Terraform 백엔드 표준)**
* **🎯 의사결정:** 서비스 데이터는 `RDS PostgreSQL`에 통합 관리하고, Terraform State Lock은 `DynamoDB`로 격리하여 운영 안정성을 확보했습니다.
* **💎 창출 가치:** **"동시 배포 시 발생할 수 있는 인프라 상태 충돌을 원천 차단하고, 모든 배포 이력을 안전하게 보존"**

### ⚡ EventBridge & SQS
* **🛑 직면한 문제:** CraftOps의 배포 완료 시점과 MirrorOps의 시작 시점을 사람의 개입 없이 연결해야 했으며, 짧은 간격의 리소스 변경 이벤트에 대한 디바운싱(Debouncing) 처리가 필요했습니다.
* **🎯 의사결정:** `EventBridge`로 `InfraDeploymentCompleted` 이벤트를 발행하고, `SQS`의 `VisibilityTimeout`을 활용해 5분 디바운싱을 적용하여 MirrorOps의 중복 실행을 방지했습니다.
* **💎 창출 가치:** **"인프라가 배포되자마자 재해복구 파이프라인이 유기적으로 시작되는 '뚝딱' 시나리오의 핵심 연결고리 완성"**

---

## 4. 인프라 및 보안 (Infrastructure & Security) - 담당: 공동

### 🏗️ Ephemeral ECS Task (Terraform Runner)
* **🛑 직면한 문제:** 백엔드 서버에서 직접 Terraform을 실행할 경우 환경 오염 및 리소스 부족 문제가 발생할 수 있었습니다.
* **⚖️ 대안 비교:** Lambda(시간 제한) vs CodeBuild(비용 및 유연성 부족) vs **Ephemeral ECS Task(완전 격리, 시간 무제한, Docker 기반 환경 통제)**
* **🎯 의사결정:** 배포 시에만 생성되어 실행되고 사라지는 일회용 ECS Task 방식을 채택했습니다.
* **💎 창출 가치:** **"서버와 실행 환경을 완벽히 분리하여 배포 안정성을 확보하고 불필요한 인프라 비용 절감"**

### 🔒 tfsec + checkov + Infracost
* **🛑 직면한 문제:** AI가 생성한 코드에 포함될 수 있는 보안 취약점과 예상치 못한 비용 발생을 사전에 차단해야 했습니다.
* **🎯 의사결정:** Validation Loop 단계에 `tfsec`, `checkov`(보안), `Infracost`(비용)를 통합하여 배포 전 사용자가 최종 검토할 수 있는 데이터로 제공했습니다.
* **💎 창출 가치:** **"AI를 활용하되, 보안과 비용은 엔지니어가 데이터에 근거해 통제하는 'Guided, Not Magic' 철학 구현"**

---

## 5. 추후 작성 및 개선 예정 (Planned for Phase 2)

초기 기술 참조 문서에는 정의되었으나, 현재 MVP 범위(Epic 1~7)에서는 다루지 않았거나 개선이 필요한 항목들입니다.

* **MySQL 지원:** 현재 RDS PostgreSQL 기반으로 구현되어 있으며, MySQL 지원은 추후 Phase 2에서 확장 예정입니다.
* **EKS/GKE 지원:** 현재 ECS Fargate와 Cloud Run 기반의 컨테이너 서비스에 집중하고 있으며, 쿠버네티스 관리형 서비스 확장은 추후 반영 예정입니다.
* **Cognito 이메일 인증 실검증:** 현재 회원가입 로직은 구현되었으나, 실제 이메일 인증 코드 수신 확인은 향후 Fargate 환경 도입 후 최종 검증할 예정입니다.
* **성능 모니터링 고도화:** Prometheus 및 Grafana 연동을 통한 인프라 메트릭 시각화 고도화는 향후 성능 개선 에픽에서 다룰 예정입니다.

---
### 🔗 바로가기
| [목록](Home) | [🎯 Project Story & Features (기획 의도 및 주요 서비스) ←](Project-Story-and-Features) | [🏛️ Architecture (아키텍처 설계) →](Architecture) |
| :--- | :--- | :--- |