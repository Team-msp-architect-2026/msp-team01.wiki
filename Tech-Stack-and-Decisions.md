# 기술 스택 및 선정 배경 (Tech Stack & Decisions)

본 문서는 단순한 기술 목록이 아닌, 아키텍트 관점에서 각 기술을 선택한 **이유**와 **트레이드오프**를 기록합니다.

---

## Tech Stack Overview

<div align="center">

**⚛️ Frontend**

<img src="https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=next.js&logoColor=white">
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white">
<img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white">
<img src="https://img.shields.io/badge/shadcn/ui-000000?style=for-the-badge&logo=shadcnui&logoColor=white">
<img src="https://img.shields.io/badge/Zustand-764ABC?style=for-the-badge&logo=react&logoColor=white">

<br>

**🐍 Backend & AI**

<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white">
<img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white">
<img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=google&logoColor=white">
<img src="https://img.shields.io/badge/AWS_Bedrock-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white">

<br>

**🏗️ Infrastructure & IaC**

<img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white">
<img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonaws&logoColor=white">
<img src="https://img.shields.io/badge/GCP-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white">
<img src="https://img.shields.io/badge/ECS_Fargate-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white">
<img src="https://img.shields.io/badge/CloudFront-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white">

<br>

**💾 Database & Messaging**

<img src="https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white">
<img src="https://img.shields.io/badge/Amazon_RDS-527FFF?style=for-the-badge&logo=amazonrds&logoColor=white">
<img src="https://img.shields.io/badge/DynamoDB-4053D6?style=for-the-badge&logo=amazondynamodb&logoColor=white">
<img src="https://img.shields.io/badge/Amazon_SQS-FF4F8B?style=for-the-badge&logo=amazonsqs&logoColor=white">

<br>

**🔐 Security & Auth**

<img src="https://img.shields.io/badge/Amazon_Cognito-DD344C?style=for-the-badge&logo=amazonaws&logoColor=white">
<img src="https://img.shields.io/badge/AWS_IAM-DD344C?style=for-the-badge&logo=amazonaws&logoColor=white">
<img src="https://img.shields.io/badge/Secrets_Manager-DD344C?style=for-the-badge&logo=amazonaws&logoColor=white">

<br>

**🛡️ IaC Validation**

<img src="https://img.shields.io/badge/tfsec-4A154B?style=for-the-badge&logo=security&logoColor=white">
<img src="https://img.shields.io/badge/Checkov-157EFB?style=for-the-badge&logo=bridgecrew&logoColor=white">
<img src="https://img.shields.io/badge/AWS_Config-FF4F8B?style=for-the-badge&logo=amazonaws&logoColor=white">

<br>

**📡 Monitoring & Events**

<img src="https://img.shields.io/badge/Amazon_EventBridge-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white">
<img src="https://img.shields.io/badge/CloudWatch-FF4F8B?style=for-the-badge&logo=amazonaws&logoColor=white">

<br>

**🚀 CI/CD & DevOps**

<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white">
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">

</div>

---

## 1. Frontend

### Next.js + TypeScript + Tailwind CSS + shadcn/ui + Zustand

> 인프라 설정 위저드, DR 대시보드, 실시간 로그 스트리밍 등 복잡한 상태 관리가 필요한 UI를 일관성 있게 구현해야 했습니다. 초기에는 S3 Static Export 방식으로 접근했으나 dynamic route와 `'use client'` 조합에서 빌드 오류가 발생하여 배포 방식 전환이 불가피했습니다.

**대안 비교**

| 항목 | 대안 | 채택 이유 |
| :--- | :--- | :--- |
| 프레임워크 | React (CRA) | **Next.js** — SSR/SSG 유연성, standalone 빌드 지원 |
| 스타일링 | Vanilla CSS, Emotion | **Tailwind CSS** — 유틸리티 클래스 기반, 빠른 생산성 |
| UI 컴포넌트 | 직접 구현, MUI | **shadcn/ui** — Radix UI 기반 접근성, 자유로운 커스터마이징 |
| 상태 관리 | Redux, Recoil | **Zustand** — 보일러플레이트 최소화, 가벼운 번들 크기 |
| 배포 방식 | S3 Static Export | **ECS Fargate (standalone)** — dynamic route 문제 해소 |

**의사결정**

