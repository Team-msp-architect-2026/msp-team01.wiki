# 📊 CoreOps

> **담당**: 공동 (김태승 · 김영찬)
>
> **철학**: "배포된 인프라를 지속적으로 감시하고, 변경 이력을 추적하며, 이상을 즉시 알린다"

---

## 모듈 개요

배포 완료 또는 온보딩 이후 인프라의 상태를 지속 감시하는 운영 거버넌스 코어 모듈이다. 4개 Phase로 구성되어 있으며, 기존 인프라 온보딩, Configuration Drift 감지, Audit Log 3-레이어 수집, CloudWatch 메트릭 모니터링, Bedrock 기반 아키텍처 다이어그램 자동 생성을 담당한다.

```
Phase 1 — 온보딩 + Drift 감지
    ├── 기존 AWS 인프라 스캔 → Baseline 등록
    └── AWS Config 변경 → EventBridge → SQS → Drift Worker → Slack 알림

Phase 2 — Audit Log
    ├── Layer 1: 플랫폼 행위 (배포·삭제·페일오버 등)
    ├── Layer 2: AWS 외부 변경 (CloudTrail → EventBridge → SQS → Worker)
    └── Layer 3: tfsec / checkov Validation 차단 이벤트

Phase 3 — 리소스 그룹 모니터링 + CloudWatch
    ├── VPC별 리소스 그룹 트리 + Drift 현황 배지
    └── CloudWatch get_metric_data → ECS / ALB / RDS 실시간 메트릭

Phase 4 — 아키텍처 다이어그램
    └── 배포/온보딩 완료 → Bedrock Claude Sonnet → Mermaid + 설명 저장
```

---

## CoreOps 아키텍처 토폴로지

<img width="881" height="1041" alt="CoreOps" src="https://github.com/user-attachments/assets/b3ba349a-9ad5-4561-b36d-d8786d509534" />

---

## Phase 1-1 | 기존 인프라 온보딩

> 기존 AWS 계정에 이미 구성된 인프라를 AutoOps 거버넌스 체계로 편입한다.
> detector.py의 `scan_all()`을 통해 계정 전체 리소스를 스캔하여 리전/VPC별로 그룹화한 뒤, 사용자 확정 시 Baseline으로 등록한다.

### 온보딩 흐름

```
POST /api/accounts/{id}/onboard
    │
    ▼
Project 생성 (source="onboarding") + OnboardingScan 생성 (status="scanning")
    │
    ▼
Background Task — detector.scan_all(role_arn, region)
    │   Cross-Account AssumeRole → AWS Config list_discovered_resources
    │   리전/VPC별 그룹화 (scan_result JSONB)
    │
    ▼
OnboardingScan.status = "pending_confirm"

    ↓ 사용자 확인

POST /api/accounts/{id}/onboard/confirm
    │
    ▼
scan_result 각 리소스 → resource_baselines 테이블 등록
OnboardingScan.status = "completed"
    │
    └── 다이어그램 자동 생성 트리거
```

### 스캔 대상 리소스 타입

| AWS Config 리소스 타입 | 설명 |
| :--- | :--- |
| `AWS::EC2::VPC` | VPC |
| `AWS::EC2::Subnet` | 서브넷 |
| `AWS::EC2::SecurityGroup` | 보안 그룹 |
| `AWS::ECS::Cluster` | ECS 클러스터 |
| `AWS::RDS::DBInstance` | RDS Instance |
| `AWS::ElasticLoadBalancingV2::LoadBalancer` | ALB |
| `AWS::EC2::NatGateway` | NAT 게이트웨이 |
| `AWS::IAM::Role` | IAM Role |
| `AWS::S3::Bucket` | S3 버킷 |
| `AWS::Logs::LogGroup` | CloudWatch Log Group |

### OnboardingScan 상태

| 상태 | 설명 |
| :--- | :--- |
| `scanning` | 스캔 진행 중 |
| `pending_confirm` | 스캔 완료 — 사용자 확정 대기 |
| `completed` | Baseline 등록 완료 |
| `failed` | 스캔 실패 |

---

## Phase 1-2 | Configuration Drift 감지

> AWS Config가 리소스 변경을 감지하면 EventBridge를 통해 SQS로 전달되고, Drift Worker가 Baseline과 비교하여 변경 사항을 심각도별로 분류한다.

### Drift 감지 파이프라인

