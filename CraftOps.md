# ⚙️ CraftOps

> **담당**: 김영찬
>
> **철학**: "자연어로 설계하고, AI가 검증하며, 사람이 최종 결정한다" (Guided, Not Magic)

---

## 모듈 개요

자연어 프롬프트 하나로 AWS 3-Tier 인프라를 설계·배포하는 모듈이다. Gemini가 의도를 분석하고, DAG 엔진이 리소스 의존성을 강제하며, Validation Loop가 보안과 비용을 검증한 뒤, Ephemeral ECS Task에서 Terraform이 실행된다.

```
사용자 자연어 입력
    │
    ▼
① Intent Analysis — Gemini 2.5 Flash로 환경/리전/리소스 파라미터 추출
    │
    ▼
② Guided Configuration — DAG 엔진 기반 6단계 위저드 (선행 리소스 미완료 시 비활성화)
    │
    ▼
③ HCL 생성 — Gemini가 config_snapshot → Terraform HCL 자동 생성
    │
    ▼
④ Validation Loop — terraform validate → 보안 스캔 → 비용 예측 → terraform plan
    │
    ▼
⑤ Deploy — 사용자 최종 승인 → Ephemeral ECS Task에서 terraform apply 실행
```

---

## CraftOps 아키텍처 토폴로지

<img width="961" height="1049" alt="CraftOps" src="https://github.com/user-attachments/assets/3a00108f-c51b-40c0-89fb-db4a3b708e7e" />

---

## DAG 의존성 엔진

> 리소스 간 관계를 그래프 구조로 관리하여 선행 리소스 누락을 방지한다.
> VPC가 없으면 Subnet을 설정할 수 없고, Subnet이 없으면 ECS를 배치할 수 없다.
> 의존 리소스가 완료되지 않으면 다음 단계 설정이 비활성화된다.

### 의존성 트리

```
Region
└─ VPC
   ├─ Internet Gateway
   ├─ Subnet (Public × 2 / Private × 2)
   │  ├─ Route Table + Association
   │  ├─ NAT Gateway (Public 서브넷)
   │  ├─ ECS Service (Private 서브넷)
   │  └─ RDS Subnet Group (Private 서브넷)
   ├─ Security Group (ALB용 / App용 / DB용)
   │  ├─ ALB → Target Group → Listener
   │  ├─ ECS Service
   │  └─ RDS Instance
   └─ IAM Role + Policy
      └─ ECS Task Definition
```

### 동작 방식

DAGEngine은 세 가지 핵심 메서드로 동작한다.

| 메서드 | 역할 |
| :--- | :--- |
| `validate_step_prerequisites(step, completed_steps)` | 선행 단계 완료 여부 검증 — 미완료 시 400 반환 |
| `compute_context_aware_values(step, config)` | 환경에 따라 서브넷 CIDR·NAT GW 자동 결정 |
| `generate_naming_preview(project_prefix, env)` | 리소스 네이밍 미리보기 생성 |

**환경별 프리셋 자동 결정:**

| 환경 | Public 서브넷 | Private 서브넷 | NAT Gateway |
| :--- | :---: | :---: | :---: |
| `production` | 2개 (2 AZ) | 2개 (2 AZ) | O |
| `development` | 1개 | 1개 | X |

### 지원 리소스 (20개)

| # | 리소스 타입 | 네이밍 패턴 |
| :---: | :--- | :--- |
| 1 | VPC | `{prefix}-{env}-vpc` |
| 2 | Subnet (Private-A) | `{prefix}-{env}-subnet-private-a` |
| 3 | Subnet (Public-A) | `{prefix}-{env}-subnet-public-a` |
| 4 | Subnet (Private-C) | `{prefix}-{env}-subnet-private-c` |
| 5 | Subnet (Public-C) | `{prefix}-{env}-subnet-public-c` |
| 6 | Internet Gateway | `{prefix}-{env}-igw` |
| 7 | NAT Gateway | `{prefix}-{env}-nat` |
| 8 | Route Table (Public) | `{prefix}-{env}-rt-public` |
| 9 | Route Table (Private) | `{prefix}-{env}-rt-private` |
| 10 | Security Group (ALB) | `{prefix}-{env}-sg-alb` |
| 11 | Security Group (App) | `{prefix}-{env}-sg-app` |
| 12 | Security Group (DB) | `{prefix}-{env}-sg-db` |
| 13 | ALB | `{prefix}-{env}-alb` |
| 14 | Target Group | `{prefix}-{env}-tg` |
| 15 | IAM Role | `{prefix}-{env}-iam-role` |
| 16 | ECS Cluster | `{prefix}-{env}-ecs-cluster` |
| 17 | ECS Task Definition | `{prefix}-{env}-ecs-task-def` |
| 18 | ECS Service | `{prefix}-{env}-ecs-service` |
| 19 | RDS Subnet Group | `{prefix}-{env}-rds-subnet-group` |
| 20 | RDS Instance | `{prefix}-{env}-rds` |

