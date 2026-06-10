# 🤝 Collaboration Guide

> **담당**: 공동 (김태승 · 김영찬)

---

## 개발 환경 설정

### 버전 고정

| 항목 | 버전 | 고정 파일 |
|------|------|-----------|
| Python | 3.11.9 | `.python-version` |
| Node.js | 20.11.0 | `.nvmrc` |
| Terraform | 1.14.8 | `.terraform-version` |

### 환경별 설치

| 구분 | OS | 비고 |
|------|----|------|
| 김태승 (MirrorOps) | macOS Apple Silicon (arm64) | |
| 김영찬 (CraftOps) | Windows 11 + WSL2 Ubuntu 22.04 (amd64) | 모든 작업 WSL2 안에서 진행 |

---

### macOS 설치 (김태승)

**1. Homebrew 기반 CLI 도구 설치**

```bash
brew install git pyenv nvm tfenv awscli
brew install --cask docker google-cloud-sdk
```

> ⚠️ gcloud는 `brew upgrade --cask google-cloud-sdk`로만 업데이트한다. `gcloud components update` 사용 금지.

**2. Python 3.11.9**

```bash
pyenv install 3.11.9
pyenv global 3.11.9
python --version  # Python 3.11.9
```

**3. Node.js 20.11.0**

```bash
# .zshrc에 nvm 초기화 추가 후 터미널 재시작
export NVM_DIR="$HOME/.nvm"
[ -s "/opt/homebrew/opt/nvm/nvm.sh" ] && \. "/opt/homebrew/opt/nvm/nvm.sh"

nvm install 20.11.0
nvm use 20.11.0
node --version  # v20.11.0
```

**4. Terraform 1.14.8**

```bash
tfenv install 1.14.8
tfenv use 1.14.8
terraform --version  # Terraform v1.14.8
```

**5. AWS CLI 설정**

```bash
aws configure
# Default region name: us-west-2
# Default output format: json

aws sts get-caller-identity  # AutoOps 계정 Account ID 확인
```

**6. gcloud SDK 설정**

```bash
gcloud init
gcloud auth application-default login
gcloud config set project {autoops-gcp-project-id}
```

**7. Docker Desktop 설정**

Docker Desktop → Settings → General → **"Use Rosetta for x86_64/amd64 emulation"** ✅ 활성화

> `linux/amd64` 플랫폼 빌드 필수. ECS Fargate + Ephemeral Runner는 모두 `linux/amd64`로 실행된다.

---

### Windows WSL2 설치 (김영찬)

> ⚠️ **핵심 원칙**: 모든 작업은 WSL2(Ubuntu) 터미널 안에서 진행한다. PowerShell/CMD에서 직접 작업하면 줄바꿈 문제, 경로 문제, Terraform 오류가 발생한다.

**1. WSL2 Ubuntu 22.04 설치** (PowerShell 관리자)

```powershell
wsl --install -d Ubuntu-22.04
# 설치 후 재부팅 → Ubuntu 사용자명/비밀번호 설정
```

이후 모든 명령은 **Ubuntu 터미널**에서 실행한다.

**2. 기본 패키지 설치**

```bash
sudo apt update && sudo apt install -y \
  git curl unzip build-essential \
  libssl-dev libffi-dev libpq-dev python3-dev
```

**3. Python 3.11.9 (pyenv)**

```bash
curl https://pyenv.run | bash

cat >> ~/.bashrc << 'EOF'
export PYENV_ROOT="$HOME/.pyenv"
command -v pyenv >/dev/null || export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
EOF

source ~/.bashrc

pyenv install 3.11.9
pyenv global 3.11.9
python --version  # Python 3.11.9
```

**4. Node.js 20.11.0 (nvm)**

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc

nvm install 20.11.0
nvm use 20.11.0
nvm alias default 20.11.0
node --version  # v20.11.0
```

**5. Terraform 1.14.8 (tfenv)**

```bash
git clone https://github.com/tfutils/tfenv.git ~/.tfenv
echo 'export PATH="$HOME/.tfenv/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

tfenv install 1.14.8
tfenv use 1.14.8
terraform --version  # Terraform v1.14.8
```

**6. AWS CLI v2**

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip && sudo ./aws/install
rm -rf awscliv2.zip aws/

aws configure
# Default region: us-west-2 / output: json
aws sts get-caller-identity
```

**7. gcloud SDK**

```bash
curl https://sdk.cloud.google.com | bash
source ~/.bashrc

gcloud init
gcloud auth application-default login
gcloud config set project {autoops-gcp-project-id}
```

**8. Docker Desktop WSL2 연동**

Docker Desktop (Windows) → Settings → Resources → WSL Integration → **Ubuntu-22.04** ✅ 활성화

