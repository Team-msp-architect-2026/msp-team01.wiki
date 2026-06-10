# 💰 Cost & Policy

> **담당**: 공동 (김태승 · 김영찬)

> ⚙️ **리전**: `us-west-2 (Oregon)` | 환율 기준: $1 = ₩1,380 (산정 시점)

---

## 비용 산정

> 실제 운영 기준 추정치. 야간 중지 정책 적용 시 가동률 약 27% (평일 09:00~18:00 기준).

### 플랫폼 인프라 비용 (상시 운영 기반)

| 서비스 | 리소스 | 절감 (야간 중지) | 최대 (24/7) |
| :--- | :--- | ---: | ---: |
| ECS Fargate | `autoops-backend-service` (0.5vCPU / 1GB) | $3~$4/월 | ~$7/월 |
| ECS Fargate | `autoops-frontend-service` (0.5vCPU / 1GB) | $3~$4/월 | ~$7/월 |
| RDS PostgreSQL | `autoops-platform-rds` (db.t3.micro) | $3~$4/월 | ~$12/월 |
| ECR | 5개 리포지토리 (storage + transfer) | $0.5~$1/월 | $0.5~$1/월 |
| ALB | autoops-alb | $2~$3/월 | $2~$3/월 |
| CloudFront + S3 | 프론트엔드 정적 배포 | $1~$2/월 | $1~$2/월 |
| Amazon Cognito | 인증 (MAU 100 이하 무료 구간) | $0~$1/월 | $0~$1/월 |
| **합계** | | **$12~$19/월** | **$30~$31/월** |

> **RDS 주의**: AWS는 RDS 인스턴스가 7일 초과 중지 시 자동으로 재시작한다. 주말 포함 7일 이상 중지 시 월요일 이전 자동 기동 → 실제 가동률은 27% 이상일 수 있다.

---

### CraftOps 실행 비용

| 항목 | 단위 비용 | 월 예상 |
| :--- | :--- | ---: |
| Amazon Bedrock (`claude-sonnet-4-20250514`) | $0.03~$0.05/요청 | $1~$3/월 |
| ECS Fargate Ephemeral Task (Terraform Runner) | $0.01~$0.02/실행 | $0.3~$0.6/월 |
| S3 Terraform State 저장 | ~$0.023/GB | $0.1~$0.5/월 |
| tfsec / Checkov 검증 (컨테이너 실행 시간) | ECS Task 포함 | — |
| **합계** | | **$1.5~$4/월** |

> Bedrock 사용: HCL 코드 생성, 의존성 가이드 자연어 처리, 비용 예측 보완

---

### MirrorOps 실행 비용

| 항목 | 단위 비용 | 월 예상 |
| :--- | :--- | ---: |
| Amazon Bedrock (`claude-sonnet-4-20250514`) | $0.01~$0.02/요청 | $0.1~$0.3/월 |
| ECS Fargate Ephemeral Task (Failover Runner) | $0.01~$0.02/실행 | $0.2~$0.4/월 |
| S3 DR Package 저장 (HCL + 스냅샷 Export) | ~$0.023/GB | $1~$2/월 |
| RDS 스냅샷 Export (Parquet) | ~$0.01/GB | $0.5~$1/월 |
| **합계** | | **$1.8~$3.7/월** |

> Bedrock 사용: AWS → GCP 리소스 매핑 보완 (룰 엔진 처리 후 미매핑 항목 보완)

---

### CoreOps 실행 비용

| 항목 | 단위 비용 | 월 예상 |
| :--- | :--- | ---: |
| Amazon Bedrock (`claude-sonnet-4-20250514`) | $0.01~$0.02/요청 | $0.1~$0.3/월 |
| AWS Config (리소스 레코딩) | ~$0.003/리소스/평가 | $0.1~$0.5/월 |
| EventBridge + SQS | 월 1M 건 이하 무료 구간 | ~$0/월 |
| CloudWatch Logs 저장 | ~$0.03/GB | $0.3~$1/월 |
| **합계** | | **$0.5~$1.8/월** |

> Bedrock 사용: 배포 완료 이벤트 수신 시 Mermaid 아키텍처 다이어그램 자동 생성

---

### 데모 인프라 비용 (1일 기준)

> 페일오버 테스트(Actual 모드) 실행 시 GCP에 임시 리소스를 생성하는 비용.

| 항목 | 리소스 | 비용 (1일) |
| :--- | :--- | ---: |
| AWS (Fargate + RDS + 기타) | autoops-cluster 풀 가동 | $8.58~$13.52 |
| GCP (15개 리소스) | Cloud SQL + Cloud Run + LB 등 | $3.60~$5.67 |
| **합계** | | **$12.18~$19.19/일** |

> GCP 리소스는 페일오버 테스트 완료 후 `terraform destroy`로 즉시 삭제한다.

---

### 총 비용 (2개월 프로젝트 기준)

| 항목 | 절감 시 | 최대 시 |
| :--- | ---: | ---: |
| 플랫폼 인프라 × 2개월 | $24~$38 | $60~$62 |
| CraftOps × 2개월 | $3~$8 | $8~$26 |
| MirrorOps × 2개월 | $3.6~$7.4 | $10~$18 |
| CoreOps × 2개월 | $1~$3.6 | $3.6~$7.2 |
| 데모 인프라 (1일 × 수회) | $12~$19 | $12~$19 |
| **합계** | **$43~$76** | **$93~$132** |
| **원화 환산** | **약 ₩59,000~₩105,000** | **약 ₩128,000~₩182,000** |