`Next.js` + `TypeScript` 조합으로 타입 안정성을 확보하고, 다크 테마와 심플한 레이아웃 구성을 위해 `shadcn/ui`를 전면 채택했습니다. 배포는 ECS Fargate standalone 모드로 실행하며 CloudFront를 통해 서빙합니다.

> **핵심 가치** — 복잡한 인프라 의존성 그래프와 실시간 로그 스트리밍을 직관적이고 깔끔한 다크모드 UI로 제공합니다.

---

## 2. Backend & AI

### Python + FastAPI

> Terraform apply 로그를 실시간으로 스트리밍하기 위한 WebSocket 지원이 필수적이었으며, AI 호출과 리소스 감지 파이프라인에서 비동기 처리 성능 최적화가 필요했습니다.

**대안 비교**

| 항목 | 대안 | 채택 이유 |
| :--- | :--- | :--- |
| 웹 프레임워크 | Flask (동기 위주) | **FastAPI** — 비동기 최적화, WebSocket 강력 지원, 자동 API 문서화 |

**의사결정**

`FastAPI` + `Python 3.11.9` 환경을 구축했습니다. `boto3` 및 AI SDK와의 유연한 연동, 비동기 WebSocket 스트리밍, OpenAPI 자동 문서화가 주요 선택 근거입니다.

> **핵심 가치** — 수십 분이 소요되는 인프라 배포 과정을 웹 브라우저에서 끊김 없이 실시간으로 모니터링할 수 있는 고성능 백엔드를 구축했습니다.

---

### Gemini 2.5 Flash & AWS Bedrock (Claude Sonnet)

> CraftOps의 빠른 HCL 코드 생성, MirrorOps의 복잡한 멀티클라우드 리소스 매핑 보완, CoreOps의 아키텍처 다이어그램 자동 생성이라는 서로 다른 목적에 최적화된 LLM이 필요했습니다.

**대안 비교**

| 항목 | 대안 | 채택 이유 |
| :--- | :--- | :--- |
| AI 전략 | 단일 모델 사용 | **하이브리드 전략** — Gemini: 속도, Bedrock: 신뢰도가 중요한 변환 |

**의사결정**

모듈별로 LLM을 분리했습니다.

| 모듈 | 역할 | 모델 |
| :--- | :--- | :--- |
| CraftOps | Intent Analysis 및 HCL 생성 | `gemini-2.5-flash` |
| MirrorOps | SG→Firewall 등 신뢰도 중요 매핑 보완 | `AWS Bedrock (Claude Sonnet)` |
| CoreOps | 아키텍처 다이어그램 자동 생성 (`generate_architecture_diagram`) | `AWS Bedrock (Claude Sonnet)` |

> **핵심 가치** — 속도와 정확성을 모듈별로 최적화하여 AI 생성 코드의 실무적 신뢰도를 극대화했습니다.

---

## 3. Infrastructure & IaC

### Terraform 1.14.8 + Ephemeral ECS Task

> 백엔드 서버에서 직접 Terraform을 실행할 경우 환경 오염 및 리소스 부족 문제가 발생할 수 있었습니다. 팀원 간 동일한 Terraform 버전을 보장하는 환경 표준화도 필요했습니다.

**대안 비교**

| 항목 | 대안 | 채택 이유 |
| :--- | :--- | :--- |
| 실행 환경 | Lambda (시간 제한), CodeBuild (비용·유연성 부족) | **Ephemeral ECS Task** — 완전 격리, 시간 무제한, Docker 기반 환경 통제 |
| 버전 관리 | 수동 설치 | **tfenv + `.terraform-version`** — 1.14.8 고정, 팀 전체 동일 버전 보장 |

**의사결정**

배포 시에만 생성되어 실행되고 사라지는 일회용 ECS Task 방식을 채택하고, `.terraform-version` 파일로 버전을 1.14.8로 고정했습니다.

> **핵심 가치** — 서버와 실행 환경을 완벽히 분리하여 배포 안정성을 확보하고, 실행 중에만 비용이 발생하는 구조로 불필요한 인프라 비용을 절감했습니다.

---

## 4. Database & Messaging

### RDS PostgreSQL & DynamoDB

> 서비스의 메인 데이터(배포 이력, 리소스 인벤토리 등)를 위한 안정적인 RDBMS와 Terraform State의 동시성 제어를 위한 Lock 저장소가 각각 필요했습니다.

