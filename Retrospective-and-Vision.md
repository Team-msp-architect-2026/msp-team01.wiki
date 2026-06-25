# 🌟 Retrospective & Vision

---

## 최종 회고

AutoOps는 **인프라 엔지니어가 반복 작업이 아닌 아키텍처 설계에 집중할 수 있는 환경**을 만들자는 하나의 문제의식에서 출발했다.

2개월간 두 명의 팀원이 CraftOps·MirrorOps·CoreOps 세 모듈을 마일스톤 흐름대로 설계·구현·통합했다. 최종 결과물은 자연어 입력 하나로 AWS 21개 리소스를 배포하고, 배포 완료 즉시 GCP DR Package를 자동 구성하며, 이후 인프라 Drift를 실시간 감시하는 단일 자동화 파이프라인이다.

E2E 검증(Epic 08) 기준으로 RTO 12~13분을 실측했으며, Warm Standby 전략으로 Hot Standby 대비 약 90% 비용을 절감했다. CI/CD는 GitHub OIDC 기반으로 구성되어 Access Key 없이 ECR 빌드·ECS 배포까지 자동화했다.

---

## KPT 회고

### ✅ Keep — 잘한 것

- **단일 파이프라인 완결성**
  - 자연어 입력 → AWS 배포 → GCP DR → Drift 감지까지 인터럽트 없는 E2E 흐름을 실제로 구현했다.

- **하이브리드 지능 설계**
  - 룰 엔진(결정론적 정확성)과 Bedrock AI(유연한 보완)를 역할 분리하여 매핑 신뢰도를 높였다. `auto` / `review` 두 신뢰 등급을 명시해 사용자가 결과를 직접 판단할 수 있게 했다.

- **보안 우선 아키텍처**
  - IAM AssumeRole 기반 크로스 어카운트 연결, 영구 키 없이 임시 자격증명만 사용, GitHub OIDC 방식의 CD 파이프라인 등 보안 원칙을 구현 전반에 일관되게 적용했다.

- **비용 통제**
  - Warm Standby 전략($0 GCP 상시 운영), CoreOps 모니터링에 외부 솔루션 없이 CloudWatch API 직접 조회, 야간 중지 정책(가동률 약 27%)으로 2개월 총 비용을 ₩59,000~₩105,000 내로 관리했다.

- **문서화**
  - 각 모듈의 설계 의도·트레이드오프·운영 정책을 GitHub Wiki에 실시간으로 기록하여 개인 지식이 아닌 팀 지식으로 유지했다.

---

### ⚠️ Problem — 아쉬운 것

- **동시 배포 부하 검증 미비**
  - 플랫폼 계정 1개 + 사용자 계정 N개 구조에서, 실제 다수 사용자 동시 배포 시 Ephemeral ECS Task 동시 실행 제어·상태 격리에 대한 부하 검증은 수행하지 못했다.

- **Terraform State 롤백 미자동화**
  - `autoops-terraform-state` S3 버킷에 HCL을 프로젝트별로 저장하나, 배포 실패 후 State 롤백·정리 절차가 자동화되어 있지 않다.

- **MirrorOps 매핑 커버리지**
  - Security Group → `google_compute_firewall`, ALB → `google_compute_backend_service`, ECS → `google_cloud_run_service` 세 항목은 Bedrock 보완(`review` 등급)으로 처리하며 완전 자동화에 도달하지 못했다.

---

### 🔁 Try — 다음엔 이렇게

- **Terraform State 자동 롤백**
  - 배포 실패 시 `terraform destroy` 또는 이전 State로 복원하는 자동화 핸들러를 Ephemeral Task 종료 훅에 추가한다.

- **MirrorOps 룰 커버리지 확장**
  - Security Group ingress/egress 패턴을 룰 엔진에 추가하여 Bedrock 의존도를 줄이고 `auto` 등급 비율을 높인다.

- **E2E 테스트 자동화**
  - pytest 기반으로 자연어 입력 → 배포 완료 → DR Package `ready` → Drift 알림까지의 핵심 시나리오를 자동화 테스트로 구성한다.

- **동시 배포 부하 검증**
  - 복수 사용자 동시 배포 시나리오를 시뮬레이션하여 ECS Task 할당량·SQS 처리 지연·DB 커넥션 풀 한계를 측정하고 설계에 반영한다.

---

## 향후 비전

AutoOps가 현재 해결한 문제는 **단일 3-Tier 인프라의 배포·DR·감시 자동화**다. 기획 단계에서 정의한 한계와 Phase 2 로드맵은 다음과 같다.

### 현재 한계 (기획참조문서 기준)

| 항목 | 한계 |
|------|------|
| 지원 리소스 범위 | AWS 21개 리소스로 제한. 복잡한 엔터프라이즈 아키텍처 전부 커버 불가 |
| 커스터마이징 자유도 | 수동 Terraform보다 세밀한 설정 제어 어려움 |
| Drift 자동 복구 | 자동 롤백 없음 — Slack 알림 후 관리자 직접 조치 |
| 온보딩 Scan-Only 한계 | Terraform State 없는 기존 인프라는 Drift 감지만 가능, 자동 복구 불가 |
| RPO | 스냅샷 동기화 시점 기준 예상 RPO 3분 — 실시간 CDC 미적용 |

### 확장 방향

- **RPO 단축 — CDC 기반 실시간 DB 동기화**
  현재 MirrorOps DR Package는 RDS 스냅샷 Export 방식으로 예상 RPO 3분이다. 향후 CDC(Change Data Capture) 기반 실시간 복제를 도입하면 RPO를 0초에 가깝게 단축할 수 있다.

- **CraftOps 리소스 범위 확장**
  현재 AWS 21개 리소스(3-Tier 망분리 아키텍처 기준)를 지원한다. Lambda, ElastiCache, SQS 등을 DAG에 추가하면 더 복잡한 엔터프라이즈 아키텍처도 자동화 범위 안으로 가져올 수 있다.

- **CoreOps Drift 자동 치유**
  현재 CRITICAL Drift 감지 시 Slack 알림 후 관리자가 직접 조치한다. 향후 Remediation Playbook을 자동 실행하는 방향으로 발전시키면, SecurityGroup 규칙 복원 등의 조치를 사람의 개입 없이 처리할 수 있다.

---

### 🔗 바로가기

| [🏠 Home](Home) | [📈 Scenario & Testing ←](Scenario-and-Testing) |
| :--- | :--- |
