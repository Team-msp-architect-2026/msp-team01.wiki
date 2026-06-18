# 📈 Scenario & Testing

> **담당**: 공동 (김태승 · 김영찬)

---

## 시나리오 흐름

### 배경 — Lumos사

B2B 구독 SaaS를 운영하는 스타트업. 창업 8개월 차, 개발팀 6명. 기업 고객 3곳을 확보했지만 인프라는 백엔드 개발자가 겸직으로 관리 중. 기업 고객이 SLA 계약서에 RTO 요건을 요구했지만 DR 구성 자체가 없는 상황.

---

### Step 1 — 온보딩 & 인프라 설계

사용자가 AutoOps에 로그인하고 새 프로젝트를 생성한다. 자연어 프롬프트로 환경·리전·워크로드 요구사항을 입력하면, 의존성 가이드 6개 서브단계를 통해 네이밍 규칙과 상세 아키텍처를 확정한다.

```
"staging 환경 AWS 인프라 구성해줘.
 VPC + 퍼블릭/프라이빗 서브넷 + ECS Fargate + RDS PostgreSQL + ALB"
```

> 📸 : 자연어 입력 및 의존성 가이드 관련 화면
<img width="546" height="760" alt="image" src="https://github.com/user-attachments/assets/df92945a-731a-4ed2-a576-f6989b745010" />
<br>
<img width="800" height="400" alt="1" src="https://github.com/user-attachments/assets/cab85578-beb8-4269-9e40-4933e86e6f3b" />
<img width="800" height="400" alt="2" src="https://github.com/user-attachments/assets/b1a8977d-a3d7-4933-a40c-deca7e53d012" />
<img width="800" height="400" alt="3" src="https://github.com/user-attachments/assets/97c1f970-b612-4b94-8edf-e18f8e2d5750" />
<img width="800" height="400" alt="4" src="https://github.com/user-attachments/assets/57dbb6db-5a99-4a66-ad29-1721e119d8fd" />
<img width="800" height="400" alt="5" src="https://github.com/user-attachments/assets/24123d09-f097-4ef2-80a7-dc66fa2ed116" />
<img width="800" height="400" alt="6" src="https://github.com/user-attachments/assets/bc6095d9-55a3-43ea-961c-89af14f33c9b" />



---

### Step 2 — 검증 루프 (Validation Loop)

배포 전 4단계 순차 검증을 수행한다.

| 단계 | 내용 |
| :--- | :--- |
| HCL 문법 검사 | Terraform 코드 파싱 오류 사전 차단 |
| 보안 스캔 | tfsec + Checkov — IAM, 네트워크 설정 취약점 검출 |
| 비용 예측 | 월 예상 비용 산출 후 사용자에게 표시 |
| Terraform Plan | 실제 생성될 리소스 목록 미리 확인 |

사용자가 결과를 확인하고 배포를 승인한다.

> 📸 **화면 삽입**: 보안 스캔 / 비용 예측 / Terraform Plan 관련 화면
<img width="881" height="878" alt="image" src="https://github.com/user-attachments/assets/494cd437-9a58-4b40-876f-6bb02ba44f5f" />
<img width="905" height="611" alt="image" src="https://github.com/user-attachments/assets/efc87835-41df-4aa9-a425-28be52582b87" />

---

### Step 3 — AWS 인프라 배포

Ephemeral ECS Task(Terraform Runner)가 기동되어 실제 인프라를 생성한다. CloudWatch 로그가 WebSocket을 통해 프론트엔드에 실시간 스트리밍된다.

```
AWS 21개 리소스 배포 완료
├── VPC, 서브넷, 라우팅 테이블, IGW, NAT Gateway
├── Security Group (ALB / App / DB)
├── ALB + Target Group
├── ECS Cluster + Task Definition + Service
├── RDS PostgreSQL (Multi-AZ)
└── IAM Role / ECR
```

배포 완료 시 `EventBridge InfraDeploymentCompleted` 이벤트가 발행된다.

> 📸 **화면 삽입 **: 배포 중 로그 스트리밍 / 배포 완료 관련 화면
<img width="885" height="747" alt="image" src="https://github.com/user-attachments/assets/d58e3da7-bf02-4cd9-a66f-85c216020c85" />

<img width="940" height="553" alt="image" src="https://github.com/user-attachments/assets/2f82603c-f281-4f2b-b0b9-9a34484865da" />

---

### Step 4 — 아키텍처 다이어그램 자동 생성 (CoreOps)

배포 완료 이벤트를 수신하면 Bedrock Claude Sonnet이 리소스 목록을 분석하여 Mermaid 다이어그램과 한국어 설명을 자동 생성한다. 결과는 대시보드 아키텍처 탭에 렌더링된다.

> 📸 **화면 삽입**: 아키텍처 다이어그램 자동 생성 관련 화면
<img width="929" height="344" alt="image" src="https://github.com/user-attachments/assets/6bb0c108-ab8e-4f33-bd8c-809bb182ebc0" />
---

### Step 5 — GCP DR Package 자동 구성 (MirrorOps)

EventBridge 이벤트를 수신한 MirrorOps가 즉시 DR 패키지 구성을 시작한다.