**대안 비교**

| 항목 | 대안 | 채택 이유 |
| :--- | :--- | :--- |
| 메인 DB | MySQL | **PostgreSQL** — JSON 데이터 처리 및 확장성 우수 |
| Lock 관리 | Redis | **DynamoDB** — AWS 관리형, Terraform 백엔드 표준, 비용 효율적 |

**의사결정**

서비스 데이터는 `RDS PostgreSQL`에 통합 관리하고, Terraform State Lock은 `DynamoDB`로 격리하여 운영 안정성을 확보했습니다.

> **핵심 가치** — 동시 배포 시 발생할 수 있는 인프라 상태 충돌을 원천 차단하고 모든 배포 이력을 안전하게 보존합니다.

---

### EventBridge & SQS

> CraftOps 배포 완료 시점과 MirrorOps 시작 시점을 사람의 개입 없이 연결해야 했으며, 짧은 간격의 리소스 변경 이벤트에 대한 디바운싱(Debouncing) 처리가 필요했습니다.

**대안 비교**

| 항목 | 대안 | 채택 이유 |
| :--- | :--- | :--- |
| 이벤트 라우팅 | API 직접 호출 (강결합) | **EventBridge** — 느슨한 결합, 필터링 규칙 분리 |
| 디바운싱 | 별도 스케줄러 구현 | **SQS VisibilityTimeout** — 5분 설정으로 중복 실행 방지 |

**의사결정**

`EventBridge`로 `InfraDeploymentCompleted` 이벤트를 발행하고, `SQS`의 `VisibilityTimeout`을 활용해 5분 디바운싱을 적용하여 MirrorOps의 중복 실행을 방지했습니다.

> **핵심 가치** — 인프라가 배포되자마자 재해복구 파이프라인이 자동으로 시작되는 핵심 연결고리를 완성했습니다.

---

## 5. Security & Auth

### Amazon Cognito + AWS IAM + Secrets Manager

> 사용자 인증/인가 체계를 직접 구현하면 보안 취약점이 발생하기 쉽고, 멀티 계정 환경에서 크로스 어카운트 접근 권한 관리가 복잡해집니다. API 키, DB 비밀번호 등 민감한 정보를 안전하게 관리할 저장소도 필요했습니다.

**대안 비교**

| 항목 | 대안 | 채택 이유 |
| :--- | :--- | :--- |
| 인증 | 자체 JWT 구현 | **Amazon Cognito** — 관리형, MFA 지원, 보안 책임 분리 |
| 크로스 어카운트 접근 | 장기 IAM 키 | **IAM AssumeRole** — 임시 자격증명, 최소 권한 원칙 |
| 시크릿 관리 | 환경변수 직접 주입 | **Secrets Manager** — 자동 로테이션, 감사 추적 |

**의사결정**

인증은 `Cognito`에 위임하고, 크로스 어카운트 AWS 작업은 `IAM AssumeRole`로 임시 자격증명을 발급받아 처리합니다. 모든 민감 정보는 `Secrets Manager`에 저장하고 ECS Task 실행 시 주입합니다.

> **핵심 가치** — 인증·인가·시크릿 관리를 AWS 관리형 서비스로 위임하여 보안 책임 범위를 줄이고, 자격증명 노출 위험을 원천 차단했습니다.

---

## 6. IaC Validation

### tfsec + Checkov

> AI가 생성한 Terraform 코드에 포함될 수 있는 보안 취약점을 사전에 차단해야 했습니다.

**대안 비교**

| 항목 | 대안 | 채택 이유 |
| :--- | :--- | :--- |
| 보안 스캔 | 수동 코드 리뷰 | **tfsec + Checkov** — Validation Loop 자동 통합, 규칙 기반 정적 분석 |

**의사결정**

Validation Loop 단계에 `tfsec`(Terraform 특화)와 `checkov`(멀티 프레임워크)를 함께 통합하여 중복 검증 체계를 구성하고, 결과를 사용자에게 배포 전 검토 데이터로 제공했습니다.

> **핵심 가치** — AI를 활용하되, 보안은 엔지니어가 데이터에 근거해 통제하는 'Guided, Not Magic' 철학을 구현했습니다.

---

## 7. Monitoring & Events

### AWS Config + EventBridge + CloudWatch

