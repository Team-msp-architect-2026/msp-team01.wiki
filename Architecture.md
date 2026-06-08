# 🏛️ Architecture (아키텍처 설계)

---

## 전체 시스템 흐름도

<img width="1081" height="1089" alt="제목 없는 다이어그램 drawio-2" src="https://github.com/user-attachments/assets/7c02049d-d5bd-416e-b319-50685c508cc9" />

---

## 플랫폼 인프라 구조

```
사용자 브라우저
    │
    ▼
CloudFront
    │
    ├── /  ──────────────────────────────► 프론트엔드 ALB (autoops-platform-fe-alb)
    │                                          │
    │                                          ▼
    │                                    ECS Fargate (autoops-cluster)
    │                                    Next.js 컨테이너 (:3000)
    │
    └── /api/*  ─────────────────────────► 백엔드 ALB (autoops-platform-alb)
                                                │
                                                ▼
                                          ECS Fargate (autoops-cluster)
                                          FastAPI 백엔드 컨테이너
                                                │
                                  ┌─────────────┼─────────────┐
                                  ▼             ▼             ▼
                              PostgreSQL    Gemini 2.5    Bedrock
                              (RDS)          Flash       Claude Sonnet
```

---

## CraftOps 배포 흐름

```
사용자 입력 (자연어)
    │
    ▼
Gemini 2.5 Flash — 의도 분석 + HCL 생성
    │
    ▼
tfsec + checkov 보안 스캔 / Infracost 비용 추정
    │
    ▼
HCL → S3 (autoops-terraform-state)
    │
    ▼
ECS Task (ephemeral) — terraform apply
    │
    ▼
EventBridge InfraDeploymentCompleted 이벤트 발행
    │
    └──► SQS (autoops-mirrorops-trigger) → MirrorOps 파이프라인 트리거
```

---

## MirrorOps DR 흐름

```
EventBridge InfraDeploymentCompleted
    │
    ▼
SQS (autoops-mirrorops-trigger, VisibilityTimeout=300s — 5분 디바운싱)
    │
    ▼
FastAPI MirrorOps Worker
    │
    ├── Phase 1 (동기)
    │       ├── Skopeo: ECR → GCP Artifact Registry (autoops-repo, us-west1)
    │       └── RDS 스냅샷 생성
    │
    └── Phase 2 (비동기 — RDS 스냅샷 완료 후)
            ├── 스냅샷 Export → S3 (autoops-dr-packages)
            ├── Bedrock Claude Sonnet: AWS→GCP 리소스 매핑 보완
            └── GCP Terraform 코드 생성 → DR Package 완성
```

---

## CoreOps 구조

```
[Drift 감지 파이프라인]

AWS Config (리소스 변경 감지)
    │
    ▼
EventBridge Rule (autoops-drift-detection)
    │
    ▼
SQS (autoops-drift-events, VisibilityTimeout=120s)
    │
    ▼
FastAPI Drift Worker (drift_worker.py)
    │
    ├── severity 분류 (CRITICAL / HIGH / MEDIUM / LOW)
    │       CRITICAL: AWS::IAM::*, AWS::SecurityGroup::*, AWS::EC2::NetworkAcl
    │       HIGH:     AWS::RDS::*, AWS::S3::*, AWS::KMS::*
    │       MEDIUM:   AWS::ECS::*, AWS::ElasticLoadBalancing::*
    │
    └── Slack 알림 발송 (Governance Hub 링크 포함)


[CloudWatch 모니터링]

프론트엔드 메트릭 요청 (?period=1h|6h|24h|7d)
    │
    ▼
FastAPI → CloudWatch get_metric_data API
    │       ├── 동일 계정: 직접 호출
    │       └── 타 계정: IAM AssumeRole → 임시 자격증명 발급
    │
    └── ECS / ALB / RDS 메트릭 → recharts 렌더링


[아키텍처 다이어그램 자동 생성]

배포/온보딩 완료 이벤트
    │
    ▼
Bedrock Claude Sonnet (generate_architecture_diagram)
    │
    ▼
Mermaid.js 코드 + 한국어 설명 반환
    │
    ▼
project_documents 테이블 저장 → ArchitectureDiagram.tsx 렌더링


[3-레이어 Audit Log]

Layer 1: 플랫폼 액션 (배포, 동기화 등 — 동기 기록)
Layer 2: AWS 외부 변경 (CloudTrail → EventBridge → SQS → Drift Worker 경유)
Layer 3: tfsec / checkov 검증 블록 이벤트
    │
    └── audit_logs 테이블 통합 저장
```

---

## EventBridge 이벤트 설계