---

## Validation Loop (4단계)

| 단계 | 도구 | 설명 |
| :---: | :--- | :--- |
| 1. Validate | `terraform validate` | HCL 문법 검사 — 실패 시 Gemini Self-Correction 최대 3회 |
| 2. 보안 스캔 | `tfsec` + `checkov` | CIS Benchmark 기반 취약점 탐지 — CRITICAL 발견 시 배포 차단 |
| 3. 비용 예측 | `Infracost` | 월 예상 비용 산출 — 사용자 검토 데이터로 제공 |
| 4. Plan | `terraform plan` | 실제 변경 사항 사전 확인 |

### Self-Correction Loop

```
terraform validate 실패
    │
    ▼
Gemini.correct_hcl(hcl, error_message)  ← 자동 수정 시도
    │
    ├── 성공 → 다음 단계 진행
    │
    └── 실패 → 재시도 (최대 3회)
              3회 모두 실패 시 → 사용자에게 오류 반환


tfsec / checkov CRITICAL 발견
    │
    ▼
Gemini.fix_critical_security_issues(hcl, issues)  ← 자동 수정 코드 생성
    │
    ├── 수정 성공 → 재스캔
    │
    └── 수정 실패 → 배포 차단 (사용자에게 CRITICAL 이슈 상세 반환)
```

---

## Terraform Runner (Ephemeral ECS Task)

### 실행 흐름

```
POST /api/craft/deploy  (validation_id 필수)
    │
    ▼
deployments.status: "created" → "deploying"
    │
    ▼
TerraformRunnerService.spawn_task()
    boto3 ECS RunTask
      TaskDefinition: autoops-terraform-runner
      환경변수: PROJECT_ID, DEPLOYMENT_ID, ROLE_ARN, REGION, ...
    │
    ▼
[Ephemeral ECS Task — autoops-terraform-runner]
  terraform init  (backend: S3 autoops-terraform-state)
  terraform apply (Lock: DynamoDB autoops-terraform-lock)
    │
    ├── 리소스 생성마다 CloudWatch 로그 기록
    │     /autoops/terraform-runner/{deployment_id}
    │     ↑ FastAPI WebSocket이 2초 간격 폴링 → 브라우저 실시간 스트리밍
    │
    └── 완료 시 EventBridge "InfraDeploymentCompleted" 발행
          → MirrorOps 파이프라인 자동 트리거
```

### State 관리

| 항목 | 값 |
| :--- | :--- |
| Backend | S3 (`autoops-terraform-state`) |
| Lock | DynamoDB (`autoops-terraform-lock`) |
| HCL 업로드 경로 | `s3://autoops-terraform-state/projects/{id}/source/main.tf` |

### Partial Failure 대응

> terraform apply 도중 일부 리소스 생성에 실패한 경우 3가지 선택지를 제공한다.

| 옵션 | 설명 |
| :--- | :--- |
| Resume | 현재 State 보존 후 재실행 |
| Fix & Retry | HCL 수정 후 재시도 |
| Full Destroy | `terraform destroy`로 전체 정리 |

---

## Gemini API 연동

> 모델: `gemini-2.5-flash` (고정값, 변경 불가)
> 역할: Intent Analysis / HCL 생성 / Self-Correction 3종을 단일 클라이언트에서 처리

| 메서드 | 역할 |
| :--- | :--- |
| `analyze_intent(prompt, project_context)` | 자연어 → 환경/리전/리소스/recommended_config JSON 추출 |
| `generate_hcl(config_snapshot)` | 6단계 설정 스냅샷 → 완전한 Terraform HCL 생성 |
| `correct_hcl(hcl, error_message)` | terraform validate 실패 시 HCL 자동 수정 (Self-Correction) |
| `fix_critical_security_issues(hcl, issues)` | tfsec/checkov CRITICAL 이슈 자동 수정 코드 생성 |

**`analyze_intent` 응답 구조:**
```json
{
  "environment": "production",
  "region": "us-west-2",
  "resources": ["vpc", "subnet", "security_group", "alb", "ecs_fargate", "rds"],
  "recommended_config": {
    "vpc": { "cidr": "10.0.0.0/16" },
    "ecs": { "vcpu": 1, "memory": 2048 },
    "rds": { "engine": "postgresql", "version": "15" }
  }
}
```

---

### 🔗 바로가기

| [목록](Home) | [🏛️ Architecture (아키텍처 설계) ←](Architecture) | [🪞 MirrorOps →](MirrorOps) |
| :--- | :--- | :--- |