> 배포 이후 인프라를 콘솔에서 직접 수정(Configuration Drift)하면 의도치 않은 보안 취약점이나 장애로 이어질 수 있습니다. 멀티 계정 환경의 메트릭을 별도 모니터링 솔루션 없이 통합 조회하는 방법도 필요했습니다.

**대안 비교**

| 항목 | 대안 | 채택 이유 |
| :--- | :--- | :--- |
| Drift 감지 | 주기적 수동 감사 | **AWS Config** — 리소스 변경 시 실시간 이벤트 발행 |
| 메트릭 조회 | Prometheus + Grafana (별도 인프라 필요) | **CloudWatch `get_metric_data` API** — 추가 비용 없이 직접 조회 |
| 크로스 어카운트 메트릭 | 별도 에이전트 배포 | **IAM AssumeRole** — 동일 계정 스킵, 타 계정만 임시 자격증명 발급 |

**의사결정**

`AWS Config → EventBridge(autoops-drift-detection) → SQS(autoops-drift-events) → FastAPI Drift Worker` 파이프라인으로 Drift를 실시간 감지하여 Slack 알림을 발송합니다.
메트릭은 `CloudWatch get_metric_data` API를 직접 호출하고 recharts로 프론트엔드에 렌더링합니다.

> **핵심 가치** — 추가 모니터링 인프라 비용 없이 Drift 감지와 멀티 계정 메트릭 통합 대시보드를 구현하여 운영 거버넌스 체계를 완성했습니다.

---

---

## 8. CI/CD & DevOps

### GitHub Actions

> 코드 변경 시 자동으로 품질을 검증하는 CI 파이프라인이 필요했습니다. 별도 CI 서버(Jenkins 등)를 운영하면 인프라 관리 부담이 추가되고, 팀 레포지토리와의 통합에도 마찰이 발생합니다.

**대안 비교**

| 항목 | 대안 | 채택 이유 |
| :--- | :--- | :--- |
| CI 파이프라인 | Jenkins, CircleCI | **GitHub Actions** — 별도 서버 불필요, 레포지토리와 네이티브 통합, YAML 기반 선언적 구성 |

**의사결정**

`backend-ci.yml`과 `frontend-ci.yml` 두 워크플로우를 분리하여 관리합니다. 백엔드는 Python 3.11.9 환경에서 postgres 서비스 컨테이너를 띄운 뒤 Import 유효성 검증을 수행하고, 프론트엔드는 Node.js 20.11.0 환경에서 TypeScript 타입 체크와 빌드를 실행합니다. 두 워크플로우 모두 `develop`, `main` 브랜치 push/PR 시 해당 경로(`backend/**`, `frontend/**`) 변경이 있을 때만 트리거됩니다.

> **핵심 가치** — CI 인프라 운영 비용 없이 코드 품질 게이트를 자동화하고, 레포지토리 단일 소스에서 파이프라인을 관리합니다.

---

### Docker

> 로컬 개발 환경을 팀원 간 동일하게 유지하고, ECR에 배포하는 컨테이너 이미지를 일관된 방식으로 빌드해야 했습니다.

**대안 비교**

| 항목 | 대안 | 채택 이유 |
| :--- | :--- | :--- |
| 로컬 환경 통일 | 가상환경(venv) + 수동 설치 | **Docker Compose** — 백엔드·프론트엔드·DB를 단일 명령으로 구동 |
| 이미지 빌드 | 호스트 직접 빌드 | **Docker** — 플랫폼 독립적 이미지 생성, ECR 푸시 표준화 |

**의사결정**

`docker-compose.yml`로 백엔드(FastAPI), 프론트엔드(Next.js), PostgreSQL을 로컬에서 함께 구동합니다. 프로덕션 이미지는 각 서비스의 `Dockerfile`로 빌드하여 ECR(`autoops-backend`, `autoops-frontend` 등)에 푸시합니다.

> **핵심 가치** — "내 로컬에서는 됐는데" 문제를 제거하고, 로컬 실행 환경과 ECS 프로덕션 환경의 이미지를 동일하게 유지합니다.

---

### 🔗 바로가기

| [목록](Home) | [🎯 Project Story & Features (기획 의도 및 주요 서비스) ←](Project-Story-and-Features) | [🏛️ Architecture (아키텍처 설계) →](Architecture) |
| :--- | :--- | :--- |