---

## 야간 중지 정책

> 평일 업무 시간(09:00~18:00)에만 리소스를 운영한다. 가동률 약 27% 유지.

### 스케줄 요약

| 구분 | 시작 | 종료 | 비고 |
| :--- | :--- | :--- | :--- |
| 평일 (월~금) | 09:00 KST | 18:00 KST | 9시간 운영 |
| 야간 (평일 18:00 이후) | — | — | ECS/RDS 중지 |
| 주말 (토~일) | — | — | ECS 중지, RDS 7일 규칙 주의 |

> ⚠️ RDS는 7일 초과 중지 시 AWS가 자동 재시작한다. 주말이 포함된 경우 월요일 이전 자동 기동될 수 있다.

---

### infra/stop.sh — 인프라 중지

```bash
# infra/stop.sh
#!/bin/bash
set -e
echo "🛑 AutoOps 플랫폼 인프라 중지 시작..."

# 백엔드 ECS Service desired count → 0
aws ecs update-service \
  --cluster autoops-cluster \
  --service autoops-backend-service \
  --desired-count 0 \
  --region us-west-2 > /dev/null
echo "✅ ECS Service 중지"

# 프론트엔드 ECS Service desired count → 0
aws ecs update-service \
  --cluster autoops-cluster \
  --service autoops-frontend-service \
  --desired-count 0 \
  --region us-west-2 > /dev/null
echo "✅ 프론트엔드 ECS Service 중지"

# RDS 중지
aws rds stop-db-instance \
  --db-instance-identifier autoops-platform-rds \
  --region us-west-2 > /dev/null
echo "✅ RDS 중지 요청 (완료까지 약 1~2분)"

echo "🛑 AutoOps 플랫폼 인프라 중지 완료"
echo "재시작: ./infra/start.sh"
```

---

### infra/start.sh — 인프라 시작

```bash
# infra/start.sh
#!/bin/bash
set -e
echo "🚀 AutoOps 플랫폼 인프라 시작..."

# RDS 시작
RDS_STATUS=$(aws rds describe-db-instances \
  --db-instance-identifier autoops-platform-rds \
  --region us-west-2 \
  --query 'DBInstances[0].DBInstanceStatus' --output text)

if [ "${RDS_STATUS}" = "stopped" ]; then
  aws rds start-db-instance \
    --db-instance-identifier autoops-platform-rds \
    --region us-west-2 > /dev/null
  echo "⏳ RDS 시작 중... (약 3~5분 소요)"
  aws rds wait db-instance-available \
    --db-instance-identifier autoops-platform-rds \
    --region us-west-2
  echo "✅ RDS 시작 완료"
else
  echo "ℹ️ RDS 이미 실행 중: ${RDS_STATUS}"
fi

# 백엔드 ECS Service desired count → 1
aws ecs update-service \
  --cluster autoops-cluster \
  --service autoops-backend-service \
  --desired-count 1 \
  --region us-west-2 > /dev/null
echo "✅ ECS Service 시작"

# 프론트엔드 ECS Service desired count → 1
aws ecs update-service \
  --cluster autoops-cluster \
  --service autoops-frontend-service \
  --desired-count 1 \
  --region us-west-2 > /dev/null
echo "✅ 프론트엔드 ECS Service 시작"

echo "🚀 AutoOps 플랫폼 인프라 시작 완료"
```

---

### 사용법

```bash
# 실행 권한 부여 (최초 1회)
chmod +x infra/start.sh infra/stop.sh

./infra/stop.sh    # 퇴근 시
./infra/start.sh   # 출근 시
```

---

## Warm Standby 절감률

> GCP 상시 운영(Hot Standby) 대비 약 90% 이상 절감.

AutoOps의 DR 전략은 **Warm Standby**다. GCP에 리소스를 상시 운영하지 않고, DR Package(HCL + 스냅샷)를 S3에 항상 최신 상태로 유지한 뒤 페일오버 시에만 `terraform apply`로 GCP 리소스를 생성한다.

### Hot Standby vs Warm Standby 비교

| 항목 | Hot Standby | Warm Standby (AutoOps) |
| :--- | ---: | ---: |
| GCP 상시 운영 비용 | $80~$110/월 | ~$0/월 (테스트 시에만 발생) |
| S3 DR Package 저장 | — | $1~$2/월 |
| 페일오버 준비 상태 | 즉시 | DR Package `status: ready` |
| RTO | < 1분 | 12~13분 |
| **월 절감액** | | **약 $78~$108/월** |
| **절감률** | | **약 90~95%** |

### Warm Standby 운영 방식

```
AWS 배포 완료
    │
    ▼
MirrorOps 자동 실행
  ├── AWS 리소스 수집 → GCP Terraform HCL 생성 → S3 저장
  ├── ECR 이미지 → GCP Artifact Registry 복사 (Skopeo)
  └── RDS 스냅샷 Export → S3 (Parquet)
    │
    ▼
dr_packages.status = "ready"  (GCP 리소스는 미생성)
    │
    ▼
페일오버 발생 시 → terraform apply → GCP 15개 리소스 생성 (약 12~13분)
    │
    ▼
테스트 완료 → terraform destroy → GCP 리소스 삭제
```

> DR Package는 AWS 인프라 변경 시마다 자동으로 갱신된다.

---

### 🔗 바로가기

| [목록](Home) | [📈 Scenario & Testing ←](Scenario-and-Testing) | [🔥 Troubleshooting →](Troubleshooting) |
| :--- | :--- | :--- |
