# 🪞 MirrorOps

> **담당**: 김태승
>
> **철학**: "AWS 인프라가 배포되는 순간, GCP DR이 자동으로 준비된다" (Event-Driven)

---

## 모듈 개요

CraftOps 배포 완료 이벤트를 수신하는 순간, AWS 리소스를 자동으로 감지하고 GCP 리소스로 매핑하여 DR Package를 생성한다. GCP에 실제 리소스를 상시 운영하지 않는 Warm Standby 전략으로 Hot Standby 대비 약 90% 비용을 절감하면서 12분 내 복구를 보장한다.

```
EventBridge InfraDeploymentCompleted
    │
    ▼
SQS (autoops-mirrorops-trigger, VisibilityTimeout=300s — 5분 디바운싱)
    │
    ▼
Phase 1 ── ResourceDetector → MappingEngine → DRPackager (이미지+스냅샷 시작)
    │
    ▼
Phase 2 ── RDS 스냅샷 완료 감지 → S3 Export → DR Package "ready"
```

---

## MirrorOps 아키텍처 토폴로지

<img width="962" height="1220" alt="3" src="https://github.com/user-attachments/assets/aa42aefd-be2b-445a-9ae2-3a78e11c590e" />

---

## 리소스 감지

> EventBridge 트리거 → AWS Config + boto3로 배포된 리소스 자동 수집

### 동작 방식

```
ResourceDetector.detect_all(project_id, prefix, environment)
    │
    ├── Cross-Account IAM AssumeRole → boto3 Session 발급
    │
    └── AWS Config SelectResourceConfig API
            네이밍 패턴 {prefix}-{env}-* 으로 필터링
            → 20개 리소스 정보 수집 및 정규화
            → aws_resources 테이블 저장
```

**감지 대상 리소스 타입:**

| AWS Config 리소스 타입 | 설명 |
| :--- | :--- |
| `AWS::EC2::VPC` | VPC |
| `AWS::EC2::Subnet` | 서브넷 (Public×2 / Private×2) |
| `AWS::EC2::InternetGateway` | 인터넷 게이트웨이 |
| `AWS::EC2::NatGateway` | NAT 게이트웨이 |
| `AWS::EC2::RouteTable` | 라우트 테이블 (Public / Private) |
| `AWS::EC2::SecurityGroup` | 보안 그룹 (ALB / App / DB) |
| `AWS::ElasticLoadBalancingV2::LoadBalancer` | ALB |
| `AWS::ElasticLoadBalancingV2::TargetGroup` | Target Group |
| `AWS::IAM::Role` | IAM Role |
| `AWS::ECS::Cluster` | ECS 클러스터 |
| `AWS::ECS::TaskDefinition` | ECS Task Definition |
| `AWS::ECS::Service` | ECS Service |
| `AWS::RDS::DBSubnetGroup` | RDS 서브넷 그룹 |
| `AWS::RDS::DBInstance` | RDS Instance |

---

## AWS → GCP 매핑

### 매핑 전략

| 방식 | 대상 | Confidence |
| :--- | :--- | :---: |
| 룰 기반 매핑 엔진 | VPC, Subnet, Route Table, NAT GW, RDS, IAM Role | `auto` |
| Bedrock (Claude Sonnet) 보완 | Security Group, ALB, ECS Service | `review` |

> `auto` — Terraform 코드 자동 적용
> `review` — 사용자 검토 후 확인 필요

### AWS → GCP 매핑 테이블

| AWS 리소스 | GCP 리소스 | 방식 |
| :--- | :--- | :---: |
| `AWS::EC2::VPC` (×1) | `google_compute_network` (×1) | auto |
| `AWS::EC2::Subnet` (×4) | `google_compute_subnetwork` (×4) | auto |
| `AWS::EC2::RouteTable` (×2) | `google_compute_router` (×2) | auto |
| `AWS::EC2::NatGateway` (×1) | `google_compute_router_nat` (×1) | auto |
| `AWS::RDS::DBInstance` (×1) | `google_sql_database_instance` (×1) | auto |
| `AWS::IAM::Role` (×1) | `google_service_account` (×1) | auto |
| `AWS::EC2::SecurityGroup` (×3) | `google_compute_firewall` (×3) | review |
| `AWS::ElasticLoadBalancingV2::LoadBalancer` (×1) | `google_compute_backend_service` (×1) | review |
| `AWS::ECS::Service` (×1) | `google_cloud_run_service` (×1) | review |

> AWS 20개 리소스 → GCP 15개 리소스 (중복 타입 통합, GCP 최적 구조로 재편)

---

## DR Package 구조

> Terraform 코드 + 컨테이너 이미지 + DB 스냅샷을 패키징하여 S3에 저장

| 구성 요소 | 저장 위치 | 설명 |
| :--- | :--- | :--- |
| GCP Terraform 코드 | S3 (`autoops-dr-packages`) | MappingEngine이 생성한 HCL, terraform validate 통과 |
| 컨테이너 이미지 | GCP Artifact Registry (`autoops-repo`, `us-west1`) | Skopeo로 ECR → GCP Artifact Registry 직접 복사 |
| RDS 스냅샷 | S3 (`autoops-dr-packages`) | RDS CreateSnapshot → start_export_task (Parquet Export) |

**2단계 비동기 패키징 흐름:**

```
Phase 1 (즉시 실행)
    ├── Skopeo: ECR → GCP Artifact Registry 이미지 복사
    ├── RDS CreateSnapshot 호출 (시작만)
    └── S3 latest/ 저장 (HCL + image_ref.json + snapshot_ref: "pending")
         dr_packages.status = "preparing"

Phase 2 (RDS 스냅샷 완료 후 — 비동기)
    ├── EventBridge RDS DB Snapshot Event 감지
    ├── RDS start_export_task() → S3 Parquet Export
    └── snapshot_ref.json export_status = "ready"
         dr_packages.status = "ready"
         Slack 알림 발송
```

---

## Warm Standby 전략

| 항목 | 값 |
| :--- | :--- |
| 목표 RTO | 12분 이내 |
| 목표 RPO | 3분 이내 (동기화 시점 기준) |
| GCP 상시 운영 여부 | X — DR Package 상시 최신화만 유지 |
| 비용 절감률 | Hot Standby 대비 약 90% 이상 |

### 페일오버 실행 흐름

**Simulation 모드** — 실제 GCP 리소스를 생성하지 않고 예상 RTO를 산출한다.

```
POST /api/mirror/{project_id}/failover  { "mode": "simulation" }
    │
    ▼
DR Package status = "ready" 확인
    │
    ▼
terraform init + terraform plan (apply 없음)
    │
    ▼
예상 RTO 12분 반환
```

**Actual 모드** — 실제 GCP에 인프라를 배포한다.

```
POST /api/mirror/{project_id}/failover  { "mode": "actual", "confirm_project_name": "..." }
    │
    ▼
confirm_project_name 일치 여부 검증 (오조작 방지)
    │
    ▼
DR Package status = "ready" 확인
    │
    ▼
GCS 버킷 자동 생성 (Terraform 상태 저장용)
    │
    ▼
terraform apply → GCP 리소스 15개 생성
    │
    ▼
RTO 측정 및 failover_history 저장
```

---

### 🔗 바로가기

| [목록](Home) | [⚙️ CraftOps ←](CraftOps) | [📊 CoreOps →](CoreOps) |
| :--- | :--- | :--- |