```bash
docker --version  # WSL2 터미널에서 Docker 접근 확인
```

**9. 레포지토리 클론**

```bash
# WSL2 홈 디렉토리에 클론 — Windows 경로(/mnt/c/) 사용 금지
cd ~
git clone https://github.com/Team-msp-architect-2026/msp-team01.git
cd msp-team01
git config core.autocrlf false
```

---

## Git 협업 규칙

### 브랜치 전략

| 브랜치 | 용도 |
| :--- | :--- |
| `main` | 릴리즈 브랜치 — PR + 1 Review 필수 |
| `develop` | 통합 브랜치 — PR 필수 |
| `feature/epic{n}-{description}` | 작업 브랜치 |

**흐름**

```
feature/epic{n}-{description}
    │
    ▼  PR (GitHub Actions CI 통과 후 머지)
  develop
    │
    ▼  PR (1 Review 필수)
   main
```

**Branch Protection Rules**

| 브랜치 | 규칙 |
| :--- | :--- |
| `main` | Require pull request before merging, Require 1 approving review |
| `develop` | Require pull request before merging |

---

### PR 규칙

**브랜치 생성**

```bash
git checkout develop
git checkout -b feature/epic{n}-{작업-설명}
# 예: feature/epic1-project-foundation
```

**커밋 메시지 형식**

```
{type}({scope}): {제목}
```

| type | 용도 |
| :--- | :--- |
| `feat` | 새 기능 |
| `fix` | 버그 수정 |
| `chore` | 설정, 빌드, 패키지 등 기타 |
| `refactor` | 리팩토링 |
| `docs` | 문서 |

**PR Comment 형식**

PR 생성 시 코멘트에 변경 사항을 bullet로 작성한다.

```
* `projects` 테이블에 GCP 연동을 위한 컬럼 4개(gcp_project_id 등) 추가 및 마이그레이션 적용
* GCP 계정 연동, 상태 조회, 해제 API 구현 (gcp_connect.py)
* 프로젝트별 GCP 서비스 계정(SA) 인증 로직 분리 (gcp_auth.py)
* GCP 미연동 상태일 경우 MirrorOps Sync 및 Failover 요청 차단 방어 로직 추가
* FastAPI 라우터 등록 및 ECR 빌드/ECS 배포 완료
```

**PR 생성 → develop 머지**

```bash
git push origin feature/epic{n}-{작업-설명}
# GitHub에서 PR 생성 → develop 브랜치로 머지
```

---

## Alembic 마이그레이션 규칙

> 마이그레이션 파일 생성은 **한 번에 한 명만**
> PR 머지 후 상대방은 즉시 `alembic upgrade head` 실행

```bash
alembic revision --autogenerate -m "add_table"  # 새 마이그레이션
alembic upgrade head                             # 적용
alembic downgrade -1                             # 롤백
alembic current                                  # 상태 확인
```

---

## .env 관리

> `.env` 파일은 절대 커밋 금지 — `.gitignore` 필수 등록
> `.env.example` 파일로 필요한 키 목록만 공유

**백엔드 (`backend/.env.example`)**

```bash
# AWS (로컬 개발 전용 — ECS Fargate 환경에서는 IAM Role 사용)
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-west-2

# AI
GEMINI_API_KEY=
BEDROCK_REGION=us-west-2

# DB (로컬 PostgreSQL)
DB_HOST=localhost
DB_PORT=5432
DB_NAME=autoops
DB_USER=autoops
DB_PASSWORD=

# Cognito
COGNITO_USER_POOL_ID=
COGNITO_CLIENT_ID=
```

**프론트엔드 (`frontend/.env.example`)**

```bash
NEXT_PUBLIC_API_URL=http://localhost:8000
NEXT_PUBLIC_WS_URL=ws://localhost:8000
```

로컬 개발 시 `.env.example`을 복사해서 사용한다.

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env.local
```

---

## .gitattributes (줄바꿈 통일)

> Mac ↔ WSL2 협업 시 줄바꿈 충돌 방지 — LF 고정

```gitattributes
* text=auto eol=lf
*.sh text eol=lf
*.py text eol=lf
*.tf text eol=lf
*.ts text eol=lf
*.tsx text eol=lf
*.json text eol=lf
*.yml text eol=lf
*.yaml text eol=lf
*.md text eol=lf
*.env text eol=lf
*.png binary
*.jpg binary
```

> ⚠️ `.gitattributes`는 반드시 **레포지토리 첫 번째 커밋**에 포함해야 한다. 나중에 추가하면 기존 파일에 적용되지 않는다.

---

### 🔗 바로가기

| [목록](Home) | [🚀 CI/CD Pipeline ←](CI-CD-Pipeline) | [📈 Scenario & Testing →](Scenario-and-Testing) |
| :--- | :--- | :--- |