```
배포 완료 이벤트 (EventBridge)
    │
    ▼
20개 AWS 리소스 정보 자동 수집
    │
    ▼
룰 엔진 + Bedrock 보완 → AWS → GCP 15개 리소스 매핑
    │
    ├── Terraform HCL 코드 생성 → S3 저장
    ├── 컨테이너 이미지 복사 (Skopeo, Docker 데몬 없음) → GCP Artifact Registry
    └── RDS 스냅샷 비동기 Export → S3 (Parquet) → 상태 dr_packages.status: "ready"
```

GCP에 상시 리소스를 운영하지 않는 **Warm Standby** 전략으로 비용을 절감하면서 DR Package를 상시 최신 상태로 유지한다.

> 📸 **화면 삽입**: MirrorOps DR Package 구성 관련 화면
<img width="982" height="947" alt="image" src="https://github.com/user-attachments/assets/63647fd5-d8cb-4eba-b139-e37859c90693" />

---

### Step 6 — 운영 거버넌스 상시 가동 (CoreOps)

배포 완료 이후 AWS Config + EventBridge 기반 Drift 감지가 상시 작동한다.

| 항목 | 동작 |
| :--- | :--- |
| Drift 감지 | AWS Config 리소스 변경 → EventBridge → SQS → Drift Worker |
| 심각도 분류 | CRITICAL / HIGH / MEDIUM / LOW 자동 분류 |
| Slack 알림 | CRITICAL 감지 후 1분 이내 발송 |
| Audit Log | 모든 변경 이력 자동 기록 (보존 1년 이상) |

팀원이 AWS 콘솔에서 보안그룹을 직접 수정해도 즉시 감지하여 알림을 발송한다.

> 📸 **화면 삽입 예정**: Drift 감지 및 Slack 알림 / Audit Log 관련 화면
<img width="920" height="922" alt="image" src="https://github.com/user-attachments/assets/1c7a659a-e2c7-451d-ade2-43fa32104172" />
<br>
<img width="743" height="881" alt="image" src="https://github.com/user-attachments/assets/0a531bf9-038e-451f-87f0-99b2995ba31e" />

---

### Step 7 — 페일오버 실행

DR이 필요한 상황에서 MirrorOps 페일오버 페이지에서 모드를 선택하고 실행한다.

- **Simulation 모드**: 예상 페일오버 흐름 단계별 확인 (GCP 리소스 실제 생성 없음)
- **Actual 모드**: terraform apply → GCP 15개 리소스 실제 생성 → Cloud SQL 데이터 복원

실행 완료 후 GCP 리소스 삭제(`terraform destroy`) 버튼으로 정리한다.

> 📸 **화면 삽입**: 페일오버 실행 및 GCP 리소스 생성 관련 화면
<img width="863" height="806" alt="image" src="https://github.com/user-attachments/assets/f7b8d3d0-3351-4c05-a08a-f3b471c10fa9" />
<img width="906" height="786" alt="image" src="https://github.com/user-attachments/assets/8730c4af-119b-4b01-8ec6-b3c4a8e04ba7" />

---

## 페일오버 테스트

### Simulation 모드

Simulation 모드는 GCP 리소스를 실제로 생성하지 않는다. 각 단계별 예상 소요 시간이 하드코딩된 값으로 순서대로 표시되며, 실제 페일오버 시 어떤 흐름으로 진행되는지를 사용자에게 미리 보여주는 용도다.

| 단계 | 예상 소요 |
| :--- | :--- |
| Terraform Init | ~2초 |
| Terraform Plan | GCP 15개 리소스 |
| Terraform Apply | 시뮬레이션 |
| Cloud SQL 복원 예상 | ~12분 |
| Cloud Run 배포 예상 | 2분 10초 |
| Load Balancer 헬스체크 | 시뮬레이션 |

> GCP 연동 없이도 Simulation 모드는 실행 가능하다.

---

### Actual 모드

Actual 모드는 GCP에 실제로 15개 리소스를 배포하고 Cloud SQL 데이터를 복원하는 실제 페일오버를 실행한다.

**사전 조건**

- GCP 계정 연동 완료 (`/projects/{id}/gcp-connect` — SA JSON 키 업로드)
- DR Package `status: "ready"` 확인
- S3 DR Package에 `main.tf` 존재 확인

**실행 방법**

1. 프로젝트 대시보드 → MirrorOps 탭 → "페일오버" 버튼
2. **실제 페일오버 실행** 선택
3. 프로젝트명 입력 (확인용)
4. 🔴 **페일오버 실행** 클릭
5. Failover ECS Task 기동 → GCP terraform apply 실행
6. WebSocket 로그 실시간 스트리밍 확인
7. 완료 후 **GCP 리소스 삭제** 버튼으로 정리

**GCP 미연동 시 차단 동작**

```json
POST /api/mirror/{project_id}/failover
→ 400 {"code": "GCP_NOT_CONNECTED", ...}
```

---

## RTO 측정 결과

| 항목 | 목표 | 실측 |
|------|------|------|
| RTO | 15분 이내 | 12~13분 (Epic09 E2E 검증, GCP 15개 리소스 기준) |

> **실측 환경**: `us-west-2` (AWS) → `us-west1` (GCP), GCP 15개 리소스 기준

---

### 🔗 바로가기

| [목록](Home) | [🤝 Collaboration Guide ←](Collaboration-Guide) | [💰 Cost & Policy →](Cost-and-Policy) |
| :--- | :--- | :--- |