```
AWS Config (리소스 변경 감지)
    │
    ▼
EventBridge Rule (autoops-drift-detection)
    source: aws.config
    detail-type: Config Configuration Item Change
    대상 리소스: SecurityGroup, VPC, Subnet, RDS::DBInstance,
               ECS::Cluster, IAM::Role, LoadBalancer, NatGateway
    │
    ▼
SQS (autoops-drift-events, VisibilityTimeout=120s)
    │
    ▼
FastAPI Drift Worker
    │
    ├── resource_baselines 테이블에서 해당 리소스 Baseline 조회
    ├── build_diff(baseline_config, current_config) — 변경 키 추출
    ├── classify_severity(resource_type, diff_detail) — 심각도 분류
    ├── drift_events 테이블 저장 (status="detected")
    ├── Slack 알림 발송 (user.slack_webhook_url)
    └── WebSocket "drift_detected" 이벤트 → 대시보드 실시간 갱신
```

### 심각도 분류 기준

| 심각도 | 리소스 타입 | 변경 키 |
| :---: | :--- | :--- |
| `CRITICAL` | `AWS::EC2::SecurityGroup` | `ipPermissions` |
| `CRITICAL` | `AWS::RDS::DBInstance` | `PubliclyAccessible` |
| `HIGH` | `AWS::IAM::Role` | `AssumeRolePolicyDocument`, `Policies` |
| `HIGH` | `AWS::RDS::DBInstance` | `StorageEncrypted` |
| `MEDIUM` | 모든 타입 | `instanceType`, `dbInstanceClass` |
| `LOW` | 그 외 | — |

### Drift 이벤트 상태

| 상태 | 설명 |
| :--- | :--- |
| `detected` | 감지됨 — 사용자 검토 대기 |
| `accepted` | 승인됨 (의도된 변경으로 인정) |
| `guided` | 거부됨 (롤백 가이드 필요) |

### Baseline 등록 시점

| 시점 | source 값 |
| :--- | :--- |
| CraftOps terraform apply 완료 후 | `craftops_deploy` |
| 온보딩 confirm 완료 후 | `onboarding` |

---

## Phase 2 | Audit Log (3-레이어)

> 플랫폼 행위, AWS 외부 변경, Validation 차단 이벤트를 단일 `audit_logs` 테이블에 통합 저장한다.

### 레이어 구조

| 레이어 | `layer` 값 | 기록 방식 | `actor` |
| :--- | :--- | :--- | :--- |
| 1. 플랫폼 행위 | `platform` | 동기 기록 (FastAPI API 내부) | user_id |
| 2. AWS 외부 변경 | `aws_change` | 비동기 (CloudTrail → EventBridge → SQS → Worker) | AWS IAM ARN |
| 3. Validation 차단 | `validation_block` | 동기 기록 (Validation Loop 내부) | `"system"` |

### 플랫폼 행위 (Layer 1) 기록 시점

| `action` 값 | 기록 위치 |
| :--- | :--- |
| `craftops_deploy` | CraftOps 배포 완료 콜백 |
| `craftops_destroy` | CraftOps destroy 완료 콜백 |
| `project_delete` | 프로젝트 DB 삭제 직전 |
| `failover_execute` | MirrorOps 페일오버 실행 완료 직전 |
| `drift_approve` | Drift 승인 API |
| `drift_reject` | Drift 거부 API |
| `onboarding_complete` | 온보딩 confirm 완료 시 |
| `validation_blocked_tfsec` | tfsec CRITICAL 차단 시 |
| `validation_blocked_checkov` | checkov CRITICAL 차단 시 |

---

## Phase 3 | CloudWatch 인프라 모니터링

> CloudWatch get_metric_data API를 직접 호출하는 방식으로 ECS / ALB / RDS 실시간 메트릭을 수집한다. Cross-Account 프로젝트는 IAM AssumeRole을 통해 임시 자격증명을 발급한 뒤 호출한다.

### 모니터링 흐름

```
GET /api/projects/{id}/metrics?period=1h|6h|24h|7d
    │
    ▼
aws_resources 테이블 → 리소스 식별자 조회
    (ECS Cluster / ECS Service / ALB ARN → dimension / RDS identifier)
    │
    ▼
AWSAccount.role_arn 조회
    ├── 동일 계정: AssumeRole 없이 직접 호출
    └── 타 계정: boto3 AssumeRole → 임시 자격증명 발급
    │
    ▼
CloudWatch get_metric_data (배치 호출)
    │
    └── 응답 → 타임스탬프·값 파싱 → JSON 반환
```

### 수집 메트릭

| 서비스 | 메트릭명 | Stat |
| :--- | :--- | :--- |
| ECS | `CPUUtilization` | Average |
| ECS | `MemoryUtilization` | Average |
| ALB | `RequestCount` | Sum |
| ALB | `TargetResponseTime` | Average |
| ALB | `HTTPCode_Target_5XX_Count` | Sum |
| RDS | `CPUUtilization` | Average |
| RDS | `DatabaseConnections` | Average |
| RDS | `FreeStorageSpace` | Average |

