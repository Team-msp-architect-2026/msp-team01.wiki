# 🔥 Troubleshooting (문제 해결 및 회고)

AutoOps 프로젝트 구축 과정에서 발생한 주요 기술 이슈와 해결 과정을 기록한 문서입니다.

---

## 📋 이슈 목록
| # | 제목 | 심각도 | 발생일 |
|---|------|:------:|--------|
| [Issue 1](#issue-1-로컬-환경-cross-account-iam-assumerole-실패) | 로컬 환경 Cross-Account IAM AssumeRole 실패 | 🟡 S3 | 2026-04-27 |
| [Issue 2](#issue-2-checkov-실행-불가--fastapi-서버-기동-실패) | checkov 실행 불가 + FastAPI 서버 기동 실패 | 🟡 S3 | 2026-04-29 |
| [Issue 3](#issue-3-프론트엔드-배포-방식-전환-s3--ecs-fargate) | 프론트엔드 배포 방식 전환 (S3 → ECS Fargate) | 🔴 S2 | 2026-05-08 |
| [Issue 4](#issue-4-회원가입-성공-후-로그인-불가) | 회원가입 성공 후 로그인 불가 | 🔴 S2 | 2026-05-07 |
| [Issue 5](#issue-5-cloudfront-배포-후-전체-api-cors-차단) | CloudFront 배포 후 전체 API CORS 차단 | 🚨 S1 | 2026-05-07 |
| [Issue 6](https://github.com/Team-msp-architect-2026/msp-team01/wiki/Troubleshooting#issue-6-gcp-컬럼-추가-후-rds-미반영으로-운영-500-에러) | GCP 컬럼 추가 후 RDS 미반영으로 운영 500 에러 | 🚨 S1 | 2026-05-28 |
| [Issue 7](#issue-7-크로스-계정-전환-시-파이프라인-전-구간-연쇄-장애) | 크로스 계정 전환 시 파이프라인 전 구간 연쇄 장애 | 🚨 S1 | 2026-06-16 |
| [Issue 8](#issue-8-cloudformation-config-순환-의존성--boto3-순차-생성으로-전환) | CloudFormation Config 순환 의존성 — boto3 순차 생성으로 전환 | 🔴 S2 | 2026-06-16 |

> **심각도 기준** 🚨 S1 전체 서비스 차단 · 🔴 S2 주요 기능 차단 · 🟡 S3 경미/우회 가능

---

## Issue 1. 로컬 환경 Cross-Account IAM AssumeRole 실패

### 🛑 증상

`POST /api/accounts/connect` 호출 시 `400 AWS_ROLE_ERROR` 반환. ExternalId 일치 확인 및 인라인 정책 추가 이후에도 동일 오류 지속.

```
botocore.exceptions.ClientError: AccessDenied
User: arn:aws:iam::611058323802:user/student04
is not authorized to perform: sts:AssumeRole
```

### 🕵️ 원인

실제 서비스와 로컬 환경의 **계정 구조 차이**가 원인입니다.

| 환경 | AssumeRole 구조 | MFA 정책 적용 |
|------|-----------------|:-------------:|
| 실제 서비스 | 서버 계정(A) → 고객 계정(B) · Cross-Account | ❌ |
| 로컬 테스트 | 서버 계정 = 고객 계정 = `611058323802` · Same-Account | ✅ 차단 |

로컬에서는 같은 계정 내 AssumeRole이 발생하여 `Admin-MFA-Enforce` 정책에 걸립니다.
Docker 컨테이너는 MFA 세션을 발급할 수 없는 Access Key 방식이므로 이 정책을 통과할 수 없습니다.

### 🛠️ 해결

`SKIP_ASSUME_ROLE` 환경변수로 로컬/ECS 동작을 분기합니다.

**`config.py`**
```python
skip_assume_role: bool = False
```

**로컬 `.env`**
```env
SKIP_ASSUME_ROLE=true
```

**`accounts.py`**
```python
if settings.skip_assume_role:
    aws_account_id = request.role_arn.split(":")[4]  # ARN에서 계정 ID 파싱
else:
    assumed = sts.assume_role(
        RoleArn=request.role_arn,
        RoleSessionName="AutoOpsSession",
        ExternalId=settings.external_id
    )
```

| 환경 | `SKIP_ASSUME_ROLE` | 인증 방식 |
|------|--------------------|-----------|
| 로컬 (Docker Compose) | `true` | ARN 파싱으로 계정 ID 추출 |
| ECS Fargate | `false` (기본값) | Task IAM Role → 실제 AssumeRole |

### 💡 교훈

Cross-Account 구조를 전제로 설계된 인증 흐름은 Same-Account 로컬 환경에서 재현이 불가능합니다.
**ECS Task Definition에 Task IAM Role을 부여하면** Access Key 없이 AssumeRole이 동작하며, MFA 정책도 적용되지 않습니다. 초기 설계 단계에서 로컬/ECS 간 인증 방식 차이를 먼저 파악해두는 것이 중요합니다.

---

## Issue 2. checkov 실행 불가 + FastAPI 서버 기동 실패

### 🛑 증상

두 문제가 동시에 발생했습니다.

**문제 A** — `checkov --version` 실행 시
```
ModuleNotFoundError: No module named '_bz2'
```

**문제 B** — `INFRACOST_API_KEY` 추가 후 `docker compose up --build` 시 FastAPI 기동 실패
```
pydantic_core._pydantic_core.ValidationError: 1 validation error for Settings
infracost_api_key
  Extra inputs are not permitted [type=extra_forbidden]
```

### 🕵️ 원인

**문제 A — Python 빌드 시점 의존성 누락**

Python은 빌드 시점에 시스템 라이브러리를 함께 컴파일합니다. `_bz2` 모듈은 `libbz2-dev`가 Python **설치 전**에 존재해야 포함됩니다. 이후에 `libbz2-dev`를 설치해도 기존 Python 바이너리와 venv에는 소급 적용되지 않습니다.

**문제 B — pydantic-settings `extra_forbidden` 기본 정책**

`pydantic-settings`는 `Settings` 클래스에 정의되지 않은 환경변수가 있으면 기본적으로 서버 기동을 차단합니다. `.env`에 `INFRACOST_API_KEY`를 추가했으나 `Settings` 필드 추가가 누락되어 ValidationError가 발생했습니다.

### 🛠️ 해결

**문제 A — WSL2 로컬: Python 재빌드**

```bash
sudo apt install -y libbz2-dev      # 시스템 라이브러리 먼저 설치
pyenv uninstall 3.11.9
pyenv install 3.11.9                # _bz2 포함 상태로 재빌드
rm -rf .venv
python -m venv .venv && source .venv/bin/activate
pip install checkov
checkov --version                   # ✅ 정상 출력 확인
```

**문제 A — Dockerfile: 필요 바이너리 명시적 설치**

백엔드 컨테이너가 Validation Loop(terraform validate → tfsec → checkov → infracost → terraform plan)를 직접 실행하므로 Dockerfile에 각 도구를 명시합니다.

```dockerfile
FROM python:3.11.9-slim
WORKDIR /app

RUN apt-get update && apt-get install -y \
    libpq-dev gcc curl unzip wget \
    && rm -rf /var/lib/apt/lists/*

RUN wget -O terraform.zip \
    https://releases.hashicorp.com/terraform/1.14.8/terraform_1.14.8_linux_amd64.zip \
    && unzip terraform.zip && mv terraform /usr/local/bin/ && rm terraform.zip

RUN curl -s \
    https://raw.githubusercontent.com/aquasecurity/tfsec/master/scripts/install_linux.sh | bash

RUN curl -fsSL \
    https://raw.githubusercontent.com/infracost/infracost/master/scripts/install.sh | sh

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
RUN pip install checkov

COPY . .
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
```

**문제 B — `config.py` 수정**

팀원 PR의 `ConfigDict` 방식에 맞춰 `extra="ignore"` 적용 및 필드 추가.

```python
from pydantic_settings import BaseSettings
from pydantic import ConfigDict

class Settings(BaseSettings):
    model_config = ConfigDict(
        env_file=".env",
        case_sensitive=False,
        extra="ignore"
    )
    # 기존 필드 유지 ...
    infracost_api_key: str = ""
```

### 💡 교훈

- **Python 설치 순서:** `libbz2-dev` 등 시스템 라이브러리는 반드시 Python 설치 전에 준비해야 합니다. 개발 환경 세팅 가이드(Epic 3 §1)에 아래 순서를 명시해 두었습니다.
  ```bash
  sudo apt install -y libbz2-dev libreadline-dev  # Python 설치 전 실행
  pyenv install 3.11.9
  ```
- **환경변수 추가 규칙:** `.env`에 키를 추가할 때 `Settings` 클래스 필드도 반드시 동시에 업데이트합니다. `extra="ignore"`는 실수에 대한 안전망이지, 필드 추가를 생략해도 되는 이유가 아닙니다.

---

## Issue 3. 프론트엔드 배포 방식 전환 (S3 → ECS Fargate)

> 📝 관련 회의록: [2026-05-07 회의](https://github.com/Team-msp-architect-2026/msp-team01/wiki/Meetings-and-Feedback#2026-05-07-회의)

### 🛑 증상

Epic 8 §6 프론트엔드 배포 단계에서 Next.js 빌드 실패. `output: 'export'` 설정 후 `npm run build` 시 아래 에러 반복 발생.

```
Error: Page "/projects/[id]/deploy" is missing "generateStaticParams()"
so it cannot be used with "output: export" config.
```

### 🕵️ 원인

Next.js 16.2.4 + Turbopack 환경에서 **`output: 'export'` + dynamic route + `'use client'`** 조합의 근본적인 충돌.

`output: 'export'`는 모든 dynamic route에 `generateStaticParams()` 함수가 있어야 정적 파일을 생성할 수 있다. 그런데 AutoOps 프론트엔드의 모든 dynamic route 페이지(`/projects/[id]/*`)가 `'use client'`로 작성되어 있어 `generateStaticParams()`를 직접 export할 수 없다.

**시도한 해결책들과 실패 원인:**

| 시도 | 내용 | 결과 |
|------|------|------|
| 1 | `page.tsx`에 `generateStaticParams` 직접 추가 | `'use client'` + `generateStaticParams` export 불가 → 빌드 에러 |
| 2 | 서버 컴포넌트 래퍼 분리 (`page.tsx` + `PageClient.tsx`) | Turbopack이 서버 컴포넌트의 `generateStaticParams` 미인식 버그 |
| 3 | `app/projects/[id]/layout.tsx`에 `generateStaticParams` 추가 | Next.js 16 Turbopack에서 layout → child page cascade 미작동 |
| 4 | `dynamicParams = false` 추가 | 동일 문제 지속 |
| 5 | Turbopack 비활성화 시도 | `--no-turbopack` 옵션 없음, `TURBOPACK=0` 환경변수 미작동 |

### 🕵️ 근본 원인

**Next.js 16.2.4 Turbopack 버그**: 서버 컴포넌트 래퍼가 `'use client'` 컴포넌트를 import할 때 `generateStaticParams`를 인식하지 못하는 버그. Next.js 공식 GitHub에도 유사 이슈 등록되어 있으나 미해결 상태.

### 🏗️ 해결 — 배포 방식 전환

팀 회의(2026-05-08)를 통해 S3 Static Export 방식을 포기하고 **ECS Fargate 서버 방식**으로 전환 결정.

**아키텍처 변경:**

```
변경 전
브라우저 → CloudFront → S3 (정적 파일)

변경 후
브라우저 → CloudFront → 프론트엔드 ALB → ECS Fargate (Next.js :3000)
                       백엔드 API    → 백엔드 ALB    → ECS Fargate (FastAPI :8000)
```

**`next.config.ts` 변경:**

```typescript
// 변경 전
const nextConfig: NextConfig = {
  output: 'export',
  trailingSlash: true,
  images: { unoptimized: true },
}

// 변경 후
const nextConfig: NextConfig = {
  output: 'standalone',
}
```

**`frontend/Dockerfile` 신규 작성:**

```dockerfile
FROM node:20.11.0-alpine AS base
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM base AS builder
COPY . .
RUN npm run build

FROM node:20.11.0-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
COPY --from=builder /app/public ./public
EXPOSE 3000
ENV PORT 3000
ENV HOSTNAME "0.0.0.0"
CMD ["node", "server.js"]
```

이후 ECR 이미지 빌드 → `autoops-frontend-alb` 생성 → ECS Service 배포 → CloudFront 오리진 교체 순서로 진행.

### 💡 교훈

- **Next.js + S3 Static Export의 제약:** `'use client'` 기반의 SPA는 `output: 'export'` 사용 시 dynamic route마다 `generateStaticParams`가 필요하다. 프로젝트 초기 설계 시 배포 방식(Static Export vs Server)을 먼저 결정하고 라우트 구조를 잡는 것이 중요하다.
- **Turbopack 안정성:** Next.js 16 Turbopack은 아직 일부 엣지 케이스에서 버그가 있다. 프로덕션 배포에는 Webpack 빌드를 병행 검토하는 것을 권장한다.
- **ECS 방식의 장점:** Dynamic route 제약 없음, SSR/SSG 혼용 가능, 서버 사이드 환경변수 주입이 용이하다.

---

## Issue 4. 회원가입 성공 후 로그인 불가

### 🛑 증상

`POST /api/auth/signup` 응답은 성공이나, 이후 로그인 시도 시 실패. Cognito 유저 목록에 `UNCONFIRMED` 계정이 누적됨.

```
AccessDeniedException when calling the AdminConfirmSignUp operation:
User: arn:aws:sts::611058323802:assumed-role/AutoOpsTaskRole/...
is not authorized to perform: cognito-idp:AdminConfirmSignUp
on resource: arn:aws:cognito-idp:us-west-2:611058323802:userpool/us-west-2_YdRLabBRe
```

### 🕵️ 원인

`/signup` 엔드포인트는 계정 생성 직후 관리자 확인 API를 연속 호출해 이메일 인증 없이 즉시 활성화하는 구조입니다.

```python
cognito.sign_up(...)               # 1단계: 계정 생성 (UNCONFIRMED)  ✅
cognito.admin_confirm_sign_up(...) # 2단계: CONFIRMED 전환           ❌ 권한 없음
```

`admin_confirm_sign_up`은 Cognito 관리자 API로 IAM 권한이 별도로 필요합니다.
`AutoOpsTaskRole`에 해당 권한이 누락되어 2단계에서 `AccessDeniedException`이 발생했고,
1단계는 성공했기 때문에 계정은 생성되었으나 `UNCONFIRMED` 상태로 남았습니다.

### 🛠️ 해결

`AutoOpsTaskRole`에 `cognito-idp:AdminConfirmSignUp` 인라인 정책을 추가합니다.

```bash
aws iam put-role-policy \
  --role-name AutoOpsTaskRole \
  --policy-name AutoOpsCognitoPolicy \
  --policy-document '{
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Action": ["cognito-idp:AdminConfirmSignUp"],
        "Resource": "arn:aws:cognito-idp:us-west-2:611058323802:userpool/us-west-2_YdRLabBRe"
      }
    ]
  }' \
  --region us-west-2
```

ECS 서비스 재배포 후 정상 동작 확인.

> **기존 UNCONFIRMED 계정 처리**
> ```bash
> aws cognito-idp admin-confirm-sign-up \
>   --user-pool-id us-west-2_YdRLabBRe \
>   --username <USERNAME> \
>   --region us-west-2
> ```

### 💡 교훈

Cognito `admin_*` API는 일반 사용자 API와 달리 IAM 권한이 별도로 필요합니다. 로컬 환경에서는 이 권한 차이가 드러나지 않아 ECS 배포 후에야 문제가 노출됩니다.

**ECS Task Role 설계 시 백엔드에서 호출하는 모든 AWS API의 권한을 사전에 목록화**해야 합니다. Cognito 관련 권한(`AdminConfirmSignUp`, `AdminGetUser`, `AdminDeleteUser`)은 초기 Task Role 설계에 포함해두는 것을 권장합니다.

---

## Issue 5. CloudFront 배포 후 전체 API CORS 차단

### 🛑 증상

CloudFront URL(`https://{CF_DOMAIN}`) 배포 후 모든 API 호출 실패. OPTIONS preflight 요청 단계에서 `400 Bad Request` 반환.

```
OPTIONS /api/auth/login HTTP/1.1" 400 Bad Request

Access to fetch at 'https://{CF_DOMAIN}/api/auth/login'
has been blocked by CORS policy
```

### 🕵️ 원인

`main.py`의 `CORSMiddleware`에 `localhost:3000`만 허용 Origin으로 등록되어 있어, CloudFront 도메인에서 오는 모든 요청이 preflight 단계에서 차단되었습니다.

```python
# 문제 코드
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],  # CF 도메인 누락
)
```

### 🛠️ 해결

허용 Origin을 환경변수로 분리해 로컬/운영 환경을 유연하게 관리합니다.

**`config.py`**
```python
allowed_origins: str = "http://localhost:3000"
```

**`main.py`**
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.allowed_origins.split(","),
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```

**ECS Task Definition 환경변수**
```json
{
  "name": "ALLOWED_ORIGINS",
  "value": "http://localhost:3000,https://{CF_DOMAIN}"
}
```

ECR 이미지 재빌드 → Task Definition 새 revision 등록 → ECS Service 업데이트.

| 환경 | `ALLOWED_ORIGINS` |
|------|-------------------|
| 로컬 `.env` | `http://localhost:3000` |
| ECS Task Definition | `http://localhost:3000,https://{CF_DOMAIN}` |

### 💡 교훈

CORS 허용 Origin을 코드에 하드코딩하면 새로운 배포 환경이 추가될 때마다 코드 수정과 재빌드가 필요합니다. 환경변수로 분리하면 Task Definition 업데이트만으로 대응할 수 있어 운영 유연성이 높아집니다.

로컬 개발 완료 후 ECS 배포 전 **CORS 허용 도메인 확인을 배포 체크리스트에 포함**해두는 것을 권장합니다.

---

## Issue 6. GCP 컬럼 추가 후 RDS 미반영으로 운영 500 에러

### 🛑 증상

Epic 9 GCP Connection 작업 중 `project.py`에 GCP 컬럼 4개를 추가하고 ECR 빌드·ECS 배포 후 운영 대시보드에서 500 에러 발생. 로그인 후 프로젝트 목록 조회 자체가 불가능한 상태였습니다.

```
psycopg2.errors.UndefinedColumn: column projects.gcp_project_id does not exist
LINE 1: ...projects.updated_at AS projects_updated_at, projects.gcp_p...
```

CloudWatch 로그에서 alembic 실행 흔적 없음. 서버는 정상 기동 상태.

### 🕵️ 원인

`backend/Dockerfile`의 CMD가 uvicorn만 직접 실행하도록 되어 있어 ECS 컨테이너 기동 시 `alembic upgrade head`가 실행되지 않았습니다.

```dockerfile
# 문제 코드
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
```

로컬 postgres에서는 마이그레이션을 직접 실행하여 검증했지만, 운영 RDS는 VPC 내부에 있어 로컬에서 직접 접근이 불가능합니다. ECS 컨테이너가 기동될 때 alembic이 실행되지 않으면 RDS에는 마이그레이션이 반영되지 않습니다.

결과적으로 서버 코드는 `gcp_project_id` 컬럼을 참조하는 최신 버전으로 실행되는데, RDS에는 해당 컬럼이 없어 모든 프로젝트 조회 요청에서 500 에러가 발생했습니다.

### 🛠️ 해결

Dockerfile CMD를 수정하여 컨테이너 기동 시 alembic이 먼저 실행되도록 변경 후 ECR 재빌드·ECS 재배포합니다.

```dockerfile
# 수정 후
CMD ["sh", "-c", "alembic upgrade head && uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload"]
```

배포 후 CloudWatch 로그에서 마이그레이션 실행 및 500 에러 해소를 확인합니다.

```
INFO [alembic.runtime.migration] Running upgrade d69c0a036a7b -> d9856a9e87c4, add_gcp_connect_columns_to_projects
INFO: Uvicorn running on http://0.0.0.0:8000
...
"GET /api/projects HTTP/1.1" 200 OK
```

### 💡 교훈

- **RDS 마이그레이션은 ECS 컨테이너에서 실행되어야 합니다**: 로컬 postgres 검증은 마이그레이션 파일의 정합성을 확인하는 것이고, 실제 RDS 반영은 ECS 컨테이너가 담당합니다. 프로젝트 초기부터 Dockerfile CMD에 `alembic upgrade head &&`를 포함해두어야 합니다.
- **배포 체크리스트에 CloudWatch 마이그레이션 로그 확인 추가**: 배포 완료 후 `Running upgrade` 로그가 찍혔는지 반드시 확인합니다. 로그가 없으면 마이그레이션이 실행되지 않은 것입니다.

---

## Issue 7. 크로스 계정 전환 시 파이프라인 전 구간 연쇄 장애
 
### 🛑 증상
 
플랫폼 계정(611058323802) 단독 테스트에서는 정상 동작하던 CraftOps → CoreOps → MirrorOps 전 파이프라인이, 사용자 계정(977237814885) 크로스 어카운트 구조로 전환하면서 7건의 장애가 연쇄 발생.
 
**A — GCP Terraform validate 실패**
```
Error: Reference to undeclared resource "default_vpc"
Error: Invalid value for "ip_cidr_range": empty string
```
 
**B — Skopeo ECR 이미지 복사 실패**
```
name unknown: The repository with name 'autoops-sample-app'
does not exist in the registry with id '977237814885'
```
 
**C — RDS Export KMS 키 오류**
```
InvalidParameterValue: The KMS key alias/aws/rds isn't a
customer managed key, only customer managed keys are allowed.
```
 
**D — RDS Export IAM 권한 오류**
```
IamRoleMissingPermissions: The IAM role AutoOpsRDSExportRole
isn't authorized to call s3:GetBucketLocation on autoops-dr-packages
```
 
**E — GCP Firewall terraform apply 실패**
```
Invalid value for field 'resource.sourceRanges[0]': 'sg-0242b769b1ef72fab'.
Must be a CIDR address range.
```
 
**F — EventBridge RDS 스냅샷 Rule FailedInvocations**
```
CloudWatch: FailedInvocations Count=1 (autoops-rds-snapshot-complete)
```
 
**G — failover-runner entrypoint.sh 문법 오류**
```
/entrypoint.sh: line 108: syntax error: unexpected end of file
from 'if' command on line 93
```
 
---
 
### 🕵️ 원인
 
플랫폼 계정 단독 테스트에서는 계정 경계가 없어 권한·리소스 참조 문제가 전부 숨겨져 있었음. 크로스 계정 전환 시 복합적 원인이 동시에 표면화됨.
 
| 장애 | 원인 |
|---|---|
| A | `mapper.py`에서 boto3 `Tags`를 list 아닌 dict로 가정 → `_vpc_ref()`가 항상 `"default_vpc"` 참조. VPC/Subnet 필드명을 camelCase로 조회했으나 실제 boto3 응답은 PascalCase |
| B | `dr_packager.py`에서 ECR URI를 사용자 계정 ID로 계산. 샘플 이미지는 플랫폼 ECR에만 존재 |
| C | `sqs_worker.py`의 `kms_key_id = "alias/aws/rds"`. AWS 관리형 키는 `StartExportTask` 불가 (AWS 정책) |
| D | IAM 정책 + S3 버킷 정책 양쪽 모두에 권한을 명시해야 하는 크로스 계정 특성. `AutoOpsRDSExportRole`이 IAM 정책과 S3 버킷 정책 양쪽에서 누락 |
| E | AWS SecurityGroup이 다른 SG를 inbound 소스로 참조(`sg-xxx`)할 수 있으나 GCP Firewall은 CIDR만 허용. `mapper.py`가 SG ID를 그대로 `source_ranges`에 삽입 |
| F | CF 스택으로 생성된 `AutoOpsDriftEventRole`의 `AllowSQSSend` 정책에 `autoops-mirrorops-trigger` ARN이 누락. 구버전 스택으로 생성된 계정이었음 |
| G | `entrypoint.sh`의 destroy 분기 `if [ "${ACTION}" = "destroy" ]` 블록의 `fi` 누락. 실패 시 백엔드 콜백 코드도 없었음 |
 
---
 
### 🛠️ 해결
 
**A — mapper.py 수정**
```python
# list/dict tags 모두 처리하는 헬퍼 추가
def _get_name_tag(cfg: dict) -> str:
    tags = cfg.get("tags") or cfg.get("Tags") or []
    if isinstance(tags, list):
        for t in tags:
            if t.get("Key") == "Name":
                return t.get("Value", "")
    elif isinstance(tags, dict):
        return tags.get("Name", "")
    return ""
 
# PascalCase 우선 조회 + 폴백
vpc_id = cfg.get("VpcId") or cfg.get("vpcId", "")
cidr   = cfg.get("CidrBlock") or cfg.get("cidrBlock", "")
 
# Firewall source_ranges SG/PL ID 필터링 (E번 동시 해결)
cidr_ranges = [
    r for r in raw_ranges
    if r and not r.startswith("sg-") and not r.startswith("pl-")
] or ["0.0.0.0/0"]
```
 
**B — dr_packager.py ECR URI 플랫폼 계정 고정**
```python
ecr_uri = "611058323802.dkr.ecr.us-west-2.amazonaws.com/autoops-sample-app:latest"
```
 
**C — sqs_worker.py KMS 키 CMK로 수정**
```python
kms_key_id = "alias/autoops-rds-export"  # 사용자 계정 CMK
```
CF 스택에 `AutoOpsRDSExportKMSKey` 리소스 추가 → 계정 연동 시 자동 생성
 
**D — IAM 정책 + S3 버킷 정책 양쪽 수정**
```python
# AutoOpsRDSExportRole IAM 정책 (CF 스택)
"Action": ["s3:PutObject","s3:GetObject","s3:ListBucket",
           "s3:DeleteObject","s3:GetBucketLocation"]
 
# autoops-dr-packages S3 버킷 정책 (accounts.py 섹션 10)
"Principal": {"AWS": [autoops_role_arn, rds_export_role_arn]},
"Action": [..., "s3:GetBucketLocation"]
```
 
**F — CF 스택 AutoOpsDriftEventRole 정책에 두 SQS ARN 추가**
```yaml
PolicyDocument:
  Statement:
    - Action: sqs:SendMessage
      Resource:
        - !Ref PlatformDriftSQSArn
        - !Ref PlatformMirrorOpsSQSArn
```
 
**G — failover-runner/entrypoint.sh 전체 재작성**
```bash
if [ "${TF_EXIT}" -eq 0 ]; then
    if [ "${ACTION}" = "destroy" ]; then
        # destroy 성공 콜백
    else
        # apply 성공 콜백
    fi
else
    # 실패 콜백 (신규 추가)
    curl ... -d '{"status":"failed"}'
fi
```
 
---
 
### 💡 교훈
 
- **계정 경계 테스트 필수**: 플랫폼 계정 단독 테스트로는 크로스 계정 권한·리소스 참조 문제가 전혀 드러나지 않음. 초기부터 사용자 계정 분리 테스트를 병행하는 것이 원칙
- **IAM 정책은 양쪽 모두**: 크로스 계정 S3 접근 시 IAM 정책과 버킷 정책 양쪽에 동시 명시 필요. 한쪽만 있으면 `AccessDenied`
- **boto3 응답 필드명**: EC2는 PascalCase, 서비스마다 일관성이 없어 실제 API 응답 기준으로 필드명 확인 필수
- **KMS**: RDS Export는 Customer Managed Key 필수. `alias/aws/rds` 등 AWS 관리형 키 사용 불가 (AWS 정책)
- **CF 스택 업데이트**: 기존 스택은 템플릿 변경 시 자동 반영 안 됨. `update-stack` 명시적 실행 또는 신규 계정 연동으로만 최신 버전 적용
---
 
## Issue 8. CloudFormation Config 순환 의존성 — boto3 순차 생성으로 전환
 
### 🛑 증상
 
`autoops-role.yaml` CF 스택에 AWS Config 관련 리소스를 추가하자 스택 생성 시 `CREATE_FAILED` 반환.
 
```
CloudFormation: CREATE_FAILED
Resource handler returned message:
"Circular dependency between resources detected"
```
 
### 🕵️ 원인
 
CF 스택에 ConfigRecorder, AutoOpsConfigRole, S3 버킷을 한 번에 정의하면 세 리소스 간 순환 의존성 발생.
 
```
ConfigRecorder → AutoOpsConfigRole 필요
AutoOpsConfigRole → S3 버킷 정책 필요
S3 버킷 정책 → ConfigRecorder ARN 필요
```
 
CF는 리소스 생성 순서를 의존성 기반으로 결정하는데, 이 구조에서는 어떤 순서로도 생성이 불가능해 스택 자체가 `CREATE_FAILED` 처리됨.
 
### 🛠️ 해결
 
Config 관련 리소스 전체를 CF 스택에서 제거 → `accounts.py` `_setup_config_and_drift()`로 이관. boto3로 순차 생성:
 
```python
# 1. S3 버킷 먼저 생성
s3.create_bucket(Bucket=f"autoops-config-{aws_account_id}", ...)
 
# 2. ConfigRole 생성
iam.create_role(RoleName="AutoOpsConfigRole", ...)
 
# 3. ConfigRecorder 생성 (Role ARN 참조 가능)
config.put_configuration_recorder(...)
 
# 4. DeliveryChannel 생성 (S3 버킷 참조 가능)
config.put_delivery_channel(...)
 
# 5. Recording 즉시 시작
config.start_configuration_recorder(...)
```
 
계정 연동(`POST /api/accounts/connect`) 시점에 즉시 실행되므로 배포 완료 직후부터 Drift 감지 동작.
 
**CF 스택 / accounts.py 역할 분리 원칙 확립**
 
| 구분 | 담당 리소스 |
|---|---|
| CF 스택 | AssumeRole 없이 생성 가능한 사용자 계정 부트스트랩 리소스 (AutoOpsRole, KMS Key, EventBridge Rule 등) |
| accounts.py | Config 관련 리소스 (순환 의존성) + 플랫폼 계정 리소스 정책 업데이트 (SQS/S3 정책) |
 
### 💡 교훈
 
- CF 스택은 리소스 간 순환 의존성이 없고, AssumeRole 없이 생성 가능한 것만 포함
- 리소스 간 순환 의존성이 있거나 플랫폼 계정 리소스를 함께 건드려야 하는 경우 → boto3 순차 생성으로 분리
- Config Recording은 계정 연동 시점에 즉시 시작해야 CraftOps 배포 완료 직후부터 Drift 감지 가능하므로 `accounts.py`에서 처리하는 것이 구조적으로도 적합