| Rule 이름 | Source | Detail-Type | Target | 용도 |
| :--- | :--- | :--- | :--- | :--- |
| `autoops-mirrorops-deployment-trigger` | `autoops.craftops` | `InfraDeploymentCompleted` | SQS `autoops-mirrorops-trigger` | CraftOps 배포 완료 → MirrorOps 트리거 |
| `autoops-infra-change-trigger` | `aws.ec2` / `aws.rds` / `aws.ecs` / `aws.elasticloadbalancing` | AWS API Call via CloudTrail | SQS `autoops-mirrorops-trigger` | 수동 인프라 변경 감지 |
| `autoops-rds-snapshot-complete` | `aws.rds` | `RDS DB Snapshot Event` (creation) | SQS `autoops-mirrorops-trigger` | RDS 스냅샷 완료 감지 (Phase 2 트리거) |
| `autoops-drift-detection` | `aws.config` | `Config Rules Compliance Change` | SQS `autoops-drift-events` | Configuration Drift 감지 → CoreOps |

---

## CraftOps ↔ MirrorOps 연동 구조

| 항목 | 값 |
| :--- | :--- |
| 연동 방식 | AWS EventBridge |
| EventBridge source | `autoops.craftops` |
| 디바운싱 | SQS VisibilityTimeout 5분 (`autoops-mirrorops-trigger`) |
| 트리거 조건 | CraftOps terraform apply 완료 이벤트 |

---

## API 명세 요약

> 상세 스펙은 **Swagger UI** (`/docs`) 참조

**Base URL**: CloudFront 도메인

| 그룹 | Endpoint 패턴 | 주요 기능 |
| :--- | :--- | :--- |
| 인증 | `/api/auth/*` | 회원가입, 로그인, 토큰 갱신, 로그아웃 |
| 계정 | `/api/accounts/*` | AWS 계정 연동 / 해제 |
| 프로젝트 | `/api/projects/*` | 프로젝트 CRUD, GCP 연동 |
| CraftOps | `/api/craft/*` | 의도 분석, 검증, 배포, 배포 이력 |
| MirrorOps | `/api/mirror/{project_id}/*` | DR 동기화, 리소스 목록, 페일오버 실행/이력 |
| WebSocket | `/ws/events/{project_id}` | 배포·페일오버 실시간 로그 스트리밍 |
| CoreOps — Onboarding | `/api/projects/{account_id}/onboard` | 기존 인프라 스캔 시작 / 상태 조회 |
| CoreOps — Drift | `/api/projects/{project_id}/drift` | Drift 이벤트 목록, 승인/거부 |
| CoreOps — Audit | `/api/projects/{project_id}/audit-logs` | 감사 로그 조회 |
| CoreOps — Metrics | `/api/projects/{project_id}/metrics` | CloudWatch 메트릭 조회 |
| CoreOps — Diagram | `/api/projects/{project_id}/documents` | 아키텍처 다이어그램 조회/재생성 |

---

## DB 스키마 (ERD 개요)

> 상세 스키마는 ERD 문서 참조

**테이블 목록**

| 테이블 | 설명 |
| :--- | :--- |
| `users` | 플랫폼 사용자 (Cognito sub 연동) |
| `aws_accounts` | 연동된 AWS 계정 (Role ARN) |
| `projects` | CraftOps 프로젝트 (GCP 연동 정보 포함) |
| `deployments` | CraftOps 배포 이력 (pending / running / completed / failed) |
| `deployment_resources` | 배포로 생성된 AWS 리소스 목록 |
| `aws_resources` | 온보딩 스캔으로 감지된 AWS 리소스 |
| `gcp_mappings` | AWS → GCP 리소스 매핑 결과 |
| `sync_history` | MirrorOps 동기화 이력 |
| `dr_packages` | DR Package 메타데이터 |
| `failover_history` | 페일오버 실행 이력 |
| `onboarding_scans` | CoreOps 온보딩 스캔 이력 |
| `resource_baselines` | Drift 감지 기준선 (배포/온보딩 시점 스냅샷) |
| `drift_events` | Configuration Drift 이벤트 (severity / status) |
| `audit_logs` | 3-레이어 감사 로그 통합 저장 |
| `project_documents` | Bedrock 생성 아키텍처 다이어그램 (Mermaid 코드 + 설명) |

**주요 관계**

```
users ──< aws_accounts
users ──< projects ──< deployments ──< deployment_resources
projects ──< aws_resources ──< gcp_mappings
projects ──< sync_history
projects ──< dr_packages
projects ──< failover_history
projects ──< onboarding_scans
projects ──< resource_baselines ──< drift_events
projects ──< audit_logs
projects ──< project_documents
```

---

### 🔗 바로가기

| [목록](Home) | [🛠️ Tech Stack & Decisions (기술 스택 및 선정 배경) ←](Tech-Stack-and-Decisions) | [⚙️ CraftOps →](CraftOps) |
| :--- | :--- | :--- |
