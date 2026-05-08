# 🔥 Troubleshooting
 
 
## 이슈 기록
 


### 1. 🐍 checkov `_bz2` 모듈 오류 + FastAPI 기동 실패
 
| 발생일 | 담당 | 모듈 | 심각도 | 환경 |
|--------|------|------|--------|------|
| 2026-04-29 | 김영찬 | CraftOps | S3 | 로컬 Docker Compose |
 
**증상**
 
두 가지 문제가 동시에 발생했다.
 
- `checkov --version` 실행 시 `ModuleNotFoundError: No module named '_bz2'`
- `.env`에 `INFRACOST_API_KEY` 추가 후 `docker compose up --build` 실행 시 FastAPI 기동 실패
  ```
  pydantic_core._pydantic_core.ValidationError: 1 validation error for Settings
  infracost_api_key
    Extra inputs are not permitted [type=extra_forbidden]
  ```
 
**원인 파악 과정**
 
문제 1의 경우, `pip install checkov` 재설치와 `sudo apt install -y libbz2-dev` 설치 후 재설치를 시도했으나 동일 오류가 지속됐다. Python은 빌드 시점에 시스템 라이브러리 포함 여부를 결정하므로, `libbz2-dev` 없이 먼저 빌드된 Python에는 `_bz2` 모듈이 없고 이후 라이브러리를 설치해도 기존 Python/venv에는 소급 적용되지 않는다.
 
문제 2의 경우, `config.py` `Settings` 클래스에 `infracost_api_key` 필드만 추가했으나 동일 오류가 지속됐다. 팀원 PR의 `ConfigDict` 방식과 충돌이 발생했고, `git pull origin develop` 시도 시 로컬 미커밋 변경사항으로 merge conflict가 발생했다. pydantic-settings가 기본적으로 정의되지 않은 환경변수를 `extra_forbidden`으로 처리한다는 것을 확인했다.
 
**해결**
 
문제 1 — WSL2 로컬에서 `libbz2-dev`를 먼저 설치한 뒤 Python과 venv를 재생성했다.
 
```bash
sudo apt install -y libbz2-dev
pyenv uninstall 3.11.9
pyenv install 3.11.9
rm -rf .venv
python -m venv .venv
source .venv/bin/activate
pip install checkov
checkov --version
```
 
문제 1 — Dockerfile에 바이너리 설치를 추가했다. Validation Loop(terraform validate, tfsec, checkov, infracost, terraform plan)는 백엔드 컨테이너가 직접 실행하고, terraform apply는 별도 Ephemeral ECS Task(terraform-runner)가 담당한다.
 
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
 
문제 2 — 팀원 PR의 `ConfigDict` 방식과 통합하여 `extra="ignore"` 추가 및 필드 선언을 함께 반영했다.
 
```python
from pydantic_settings import BaseSettings
from pydantic import ConfigDict
 
class Settings(BaseSettings):
    model_config = ConfigDict(
        env_file=".env",
        case_sensitive=False,
        extra="ignore"
    )
    # 기존 필드 유지
    infracost_api_key: str = ""
 
settings = Settings()
```
 
merge conflict 해결:
 
```bash
git add backend/app/core/config.py
git commit -m "fix: add infracost_api_key and extra=ignore to Settings"
git pull --no-rebase origin develop
git add backend/app/core/config.py
git commit -m "fix: resolve merge conflict in config.py"
```
 
**재발 방지**
 
- WSL2 Python 설치 시 `libbz2-dev`를 Python 설치 전에 먼저 실행하도록 순서를 명시한다.
  ```bash
  sudo apt install -y libbz2-dev libreadline-dev
  pyenv install 3.11.9
  ```
- `.env`에 새 키를 추가할 때 `Settings` 클래스에 필드도 반드시 함께 추가한다 (팀 규칙).
- `ConfigDict`에 `extra="ignore"`를 기본 설정으로 유지하여 미등록 환경변수로 인한 기동 오류를 방지한다.
---
 
### 2. 🔐 Same-Account AssumeRole 차단 (MFA Enforce 정책)
 
| 발생일 | 담당 | 모듈 | 심각도 | 환경 |
|--------|------|------|--------|------|
| 2026-04-27 | 김영찬 | CraftOps | S3 | 로컬 Docker Compose |
 
**증상**
 
