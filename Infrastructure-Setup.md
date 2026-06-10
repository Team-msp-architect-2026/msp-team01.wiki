# 🏗️ Infrastructure Setup

> **담당**: 공동 (김태승 · 김영찬)
>
> **철학**: "플랫폼 인프라는 코드 없이 수동으로 한 번만 생성한다. 이후 모든 고객 인프라는 Terraform으로 관리된다"

---

## 리전 정책

| 구분 | 리전 | 이유 |
| :--- | :--- | :--- |
| AutoOps 플랫폼 (AWS) | `us-west-2` (오레곤) | 서울 리전은 팀 내 타 프로젝트가 사용 중 — 충돌 방지 |
| GCP DR | `us-west1` (오레곤) | AWS us-west-2와 지리적으로 동일 권역 |

> **핵심 가치**: 리전은 고정값이다. 코드 어디에도 하드코딩 없이 환경변수(`AWS_DEFAULT_REGION=us-west-2`, `GCP_REGION=us-west1`)로 관리한다.

---

## AWS 리소스 구성

### 공용 Shared 인프라 (Epic01)

> AutoOps 플랫폼 전체가 공통으로 사용하는 리소스. Terraform State가 없는 시점에 수동(AWS CLI)으로 최초 1회 생성한다.

| 리소스 | 이름 | 주요 설정 |
| :--- | :--- | :--- |
| S3 (Terraform State) | `autoops-terraform-state` | Versioning ON, AES256, Public Access Block |
| S3 (DR Package) | `autoops-dr-packages` | Cross-Account 버킷 정책 (AutoOpsRDSExportRole 전용) |
| DynamoDB (Terraform Lock) | `autoops-terraform-lock` | PAY_PER_REQUEST, TTL 활성화 |
| ECR (백엔드 이미지) | `autoops-backend` | scanOnPush=true — Epic01 생성 |
| ECR (Terraform Runner 이미지) | `autoops-terraform-runner` | scanOnPush=true — Epic01 생성 |
| ECR (프론트엔드 이미지) | `autoops-frontend` | scanOnPush=true — Epic08 생성 |
| ECR (Failover Runner 이미지) | `autoops-failover-runner` | scanOnPush=true — Epic09-2 생성 |
| ECR (샘플 앱 이미지) | `autoops-sample-app` | scanOnPush=true — Epic09-1 생성, 포트 8080 필수 |

**Cognito User Pool:**

| 항목 | 값 |
| :--- | :--- |
| 이름 | `autoops-user-pool` |
| 비밀번호 정책 | 최소 8자, 대소문자 + 숫자 포함, 특수문자 불필요 |
| 인증 방식 | 이메일 기반 로그인 |
| Access Token 유효기간 | 1시간 |
| Refresh Token 유효기간 | 30일 |

---

### 플랫폼 VPC (Epic08)

> AutoOps 서비스 자체가 실행되는 VPC. ECS(백엔드/프론트엔드/Runner), ALB, RDS가 이 VPC 위에서 동작한다.

| 항목 | 값 |
| :--- | :--- |
| VPC 이름 | `autoops-platform-vpc` |
| CIDR | `10.10.0.0/16` |
| 리전 | `us-west-2` |

**서브넷:**

| 이름 | 타입 | CIDR | AZ |
| :--- | :---: | :--- | :--- |
| `autoops-platform-public-a` | Public | `10.10.1.0/24` | us-west-2a |
| `autoops-platform-public-c` | Public | `10.10.2.0/24` | us-west-2c |
| `autoops-platform-private-a` | Private | `10.10.10.0/24` | us-west-2a |
| `autoops-platform-private-c` | Private | `10.10.20.0/24` | us-west-2c |

**보안 그룹:**

| 보안 그룹 | 인바운드 | 용도 |
| :--- | :--- | :--- |
| `autoops-platform-sg-alb` | TCP 80, 443 from `0.0.0.0/0` | 백엔드 ALB |
| `autoops-platform-sg-app` | TCP 8000 from ALB SG only | 백엔드 ECS Task |
| `autoops-platform-sg-db` | TCP 5432 from App SG only | RDS |
| `autoops-platform-sg-runner` | 인바운드 없음 (아웃바운드 전체 허용) | Terraform Runner ECS Task |

**주요 리소스:**

| 리소스 | 이름 / 설정 |
| :--- | :--- |
| RDS | `autoops-platform-rds` — db.t3.micro, PostgreSQL 15, 비공개 접근, 암호화, 백업 7일 |
| ECS Cluster | `autoops-cluster` (Fargate, linux/amd64) |
| ALB | `autoops-platform-alb` — internet-facing, Public Subnet A+C, HTTP 80, TG port 8000, /health |
| S3 (CF 템플릿) | `autoops-cf-templates` — 퍼블릭 읽기 허용 (CloudFormation 템플릿 배포용) |

---

## GCP DR 환경

> MirrorOps의 DR 패키지 저장소. GCP에 상시 리소스를 운영하지 않는 Warm Standby 전략으로 비용을 절감한다.

| 항목 | 값 |
| :--- | :--- |
| GCP 프로젝트 | `autoops-dr-team01` |
| Artifact Registry 이름 | `autoops-repo` |
| 리전 | `us-west1` |
| URI | `us-west1-docker.pkg.dev` |
| 생성 방법 | 수동 생성 (gcloud CLI, Epic09-2에서 확정) |
| 서비스 계정 | `autoops-mirrorops@autoops-dr-team01.iam.gserviceaccount.com` |
| 서비스 계정 역할 | `roles/artifactregistry.writer` |

**GCP SA Key 저장 방식:**

