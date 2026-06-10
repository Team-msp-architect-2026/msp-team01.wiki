# 🚀 CI/CD Pipeline

> **담당**: 공동 (김태승 · 김영찬)

---

## 파이프라인 흐름

AutoOps의 CI/CD는 **자동 CI + 자동 CD** 구조다. GitHub Actions가 코드 품질을 검증하고, ECR 빌드·ECS 배포까지 자동으로 실행한다.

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
GitHub Actions CD (자동 — OIDC)
  ├── backend/** 변경       → deploy-backend.yml
  ├── frontend/** 변경      → deploy-frontend.yml
  └── failover-runner/** 변경 → deploy-failover-runner.yml
    │
    ▼
ECR push → ECS force-new-deployment → services-stable 대기
```

> **핵심 원칙**: CI/CD 모두 자동. Access Key 없이 GitHub OIDC → IAM Role Assume 방식으로 인증.

---

## GitHub Actions CI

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

## GitHub Actions CD (OIDC 방식)

### OIDC 인증 구조

Access Key를 GitHub Secrets에 저장하지 않는다. GitHub OIDC 토큰 → AWS STS AssumeRoleWithWebIdentity → 임시 자격증명 방식을 사용한다.

```
develop/main push
    │
    ▼
GitHub OIDC 토큰 자동 발급
    │
    ▼
AWS STS AssumeRoleWithWebIdentity
  → autoops-github-actions-role (임시 자격증명)
    │
    ▼
ECR 로그인 → docker buildx build --platform linux/amd64 → ECR push
    │
    ▼
ECS force-new-deployment → services-stable 대기
```

**IAM Role**

| 항목 | 값 |
| :--- | :--- |
| Role 이름 | `autoops-github-actions-role` |
| 연결 정책 | `AutoOpsDeployPolicy` (ECRAuth / ECRPush / ECSRedeploy) |
| Trust 조건 | 우리 레포에서 발급된 OIDC 토큰만 허용 (`StringLike` 조건) |

> 상세 설정 절차 (IAM Role 생성, 정책 연결, Task Definition 태그 확인) → Epic08 §16

---

### CD 워크플로우 파일

| 파일 | 트리거 경로 | 동작 |
| :--- | :--- | :--- |
| `deploy-backend.yml` | `backend/**` | ECR push → ECS 재배포 → Health Check |
| `deploy-frontend.yml` | `frontend/**` | ECR push (NEXT_PUBLIC_* build-arg 주입) → ECS 재배포 |
| `deploy-failover-runner.yml` | `failover-runner/**` | ECR push only (Ephemeral Task) |

`workflow_dispatch`로 수동 실행도 가능하다.

---

### 워크플로우 공통 구조

세 파일 모두 동일한 구조를 따른다. 계정·도메인 등 실제 값은 `env:` 블록에만 집중되어 있다.

```yaml
env:
  AWS_REGION: us-west-2
  ECR_REGISTRY: <ACCOUNT_ID>.dkr.ecr.us-west-2.amazonaws.com
  ECR_REPOSITORY: autoops-{서비스명}
  ECS_CLUSTER: autoops-cluster
  ECS_SERVICE: autoops-{서비스명}-service
  ROLE_ARN: arn:aws:iam::<ACCOUNT_ID>:role/autoops-github-actions-role

jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      id-token: write   # OIDC 토큰 발급 필수
      contents: read

    steps:
      - uses: actions/checkout@v4

      - name: Configure AWS Credentials (OIDC)
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ env.ROLE_ARN }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, Tag, Push
        run: |
          docker buildx build \
            --platform linux/amd64 \
            -t $IMAGE_URI:${{ github.sha }} \
            -t $IMAGE_URI:latest \
            --push \
            ./{서비스 디렉토리}/

      - name: Force ECS Redeployment
        run: |
          aws ecs update-service \
            --cluster ${{ env.ECS_CLUSTER }} \
            --service ${{ env.ECS_SERVICE }} \
            --force-new-deployment \
            --region ${{ env.AWS_REGION }} > /dev/null

      - name: Wait for Service Stable
        run: |
          aws ecs wait services-stable \
            --cluster ${{ env.ECS_CLUSTER }} \
            --services ${{ env.ECS_SERVICE }} \
            --region ${{ env.AWS_REGION }}
```

**서비스별 차이점**

- **backend**: `Wait for Service Stable` 후 `/health` 엔드포인트 Health Check 추가
- **frontend**: `Build, Tag, Push` 시 `NEXT_PUBLIC_API_URL` / `NEXT_PUBLIC_WS_URL` build-arg 주입 (빌드 타임 번들 고정)
- **failover-runner**: Ephemeral ECS Task — `Force ECS Redeployment` 단계 없음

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

### 🔗 바로가기

| [목록](Home) | [🏗️ Infrastructure Setup ←](Infrastructure-Setup) | [🤝 Collaboration Guide →](Collaboration-Guide) |
| :--- | :--- | :--- |