`POST /api/accounts/connect` 호출 시 400 `AWS_ROLE_ERROR`가 반환되며 계정 연동이 불가했다.
 
```
botocore.exceptions.ClientError: AccessDenied
User: arn:aws:iam::611058323802:user/student04
is not authorized to perform: sts:AssumeRole
on resource: arn:aws:iam::611058323802:role/AutoOpsRole
```
 
**원인 파악 과정**
 
`AutoOpsRole` 생성 및 ExternalId 일치를 확인했으나 여전히 실패했다. `student04` 유저에 `AllowAssumeAutoOpsRole` 인라인 정책을 추가했으나 `AccessDenied`가 지속됐다. MFA 세션 토큰을 발급하여 `.env`에 주입을 시도했으나 `SESSION_TOKEN` 특수문자로 인해 반영에 실패했다. AKIA 기본 키로 `GetSessionToken`을 시도했으나 기존 환경변수 ASIA 세션 키가 우선 적용되어 실패했다.
 
`Admin-MFA-Enforce` 정책을 분석하여 `sts:AssumeRole`이 MFA 없으면 차단된다는 것을 확인했다. 실제 서비스 구조에서는 AutoOps 서버 계정(A)이 사용자 계정(B)에 Cross-Account AssumeRole을 수행하므로 MFA 정책 적용 대상이 아니다. 그러나 로컬 테스트 환경에서는 두 계정이 동일한 `611058323802`여서 같은 계정 내 AssumeRole이 `Admin-MFA-Enforce` 정책에 차단됐다. Docker 컨테이너는 ECS Task IAM Role을 부여받을 수 없어 MFA 없는 Access Key 방식으로 동작하므로 이 정책에 막힌 것이다.
 
**해결**
 
로컬 환경에서는 AssumeRole 자체를 건너뛰는 `SKIP_ASSUME_ROLE` 분기를 추가했다.
 
`config.py` — 환경변수 추가:
```python
skip_assume_role: bool = False
```
 
`.env` (로컬):
```
SKIP_ASSUME_ROLE=true
```
 
`accounts.py` — bypass 분기 추가:
```python
if settings.skip_assume_role:
    # ARN에서 계정 ID 직접 추출
    aws_account_id = request.role_arn.split(":")[4]
else:
    # 실제 AssumeRole 실행 (ECS 배포 시)
    assumed = sts.assume_role(...)
```
 
**재발 방지**
 
- 로컬 환경과 ECS 환경의 인증 방식 차이를 개발 초기 설계 단계에서 파악한다.
- `SKIP_ASSUME_ROLE`은 환경변수로 명확히 분리하여 관리한다.
  - 로컬: `SKIP_ASSUME_ROLE=true`
  - ECS Fargate: `SKIP_ASSUME_ROLE=false` (기본값)
- ECS Task Definition에 Task IAM Role을 부여하면 Access Key가 불필요하고 MFA 정책 적용 대상에서 제외되어 AssumeRole이 정상 동작한다 (기술참조문서 §17 참고).
---
 
### 3. 👤 회원가입 후 UNCONFIRMED 상태 지속 (로그인 불가)
 
| 발생일 | 담당 | 모듈 | 심각도 | 환경 |
|--------|------|------|--------|------|
| 2026-05-07 | 김영찬 | 공동 | S2 | ECS Fargate |
 
**증상**
 
`POST /api/auth/signup` 호출 시 회원가입 성공 응답은 수신했으나, 이후 로그인이 불가능했다. Cognito 유저 목록에는 UNCONFIRMED 계정이 지속적으로 누적됐다.
 
```
An error occurred (AccessDeniedException) when calling the AdminConfirmSignUp operation:
User: arn:aws:sts::611058323802:assumed-role/AutoOpsTaskRole/...
is not authorized to perform: cognito-idp:AdminConfirmSignUp
on resource: arn:aws:cognito-idp:us-west-2:611058323802:userpool/us-west-2_YdRLabBRe
because no identity-based policy allows the cognito-idp:AdminConfirmSignUp action
```
 
**원인 파악 과정**
 
Cognito 유저 상태를 조회하여 UNCONFIRMED 계정 11개를 확인했다. 수동으로 `admin-confirm-sign-up`을 실행하여 개별 계정을 CONFIRMED 처리할 수 있었으나 근본 해결이 아니었다. `AutoOpsTaskRole` IAM 정책을 확인하여 `cognito-idp:AdminConfirmSignUp` 권한이 누락된 것을 확인했다.
 