```
gcloud iam service-accounts keys create → SA JSON 키 발급
    │
    ▼
AWS Secrets Manager — "autoops/gcp-sa-key" (공유)
                     "autoops/gcp/{project_id}/service-account" (사용자별)
    │
    ▼
ECS Task 컨테이너 런타임에 GetSecretValue로 주입
```

---

## IAM / 보안 설계

### Cross-Account IAM Role

> 고객 AWS 계정에 배포되는 IAM Role. CloudFormation 템플릿(`autoops-cf-templates/autoops-role.yaml`)으로 자동 생성한다.

**AutoOpsRole** — 고객 계정에서 AutoOps 플랫폼이 AssumeRole하는 역할

| 항목 | 값 |
| :--- | :--- |
| 신뢰 대상 (Principal) | `arn:aws:iam::611058323802:role/AutoOpsTaskRole` (AutoOps 플랫폼 계정) |
| ExternalId 조건 | `user.id` (AutoOps 사용자 UUID) — Confused Deputy 방지 |
| 관리형 정책 | `PowerUserAccess` |

**AutoOpsRole 인라인 정책 — AutoOpsIAMPolicy:**

| Action | Resource |
| :--- | :--- |
| `iam:CreateRole`, `iam:DeleteRole` | `*` |
| `iam:AttachRolePolicy`, `iam:DetachRolePolicy` | `*` |
| `iam:PutRolePolicy`, `iam:DeleteRolePolicy` | `*` |
| `iam:PassRole`, `iam:GetRole`, `iam:ListRoles` | `*` |

**AutoOpsRDSExportRole** — RDS 스냅샷 S3 Export 전용 역할

| 항목 | 값 |
| :--- | :--- |
| 신뢰 대상 (Principal) | `export.rds.amazonaws.com` |
| 정책 Action | `s3:PutObject`, `s3:GetObject`, `s3:ListBucket` |
| 정책 Resource | `arn:aws:s3:::autoops-dr-packages`, `arn:aws:s3:::autoops-dr-packages/*` |

---

### ECS Task IAM 체계

> AutoOps 플랫폼의 모든 ECS Task(백엔드 서비스, Terraform Runner, Failover Runner)가 공통으로 사용하는 두 개의 IAM Role.

| Role | 사용 시점 | 주요 권한 |
| :--- | :--- | :--- |
| `AutoOpsExecutionRole` | 컨테이너 **시작 전** (ECS 에이전트) | ECR pull, CloudWatch 로그 스트림 생성, Secrets Manager 읽기 |
| `AutoOpsTaskRole` | 컨테이너 **실행 중** (애플리케이션 코드) | S3, STS, ECS, DynamoDB, Bedrock, Secrets Manager, CloudWatch |

**AutoOpsExecutionRole 상세 정책:**

| 정책 | 내용 |
| :--- | :--- |
| `AmazonECSTaskExecutionRolePolicy` (AWS 관리형) | ECR GetAuthorizationToken, ECR pull, CloudWatch 로그 스트림 생성 |
| `AutoOpsExecutionExtraPolicy` (인라인) | `secretsmanager:GetSecretValue` — `autoops/gcp-sa-key*` |

**AutoOpsTaskRole 상세 정책:**

| 정책명 | Sid | Action | Resource |
| :--- | :--- | :--- | :--- |
| `AutoOpsTaskPolicy` | `AssumeUserRole` | `sts:AssumeRole` | `arn:aws:iam::*:role/AutoOpsRole` |
| | `TerraformState` | `s3:GetObject/PutObject/DeleteObject/ListBucket` | `autoops-terraform-state` |
| | `TerraformLock` | `dynamodb:GetItem/PutItem/DeleteItem/DescribeTable` | `autoops-terraform-lock` |
| | `DRPackageStorage` | `s3:GetObject/PutObject/ListBucket` | `autoops-dr-packages` |
| | `CloudWatchLogsRead` | `logs:GetLogEvents/FilterLogEvents/DescribeLogStreams/CreateLogGroup/CreateLogStream/PutLogEvents` | `/autoops/*` |
| | `ECSRunTask` | `ecs:RunTask/DescribeTasks/StopTask` | `autoops-cluster` |
| | `GCPSecretRead` | `secretsmanager:GetSecretValue` | `autoops/gcp-sa-key*` |
| `SpawnTerraformRunnerPolicy` | `SpawnTerraformRunner` | `ecs:RunTask`, `iam:PassRole` | autoops-terraform-runner task def + AutoOpsExecutionRole/AutoOpsTaskRole |
| `AutoOpsCognitoPolicy` (Epic08 추가) | — | `cognito-idp:AdminConfirmSignUp` | `autoops-user-pool` |
| `AutoOpsBedrockPolicy` (Epic08 추가) | — | `bedrock:InvokeModel` | `arn:aws:bedrock:us-west-2::foundation-model/*` |
| `AutoOpsSecretsPolicy` (Epic08 추가) | — | `secretsmanager:GetSecretValue` | `autoops/gcp-sa-key*` |
| `AutoOpsMonitoringPolicy` (Epic09-1 추가) | `CloudWatchMetrics` | `cloudwatch:GetMetricData/GetMetricStatistics/ListMetrics`, `tag:GetResources` | `*` |

> **Confused Deputy 방지**: 고객 AWS 계정에 대한 STS AssumeRole 시 `ExternalId`를 `user.id`(AutoOps 사용자 UUID)로 고정한다.

---

### 🔗 바로가기

| [목록](Home) | [📊 CoreOps ←](CoreOps) | [🚀 CI/CD Pipeline →](CI-CD-Pipeline) |
| :--- | :--- | :--- |