### 기간별 집계 설정

| `period` | 집계 단위 (`stat_period`) | 조회 범위 |
| :---: | :---: | :---: |
| `1h` | 60초 | 최근 1시간 |
| `6h` | 300초 | 최근 6시간 |
| `24h` | 900초 | 최근 24시간 |
| `7d` | 3600초 | 최근 7일 |

> **프론트엔드**: recharts 기반 `InfraMetrics.tsx` 컴포넌트로 ECS / ALB / RDS 차트 렌더링

---

## Phase 4 | 아키텍처 다이어그램 자동 생성

> 배포 완료 또는 온보딩 confirm 완료 이벤트 발생 시, Bedrock Claude Sonnet이 리소스 목록을 분석하여 Mermaid 다이어그램과 한국어 설명을 생성한다.

### 생성 흐름

```
배포 완료 (source="craftops_deploy")     온보딩 확정 (source="onboarding")
    │                                           │
    └────────────────────┬──────────────────────┘
                         ▼
              _generate_diagram_task(project_id, source)
                         │
                         ├── craftops_deploy → aws_resources 테이블 조회
                         └── onboarding → onboarding_scans.scan_result 조회
                         │
                         ▼
              BedrockMapper.generate_architecture_diagram(resources)
                   Bedrock Claude Sonnet 호출
                   - graph LR 스타일 Mermaid 다이어그램 (노드 최대 6개)
                   - Internet → ALB → ECS → RDS 핵심 흐름
                   - 한국어 설명 3~5줄
                         │
                         ▼
              project_documents 테이블 저장
              (mermaid_code, description, generated_at)
                         │
                         ▼
              ArchitectureDiagram.tsx — mermaid.js 렌더링
```

> 사용자가 `POST /api/projects/{id}/documents/regenerate` 호출 시 재생성 가능

---

## DB 스키마 (CoreOps 신규 테이블)

| 테이블 | 주요 컬럼 | 설명 |
| :--- | :--- | :--- |
| `onboarding_scans` | `status`, `scan_result` (JSONB), `total_resources` | 온보딩 스캔 이력 |
| `resource_baselines` | `source`, `resource_type`, `resource_id_aws`, `baseline_config` (JSON) | Drift 감지 기준선 |
| `drift_events` | `severity`, `status`, `diff_summary`, `diff_detail` (JSON) | 감지된 변경 이벤트 |
| `audit_logs` | `layer`, `action`, `actor`, `detail` (JSON) | 3-레이어 감사 로그 |
| `project_documents` | `source`, `mermaid_code`, `description` | 아키텍처 다이어그램 |

> `projects` 테이블에 `source` 컬럼 추가 (`"craftops_deploy"` | `"onboarding"`)

---

## CoreOps API 목록

| Method | Endpoint | 설명 |
| :--- | :--- | :--- |
| `POST` | `/api/accounts/{id}/onboard` | 온보딩 스캔 시작 |
| `GET` | `/api/accounts/{id}/onboard/status` | 스캔 상태 조회 |
| `POST` | `/api/accounts/{id}/onboard/confirm` | Baseline 등록 확정 |
| `GET` | `/api/projects/{id}/drift` | Drift 이벤트 목록 (severity/status 필터) |
| `POST` | `/api/drift/{drift_id}/approve` | Drift 승인 |
| `POST` | `/api/drift/{drift_id}/reject` | Drift 거부 |
| `GET` | `/api/projects/{id}/audit-logs` | 프로젝트 감사 로그 조회 |
| `GET` | `/api/audit-logs` | 전체 감사 로그 조회 |
| `GET` | `/api/projects/{id}/resources` | 리소스 그룹 + Drift 현황 |
| `GET` | `/api/accounts/{id}/resources` | 계정 전체 온보딩 리소스 |
| `GET` | `/api/projects/{id}/metrics` | CloudWatch 메트릭 조회 |
| `GET` | `/api/projects/{id}/documents` | 아키텍처 다이어그램 조회 |
| `POST` | `/api/projects/{id}/documents/regenerate` | 다이어그램 재생성 |
| `PATCH` | `/api/auth/me` | Slack Webhook URL 등록/변경 |

---

### 🔗 바로가기

| [목록](Home) | [🪞 MirrorOps ←](MirrorOps) | [🏗️ Infrastructure Setup →](Infrastructure-Setup) |
| :--- | :--- | :--- |