`auth.py`의 `/signup` 엔드포인트는 `sign_up` 직후 `admin_confirm_sign_up`을 연속 호출하여 이메일 인증 없이 자동으로 CONFIRMED 상태로 전환하는 구조다.
 
```python
cognito.sign_up(...)               # 1단계: 계정 생성 (UNCONFIRMED)
cognito.admin_confirm_sign_up(...) # 2단계: 즉시 CONFIRMED 전환
```
 
`admin_confirm_sign_up`은 Cognito 관리자 API로 IAM 권한이 필요한데 `AutoOpsTaskRole`에 해당 권한이 없어 2단계에서 `AccessDeniedException`이 발생했다. 1단계는 성공하여 계정은 생성되지만 UNCONFIRMED 상태로 남았다.
 
**해결**
 
`AutoOpsTaskRole`에 `cognito-idp:AdminConfirmSignUp` 인라인 정책을 추가했다.
 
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
 
ECS 재배포 후 신규 회원가입 시 자동 CONFIRMED 전환이 정상 동작했다.
 
**재발 방지**
 
- ECS Task Role 설계 시 사용하는 Cognito 관리자 API에 필요한 권한을 사전에 목록화한다.
- `AutoOpsTaskRole` 정책에 Cognito 관련 권한을 초기 설계 단계에서 포함한다.
- 로컬 테스트 시 `admin_confirm_sign_up` 권한 차단 여부를 사전에 확인한다 (로컬은 MFA 정책으로 차단될 수 있음).
---
 
### 4. 🌐 CloudFront 경유 API 호출 전체 차단 (CORS)
 
| 발생일 | 담당 | 모듈 | 심각도 | 환경 |
|--------|------|------|--------|------|
| 2026-05-07 | 김영찬 | 공동 | S1 | ECS Fargate |
 
**증상**
 
CloudFront URL을 통한 모든 API 호출이 실패했다. 브라우저 콘솔에 CORS 오류가 발생했고, 백엔드 로그에는 OPTIONS preflight 요청에 대해 400 Bad Request가 기록됐다.
 
브라우저 콘솔:
```
Access to fetch at 'https://{CF_DOMAIN}/api/auth/login'
has been blocked by CORS policy
```
 
백엔드 로그:
```
OPTIONS /api/auth/login HTTP/1.1" 400 Bad Request
```
 
**원인 파악 과정**
 
로컬 환경에서는 문제가 없었기 때문에 CloudFront 라우팅 설정을 먼저 점검했다. `/api/*` 경로에 대한 백엔드 ALB 오리진 설정과 Cache Behavior는 정상이었다. 백엔드 로그를 확인하니 OPTIONS 요청 자체가 400으로 차단되고 있었다. 이는 FastAPI 미들웨어 레벨에서 preflight를 거부한다는 의미였다. `main.py`의 `CORSMiddleware` 설정을 확인하니 `allow_origins`에 `http://localhost:3000`만 등록되어 있었고 CloudFront 도메인이 빠져 있었다.
 
**해결**
 
`allow_origins`를 환경변수로 분리하여 로컬과 운영 환경을 각각 대응했다.
 
`config.py` — 필드 추가:
```python
allowed_origins: str = "http://localhost:3000"
```
 
`main.py` — settings에서 읽도록 수정:
```python
app.add_middleware(
    CORSMiddleware,
    allow_origins=settings.allowed_origins.split(","),
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)
```
 
ECS Task Definition 환경변수 추가:
```json
{
  "name": "ALLOWED_ORIGINS",
  "value": "http://localhost:3000,https://{CF_DOMAIN}"
}
```
 
배포 순서: ECR 이미지 재빌드 → Task Definition 신규 revision 등록 → ECS Service 업데이트
 
**재발 방지**
 
- ECS 배포 전 CORS 허용 도메인 체크리스트를 별도로 확인한다.
- Epic 배포 시 Task Definition 환경변수 등록 체크리스트에 `ALLOWED_ORIGINS` 항목을 포함한다.
- 로컬 `.env`에는 `localhost:3000`, Task Definition에는 CF 도메인을 포함한 값으로 분리 관리한다.
---