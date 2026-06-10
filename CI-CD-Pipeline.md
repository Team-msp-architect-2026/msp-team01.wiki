# 🚀 CI/CD Pipeline

> **담당**: 공동 (김태승 · 김영찬)

---

## 파이프라인 흐름

AutoOps의 CI/CD는 **자동 CI + 수동 CD** 구조다. GitHub Actions가 코드 품질을 자동 검증하고, 실제 ECR 빌드·ECS 배포는 검증 완료 후 수동 CLI로 실행한다.

```
코드 변경
    │
    ▼
feature 브랜치 Push → PR 생성
    │
    ▼
GitHub Actions CI (자동)
  ├── backend/** 변경 → Backend CI (Python 3.11.9 + postgres)
  └── frontend/** 변경 → Frontend CI (Node.js 20.11.0)
    │
    ▼
CI 통과 → develop / main 머지
    │
    ▼
수동 배포 (CLI)
  ├── ECR 로그인
  ├── docker buildx build --platform linux/amd64 --push
  └── aws ecs update-service --force-new-deployment
```

> **핵심 원칙**: CI는 자동, CD는 수동. 배포 타이밍은 팀이 직접 통제한다.

---

## GitHub Actions

### 트리거 조건

| 워크플로우 | 트리거 브랜치 | 트리거 경로 |
| :--- | :--- | :--- |
| `backend-ci.yml` | `develop`, `main` | `backend/**` |
| `frontend-ci.yml` | `develop`, `main` | `frontend/**` |

push와 pull_request 이벤트 모두 트리거된다. 해당 경로에 변경이 없으면 워크플로우가 실행되지 않는다.

---

### Backend CI (`backend-ci.yml`)

```yaml
name: Backend CI

on:
  push:
    branches: [develop, main]
    paths:
      - 'backend/**'
  pull_request:
    branches: [develop, main]
    paths:
      - 'backend/**'

jobs:
  lint-and-test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:15-alpine
        env:
          POSTGRES_DB: autoops_test
          POSTGRES_USER: autoops
          POSTGRES_PASSWORD: test_password
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432

    steps:
      - uses: actions/checkout@v4

      - name: Set up Python 3.11.9
        uses: actions/setup-python@v5
        with:
          python-version: '3.11.9'

      - name: Install dependencies
        run: |
          cd backend
          pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run health check
        run: |
          cd backend
          python -c "from app.main import app; print('Import OK')"
        env:
          DB_HOST: localhost
          DB_PORT: 5432
          DB_NAME: autoops_test
          DB_USER: autoops
          DB_PASSWORD: test_password
          COGNITO_USER_POOL_ID: placeholder
          COGNITO_CLIENT_ID: placeholder
          GEMINI_API_KEY: placeholder
```

**검증 내용**: postgres 서비스 컨테이너를 실행한 상태에서 FastAPI 앱 Import 유효성을 확인한다. DB 연결, 모델 로드, 라우터 등록 오류를 사전에 차단한다.

---

### Frontend CI (`frontend-ci.yml`)

```yaml
name: Frontend CI

on:
  push:
    branches: [develop, main]
    paths:
      - 'frontend/**'
  pull_request:
    branches: [develop, main]
    paths:
      - 'frontend/**'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Set up Node.js 20.11.0
        uses: actions/setup-node@v4
        with:
          node-version: '20.11.0'
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json

      - name: Install dependencies
        run: |
          cd frontend
          npm ci

      - name: TypeScript type check
        run: |
          cd frontend
          npx tsc --noEmit

      - name: Build
        run: |
          cd frontend
          npm run build
        env:
          NEXT_PUBLIC_API_URL: http://localhost:8000
          NEXT_PUBLIC_WS_URL: ws://localhost:8000
```

**검증 내용**: TypeScript 타입 체크(`tsc --noEmit`)와 Next.js 프로덕션 빌드를 순서대로 실행한다. 타입 오류와 빌드 실패를 머지 전에 차단한다.

---

## Docker 플랫폼 주의사항

> ECS Fargate와 Ephemeral Terraform Runner는 `linux/amd64`로 실행된다.
> Mac (Apple Silicon) 기본 빌드는 `linux/arm64` → ECS에서 실행 불가.

```bash
# 빌드 시 반드시 플랫폼 명시
docker buildx build --platform linux/amd64 -t {image}:{tag} .
```

```yaml
# docker-compose.yml (로컬 개발)
services:
  backend:
    platform: linux/amd64
  postgres:
    platform: linux/amd64
```

> ⚠️ `--no-cache` 옵션은 npm 네트워크 오류를 유발할 수 있다 — 제거 후 실행 권장.

---

## 배포 흐름

CI 통과 후 수동으로 ECR 이미지를 빌드·푸시하고 ECS 서비스를 업데이트한다.

### 1단계: ECR 로그인

```bash
ACCOUNT_ID=$(aws sts get-caller-identity --query Account --output text)

aws ecr get-login-password --region us-west-2 \
  | docker login --username AWS --password-stdin \
    "${ACCOUNT_ID}.dkr.ecr.us-west-2.amazonaws.com"
```

---

### 2단계: 이미지 빌드 & ECR 푸시

**백엔드**

```bash
docker buildx build --platform linux/amd64 \
  -t "${ACCOUNT_ID}.dkr.ecr.us-west-2.amazonaws.com/autoops-backend:latest" \
  --push ./backend/
```

**프론트엔드**

```bash
docker buildx build --platform linux/amd64 \
  --build-arg NEXT_PUBLIC_API_URL=https://{CLOUDFRONT_DOMAIN} \
  --build-arg NEXT_PUBLIC_WS_URL=wss://{CLOUDFRONT_DOMAIN} \
  -t "${ACCOUNT_ID}.dkr.ecr.us-west-2.amazonaws.com/autoops-frontend:latest" \
  --push ./frontend/
```

---

### 3단계: ECS 서비스 강제 재배포

**백엔드**

```bash
aws ecs update-service \
  --cluster autoops-cluster \
  --service autoops-backend-service \
  --force-new-deployment \
  --region us-west-2 > /dev/null

aws ecs wait services-stable \
  --cluster autoops-cluster \
  --services autoops-backend-service \
  --region us-west-2 && echo "✅ 백엔드 배포 완료"
```

**프론트엔드**

```bash
aws ecs update-service \
  --cluster autoops-cluster \
  --service autoops-frontend-service \
  --force-new-deployment \
  --region us-west-2 > /dev/null

aws ecs wait services-stable \
  --cluster autoops-cluster \
  --services autoops-frontend-service \
  --region us-west-2 && echo "✅ 프론트엔드 배포 완료"
```

> `aws ecs wait services-stable`은 새 Task가 안정 상태에 진입할 때까지 블로킹된다. 배포 완료 전 API를 호출하는 실수를 방지한다.

---

### 🔗 바로가기

| [목록](Home) | [🏗️ Infrastructure Setup ←](Infrastructure-Setup) | [🤝 Collaboration Guide →](Collaboration-Guide) |
| :--- | :--- | :--- |
