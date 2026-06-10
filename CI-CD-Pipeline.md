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

| 워크플로우 | 파일 | 트리거 브랜치 | 트리거 경로 |
| :--- | :--- | :--- | :--- |
| Backend CI | `backend-ci.yml` | `develop`, `main` | `backend/**` |
| Frontend CI | `frontend-ci.yml` | `develop`, `main` | `frontend/**` |

push와 pull_request 이벤트 모두 트리거된다. 해당 경로 변경이 없으면 실행되지 않는다.

---

### Backend CI

Python 3.11.9 + postgres 서비스 컨테이너를 실행한 상태에서 FastAPI 앱 Import 유효성을 확인한다. DB 연결·모델 로드·라우터 등록 오류를 머지 전에 차단하는 것이 목적이다.

**핵심 설정:**

- 테스트 DB: postgres:15-alpine 컨테이너 (`pg_isready` 헬스체크)
- 검증 방식: `python -c "from app.main import app"` — 실제 테스트 러너 없이 Import 가능 여부만 확인
- Cognito · Gemini 키는 `placeholder` 값으로 주입 (실제 호출 없음)

> 전체 워크플로우 파일: `.github/workflows/backend-ci.yml`

---

### Frontend CI

Node.js 20.11.0 환경에서 TypeScript 타입 체크와 Next.js 프로덕션 빌드를 순서대로 실행한다.

**핵심 설정:**

- `npx tsc --noEmit` → 타입 오류 사전 차단
- `npm run build` → 빌드 실패 사전 차단
- `NEXT_PUBLIC_*` 환경변수는 `localhost` 더미값으로 주입

> 전체 워크플로우 파일: `.github/workflows/frontend-ci.yml`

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
| `deploy-backend.yml` | `backend/**` | ECR push → ECS 재배포 → `/health` Health Check |
| `deploy-frontend.yml` | `frontend/**` | ECR push (NEXT_PUBLIC_* build-arg 주입) → ECS 재배포 |
| `deploy-failover-runner.yml` | `failover-runner/**` | ECR push only (Ephemeral Task) |

`workflow_dispatch`로 수동 실행도 가능하다.

---

### 워크플로우 공통 구조

세 파일 모두 동일한 패턴을 따른다. 실제 값(`<ACCOUNT_ID>` 등)은 각 파일의 `env:` 블록에 정의되어 있다.

```yaml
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
      docker buildx build --platform linux/amd64 \
        -t $IMAGE_URI:${{ github.sha }} \
        -t $IMAGE_URI:latest \
        --push ./{서비스}/

  - name: Force ECS Redeployment
    run: aws ecs update-service --force-new-deployment ...

  - name: Wait for Service Stable
    run: aws ecs wait services-stable ...
```

**서비스별 차이점:**
- **backend**: `Wait for Service Stable` 후 `/health` 엔드포인트 Health Check 추가
- **frontend**: `Build, Tag, Push` 시 `NEXT_PUBLIC_API_URL` / `NEXT_PUBLIC_WS_URL` build-arg 주입 (빌드 타임 번들 고정)
- **failover-runner**: Ephemeral ECS Task — ECS 재배포 단계 없음 (ECR push만)

> 전체 워크플로우 파일: `.github/workflows/deploy-{backend|frontend|failover-runner}.yml`

---

## Docker 플랫폼 주의사항

ECS Fargate와 Ephemeral Task는 `linux/amd64`로 실행된다. Mac (Apple Silicon) 기본 빌드는 `linux/arm64`이므로 반드시 플랫폼을 명시해야 한다.

```bash
docker buildx build --platform linux/amd64 -t {image}:{tag} .
```

> ⚠️ `--no-cache` 옵션은 npm 네트워크 오류를 유발할 수 있다 — 제거 후 실행 권장.

---

### 🔗 바로가기

| [목록](Home) | [🏗️ Infrastructure Setup ←](Infrastructure-Setup) | [🤝 Collaboration Guide →](Collaboration-Guide) |
| :--- | :--- | :--- |