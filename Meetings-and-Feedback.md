# 📝 Meetings & Feedback
 
---
 
## 회의록

### 2026-05-04 회의

**시간**: 11:00 ~ 11:40  

**참석**: 김영찬, 김태승  

**안건**:
- AutoOps Frontend 작업 완료 후 결과물 리뷰 및 개선사항 도출

**논의 내용**:

**🔍 발견된 문제점**

| # | 항목 | 내용 |
|---|------|------|
| 1 | 회원가입 페이지 부재 | 현재 로그인 화면만 존재, 회원가입 플로우 미구현 |
| 2 | 선택 완료 후 요약 페이지 | 6단계 위저드 완료 후 선택 항목 요약 화면 필요 |
| 3 | CIDR 수정 | CIDR 입력값 관련 수정 필요 |
| 4 | IP 입력 유효성 검사 | 잘못된 IP 입력 시 빨간색 강조 + 올바른 IP 대역 안내 문구 필요 |
| 5 | UI 디자인 개선 | 전반적인 UI 개선 필요 |

**🗣️ UI 디자인 수정 시점 논의**
- **안 1**: 각 프론트엔드 Epic에서 디자인 수정 작업 병행
- **안 2**: Epic 8 완료 후 모든 기능 구현이 끝난 시점에 일괄 수정
- **결론**(팀장): Epic 8부터 기능 구현 과정을 기록하면서 진행해야 하므로, 각 프론트엔드 Epic에 디자인 수정 작업을 추가하는 방향으로 결정

**액션 아이템**:
| 담당 | 항목 | 기한 |
|------|------|------|
| 김영찬 | 회원가입 페이지 구현 | Epic 6 내 |
| 김영찬 | 위저드 완료 후 요약 페이지 구현 | Epic 6 내 |
| 김영찬 | CIDR 입력값 수정 | Epic 6 내 |
| 김영찬 | IP 유효성 검사 + 안내 문구 추가 | Epic 6 내 |
| 김영찬, 김태승 | UI 디자인 수정 | 각 프론트엔드 Epic 내 |
 
---
 
### 2026-05-07 회의

**시간**: 09:00 ~ 10:00

**참석**: 김영찬, 김태승

**안건**:
- Epic 8 §6 프론트엔드 배포 방식 검토 및 전환 결정

**논의 내용**:

**🔍 문제 상황**

| # | 항목 | 내용 |
|---|------|------|
| 1 | Next.js 16.2.4 + Turbopack 빌드 실패 | `output: 'export'` + dynamic route + `'use client'` 조합에서 빌드 불가 |
| 2 | `generateStaticParams` 인식 불가 | Turbopack이 서버 컴포넌트 래퍼의 `generateStaticParams`를 인식 못 하는 버그 |
| 3 | `layout.tsx` cascade 미작동 | layout의 `generateStaticParams`가 child page에 전파되지 않음 |
| 4 | Turbopack 비활성화 불가 | `--no-turbopack` 옵션 없음, `TURBOPACK=0` 환경변수 미작동 |

**🗣️ 배포 방식 전환 논의**

- **현재 방식 (S3 + CloudFront Static Export)**
  - `output: 'export'` 로 정적 파일 생성 후 S3 업로드
  - Next.js 16.2.4 + Turbopack 버그로 인해 dynamic route 빌드 불가
  - 서버 컴포넌트 래퍼 분리, layout 분리, dynamicParams 설정 등 다양한 시도 모두 실패

- **대안 (ECS Fargate + CloudFront)**
  - `output: 'standalone'` 으로 Next.js 서버 빌드
  - Dockerfile 작성 후 ECR 이미지 빌드 → ECS Fargate 배포
  - CloudFront → 프론트엔드 ALB → ECS (Next.js :3000) 구조
  - Dynamic route 제약 없음, 빌드 안정적

- **결론**: ECS Fargate + CloudFront 방식으로 전환

**🏗️ 전환 후 아키텍처**

```
변경 전
브라우저 → CloudFront → S3 (정적 파일)

변경 후
브라우저 → CloudFront → 프론트엔드 ALB → ECS Fargate (Next.js :3000)
                       백엔드 API    → 백엔드 ALB    → ECS Fargate (FastAPI :8000)
```

**액션 아이템**:

| 담당 | 항목 | 기한 |
|------|------|------|
| 김태승 | `next.config.ts` `output: 'standalone'` 변경 | 즉시 |
| 김태승 | `frontend/Dockerfile` 작성 | 즉시 |
| 김태승 | `autoops-frontend` ECR 레포 생성 + 이미지 빌드/푸시 | Epic 8 §6 내 |
| 김태승 | 프론트엔드 ECS Task Definition + Service 생성 | Epic 8 §6 내 |
| 김태승 | 프론트엔드 전용 ALB 생성 | Epic 8 §6 내 |
| 김태승 | CloudFront 오리진 S3 → 프론트엔드 ALB로 변경 | Epic 8 §6 내 |
| 김태승 | Epic 8 MD §6 전면 수정 (S3 → ECS 방식 반영) | Epic 8 §6 내 |
| 김영찬, 김태승 | `infra/stop.sh` / `infra/start.sh` 프론트엔드 ECS 라인 추가 | Epic 8 §6 내 |

---

### 2026-05-26 회의
**시간**: 09:00 ~ 11:00
**참석**: 김영찬, 김태승
**안건**:
- 운영 코어 기능 정의서 초안 검토 및 방향 확정
- 5/19 멘토링 피드백 반영 방안 논의

**논의 내용**:

**🔍 운영 코어 기능 목록 확정**

| # | 기능 | 우선순위 | 결정 내용 |
|---|------|---------|---------|
| 0 | 기존 인프라 온보딩 | 🔴 Must | Scan-Only 방식으로 확정 |
| 1 | Configuration Drift 감지 + 롤백 | 🔴 Must | EventBridge 이벤트 기반으로 확정 |
| 2 | Audit Log (3-레이어) | 🔴 Must | Python 규칙 기반 + Bedrock fallback |
| 3 | 리소스 그룹 모니터링 대시보드 | 🟡 Should | Phase 3 진행 |
| 4 | Prometheus + Grafana 헬스 모니터링 | 🟡 Should | Phase 3 진행 |
| 5 | 아키텍처 다이어그램 자동 생성 | 🟡 Should | Bedrock으로 확정 |

**🗣️ 주요 설계 결정사항**

**① 온보딩 방식 — Scan-Only 채택 (terraform import 채택 X)**
- terraform import를 사용하면 HCL 파일도 별도 생성해야 하며, 리소스 간 참조 관계 해석, 타입별 import 식별자 차이 등 복잡도가 너무 높음
- Scan-Only: AWS Config + boto3로 현재 상태를 읽어 `resource_baselines` 테이블에 저장하는 방식
- 기존 콘솔 배포 리소스도 동일하게 감지 가능 (생성 방법과 무관)
- CraftOps 프로젝트: Terraform State 존재 → 자동 롤백 가능
- 온보딩 프로젝트: Terraform State 없음 → Drift 변경 내용 Slack 알림만

**② Drift 감지 방식 — EventBridge 이벤트 기반 (폴링 제거)**
- 폴링 방식(30분)은 비용 발생 + 딜레이 문제
- AWS Config 변경 감지 → EventBridge 즉시 이벤트 발행 → SQS → FastAPI Worker
- 실제 감지 딜레이: 변경 후 최대 10분 이내
- MirrorOps 기존 SQS 큐와 혼용 불가 → `autoops-drift-events` 큐 별도 신규 생성 결정

**③ Drift 실시간 대시보드 알림 — 기존 WebSocket 재활용**
- 신규 WebSocket 채널 추가 없이 기존 `/ws/events/{project_id}`에 `drift_detected` 이벤트 타입 추가
- 대시보드 폴링 방식 사용하지 않음

**⑤ 다이어그램 생성 AI — Bedrock 채택**
- 기존 `bedrock_client.py` (MirrorOps)에 메서드 추가하는 방식으로 재활용

**⑥ Audit Log 생성 방식 확정**
- 레이어 1, 3: Python 템플릿 기반 (AI 불필요)
- 레이어 2 (CloudTrail 변경 이력): Python 규칙 기반 + 미지원 이벤트만 Bedrock fallback
- Slack remediation 명령어 가이드 제거 → 변경 내용 알림만 전송

**🔍 문서 검토 중 발견된 수정 필요 항목**

| # | 항목 | 문제 | 결정 |
|---|------|------|------|
| 1 | Grafana iframe 보안 | `allow_embedding = true` + 익명 접근 허용 시 외부 노출 위험 | ALB SG를 백엔드 ECS Task SG에서만 허용하도록 명시 |
| 2 | Drift Worker SQS 큐 | MirrorOps 기존 큐 혼용 시 이벤트 충돌 | `autoops-drift-events` 신규 생성으로 명시 |
| 3 | Audit Log `user_id` 컬럼 | `actor VARCHAR`만으로는 `users` 테이블 JOIN 불가 | `user_id UUID REFERENCES users` nullable 컬럼 추가 |
| 4 | WebSocket Drift 처리 방식 | 대시보드 실시간 표시 방법 미정 | 기존 채널에 `drift_detected` 이벤트 타입 추가 |
| 5 | Phase 1 FE 범위 | 기존 파일 수정 범위 불명확 | 신규 페이지 파일명 명시, dashboard는 최소 수정 |

**🗣️ 경쟁 솔루션 비교 분석 논의**

- Terraform Cloud Drift 감지 한계: State에 등록된 리소스만 감지 가능, Standard 플랜($0.47/리소스/월) 이상 필요
- Datadog은 단순 메트릭 도구가 아님. Cloud Security Management(CSPM) 모듈로 설정 오류 감지 + CloudTrail Audit Log 기능 보유. 단 감지 후 자동 롤백 불가
- WhaTap, Moncat: 서버 성능 메트릭 + 가용성 모니터링 중심. 인프라 설정 변경 감지 기능 없음
- AutoOps 차별점: 감지 → Slack 승인 → terraform apply 자동 롤백까지 하나의 파이프라인. 인프라 배포(CraftOps) + DR 자동화(MirrorOps) + 운영 거버넌스를 단일 플랫폼에서 처리

**액션 아이템**:

| 항목 | 기한 |
|------|------|
| 운영 코어 기능 정의서 최종본 완성 | 5/26 내 |
| 5/19 멘토링 피드백 문서 작성 | 5/26 내 |
| AWS 인프라 설정 (EventBridge Rule, `autoops-drift-events` SQS 큐 신규 생성) | Phase 1 착수 전 |
| `runner.py` — `spawn_task(mode="rollback")` 추가 | Phase 1 내 |
| `detector.py` — `scan_all()` 메서드 추가 | Phase 1 내 |

---

## 피드백

**일시**: 2026-05-13  

**멘토**: 메가존 트레이너분들

**🗣️ 주요 피드백 및 대응 방향**

#### 1. 🎯 서비스 포지셔닝: 타깃 고객 정의
- **피드백**: "고객이 여러 가지로 나뉠 것이다. 재해복구(DR)는 신규 고객에게 오버엔지니어링일 수 있다."
- **대응 (확정 타깃)**: **"규제 대상 금융/핀테크 신규 사업자"** (전자금융업 등록 기업 등)
  - 인프라 전담 인력이 부족하나, 금융보안원 '출구전략' 의무 및 향후 'EU DORA' 대응을 위해 멀티클라우드 DR 구축이 **법적 의무**인 기업.
  - **핵심 메시지**: "법적 요건을 충족하는 멀티클라우드 DR 환경을 빠르고 저렴하게 구축"

#### 2. 🛠️ 기술적 타당성: AI 필요성, 보안, 그리고 아키텍처
- **피드백**: "AI가 임의로 배포하는 보안 문제? AWS 자체 DR로 충분하지 않나? 초기 스타트업에 16개 리소스 기반 3-Tier는 오버엔지니어링 아닌가?"
- **대응**:
  | 항목 | AutoOps의 방어 논리 (차별점) |
  |---|---|
  | **AI의 역할 한정** | AI는 HCL 초안만 생성. 정확성은 Terraform CLI, tfsec, checkov 등 **공식 도구의 4단계 Validation Loop**가 보증. |
  | **구조적 의존성 검증** | 단순 코드 생성을 넘어, **DAG 엔진**을 통해 16개 리소스 간 선행 관계를 파악하여 배포 순서 보장. |
  | **Human-in-the-loop** | AI가 배포를 강제하지 않음. 비용 및 보안(CRITICAL) 검증 후 **사람이 명시적으로 승인해야만 배포 진행**. |
  | **AWS DR의 한계** | AWS 전역(Control Plane) 장애 시 Cross-Region DR 무력화. **완전히 분리된 GCP 환경으로의 DR**만이 규제(출구전략)를 완벽히 충족. |
  | **3-Tier 강제 (16개 리소스)** | 핀테크 도메인에서 망분리는 필수 요건. 단일 서버를 배제하고 **보안 심사(Compliance), Multi-AZ 내결함성, 피해 반경 최소화**를 보장하는 엔터프라이즈급 템플릿 제공. |

#### 3. 📈 기존 시스템 대비 장점 (파이프라인 효율화)
- **피드백**: "기존 수동 IaC 방식 대비 무엇이 좋아졌는지 명확히 해야 함."
- **대응**:
  - **단일 자동화 파이프라인**: 수작업으로 진행되던 코드 작성 → 의존성 파악 → 검증(보안/비용) → 플랜 확인 → 배포 → DR 환경 구성을 한 번에 자동 처리.
  - **DR 비용 효율성**: DR 인프라를 상시 가동하지 않고, 페일오버(장애 발생) 시에만 리소스를 활성화하는 **DR Package 방식**을 채택하여 평시 스토리지 비용만 발생.

#### 4. 🎨 UX 개선 방향
- **피드백**: "인프라 전문 용어 노출을 최소화하고, 관리자가 개입하는 단계를 명확히 해야 함."
- **대응**:
  - **메시지 전환**: "원클릭 배포" → "AI가 설계하고, 4단계가 검증하고, 사람이 결정한다"
  - **용어 순화**: 전문 용어 앞에 직관적인 설명 추가 (예: `내부 네트워크 주소 범위 (VPC CIDR)`)
  - **관리자 검토 강화**: 배포 후 16개 리소스 생성 요약 화면 제공 및 DR 매핑 시 AI 판단 보류(`review`) 항목에 대한 관리자 명시적 승인 단계 추가.

**✅ 액션 아이템**

| 카테고리 | 항목 | 기한 |
|---|---|---|
| 포지셔닝 | 타깃 고객을 "전자금융업 등록 핀테크 스타트업"으로 모든 문서 통일 | 즉시 |
| 포지셔닝 | "Fortune사 시나리오"를 공통 기준 시나리오로 채택 | 즉시 |
| UX 개선 | 위저드 및 대시보드 내 인프라 전문 용어 설명 추가/병기 | Epic 9 내 |
| UX 개선 | "AI 설계 → 4단계 자동 검증 → 사람 승인" 구조로 UI 카피 전면 수정 | Epic 9 내 |
| UX 개선 | DR 매핑 `review` 항목 관리자 승인 버튼 구현 여부 확인 및 추가 | Epic 9 내 |
| 기능 실측 | 기존 방식 대비 배포 시간 및 DR 비용 절감 비율 실측 | Epic 10 |
| 문서화 | README를 단순 기능 나열이 아닌 '스토리(문제 해결) 기반'으로 재작성 | Epic 11 |

**🔗 핵심 논거: 참고 기사 및 자료**

- **단일 클라우드 종속 리스크 (Vendor Lock-in Risk)**
  1. [아마존, 대규모 서비스 장애로 전 세계 영향..."소수 기업 의존은 문제"](https://www.aitimes.com/news/articleView.html?idxno=203308)
     - 내용: 글로벌 클라우드 기업에 전적으로 의존할 때 발생하는 치명적 위험성 및 단일 장애점(SPOF) 경고.
  2. [아마존 AWS, 버지니아 북부 데이터센터 과열로 서비스 장애](https://www.news1.kr/world/usa-canada/6160591)
     - 내용: 특정 핵심 리전 장애가 단일 클라우드 내 타 리전 및 글로벌 서비스에 연쇄적 영향을 미침을 증명.
  3. [계속 울리는 경고음…이번엔 AWS 오류에 전 세계 ‘먹통’](https://www.segye.com/newsView/20251021518850)
     - 내용: 클라우드 장애 반복 사태를 통한 인프라 근본적 이중화(멀티클라우드) 설계의 필요성 대두.

- **국내외 컴플라이언스 및 규제 요건**
  1. [금융 클라우드 가이드 개정, '금융사 책임 강화' - 출구전략 의무화](https://m.etnews.com/20250617000081)
     - 내용: 클라우드 '출구전략'과 업무연속성 확보 계획이 기업 이사회 승인 수준의 법적 제도로 격상됨.
  2. [금융위원회 보도자료: 전자금융감독규정 개정안](https://www.fsc.go.kr/no010101/78962)
     - 내용: 클라우드 '집중화 리스크'를 지적하며, 특정 벤더 종속에 대비한 비상대응계획(DR) 수립을 국가 차원에서 강조.
  3. [EU DORA - 디지털 운영 복원력 법안 (Google Cloud 공식 가이드)](https://cloud.google.com/security/compliance/dora?hl=ko)
     - 내용: DORA 법안이 요구하는 ICT 제3자 리스크 집중화 방지 및 운영 복원력 확보에 대한 글로벌 규제 기준 설명.
  4. [DORA 복원력 법에 따른 데이터 보안 규정 준수 (Thales 레포트)](https://cpl.thalesgroup.com/ko/compliance/emea/data-security-compliance-dora-resilience-act)
     - 내용: 특정 제공업체 과잉 의존 시 발생하는 리스크 통제 실패 문제와 규정 위반 시 부과되는 막대한 과태료 등 컴플라이언스 분석.

---

**일시**: 2026-05-19

**멘토**: 메가존 트레이너분들

**🗣️ 주요 피드백 및 대응 방향**

#### 1. 🛡️ 보안 스캔 기능의 차별성
- **피드백**: "파이프라인에 포함된 tfsec + checkov 보안 스캔 기능이 타 서비스 대비 확실한 장점인지 입증이 필요하다. Terraform Cloud 등에도 보안 스캔 및 비용 예측 자동화 기능이 존재한다."
- **대응**:
  - 보안 스캔 단독을 차별점으로 주장하지 않음. **Validation Loop 4단계 파이프라인 전체**를 차별점으로 재포지셔닝.
  - AI(Gemini)는 속도를 높이는 역할에 그치고, 정확성은 공식 도구 4개가 교차 검증.
  - 배포 전 Validation Loop + 배포 후 **Drift 감지 + Audit Log**로 보안 커버리지를 운영 전반으로 확장.

  | 단계 | 도구 | 역할 |
  |------|------|------|
  | ① | terraform validate | 문법·의존성 오류 자동 검증. Self-Correction 최대 3회 |
  | ② | tfsec + checkov | CIS Benchmark 기반 이중 보안 스캔. CRITICAL 시 배포 차단 |
  | ③ | Infracost | AWS 공식 요금 기반 월 예상 비용 표시 |
  | ④ | terraform plan | 생성될 리소스 전체 사전 확인 |

#### 2. 🎯 타깃 고객(핀테크) 핏 검증
- **피드백**: "핀테크 스타트업이라는 타깃 설정 시, 이들이 겪는 실제 인프라 운영 환경과 AutoOps의 효용성이 일치하는지 의문이다. 핀테크 기업은 전문 인프라 엔지니어를 보유하고 있을 가능성이 크고, RPO는 제로 타임이어야 한다."
- **대응**:
  - 타깃을 **핀테크 규제 타깃 → AWS 기반 B2B 스타트업**으로 완전 재정의.
  - 두 층위 구조로 전체 기능을 자연스럽게 커버.

  | 층위 | 대상 | 규모 | 핵심 니즈 | 활용 기능 |
  |------|------|------|---------|---------|
  | 1층 | 인프라 전담 없는 초기 스타트업 | 3~10명 | 배포 자동화 + DR | CraftOps + MirrorOps + 운영 코어 |
  | 2층 | 거버넌스 부재 성장 스타트업 | 15~50명 | 변경 감지 + 감사 | 운영 코어 중심 |

  - RPO: "허황된 실시간 동기화보다 확실한 인프라 재건(RTO 15분)"으로 명시. 실시간 CDC 기반 RPO 최소화는 v3 로드맵으로 분리.
  - 핵심 시나리오를 **Lumos사 1막(초기) → 2막(성장)**으로 구성.

#### 3. ⚖️ 경쟁 솔루션 비교
- **피드백**: "기업들이 실제 현업에서 많이 사용하는 Terraform Cloud, Terraform Enterprise와 AutoOps 간의 비교 분석 결과가 필요하다."
- **대응**: 실제 요금 및 기능 데이터 기반으로 두 카테고리를 분리하여 비교.

  **Terraform Cloud vs AutoOps**

  | 항목 | Terraform Cloud | AutoOps |
  |------|----------------|---------|
  | Drift 감지 대상 | Terraform State 등록 리소스만 | AWS Config 기반 전체 리소스 |
  | 콘솔 직접 생성 리소스 감지 | ❌ | ✅ |
  | Drift 자동 롤백 | ❌ 수동 조치 | ✅ CRITICAL 시 Slack 승인 → terraform apply |
  | 기존 인프라 온보딩 | terraform import 수동 | Scan-Only 즉시 편입 |
  | 자연어 인프라 배포 | ❌ HCL 직접 작성 | ✅ 자연어 → HCL 자동 생성 |
  | 멀티클라우드 DR 자동화 | ❌ | ✅ MirrorOps |
  | 가격 (Drift 포함) | $0.47/리소스/월 이상 | 자체 운영 |

  **모니터링·APM 도구 vs AutoOps**

  Datadog은 Cloud Security Management(CSPM) 모듈을 통해 설정 오류 감지와 CloudTrail Audit Log 기능을 보유하고 있어 일부 영역이 겹친다. 단, 감지 후 자동 롤백은 불가하며 인프라 배포·DR 기능이 없다.

  | 항목 | Datadog CSM | WhaTap | Moncat | AutoOps |
  |------|------------|--------|--------|---------|
  | 메트릭 모니터링 | ✅ | ✅ | ✅ | △ Phase 3 |
  | 설정 오류 감지 (CSPM) | ✅ 별도 과금 | ❌ | ❌ | ✅ |
  | Audit Log | ✅ CloudTrail 연동 | ❌ | ❌ | ✅ 가공 형태 |
  | Drift 자동 롤백 | ❌ 알림만 | ❌ | ❌ | ✅ |
  | 인프라 자동 배포 | ❌ | ❌ | ❌ | ✅ CraftOps |
  | 멀티클라우드 DR | ❌ | ❌ | ❌ | ✅ MirrorOps |
  | 가격 | $15/호스트/월 + CSM 별도 | $20/월~ | - | 자체 운영 |

#### 4. 🔒 시스템 안정성 및 감사(Audit) 기능 강화
- **피드백**: "너무 자동화 기능 자체에만 매몰되지 말고, 보안 처리·감사 로그·운영의 편의성 등 엔터프라이즈급 관리 기능이 어떻게 구성되어 있는지 보여줘야 한다. Validation 차단 시 어떤 문제로 차단되었는지 정확한 사유와 기록이 남는 것이 중요하다."
- **대응**: **운영 코어 기능 정의서** 전체가 이 이슈에 대한 직접 대응.

  **① Configuration Drift 감지 + 자동 롤백**
  - AWS Config 변경 감지 → EventBridge 이벤트 발행 (최대 10분 이내) → SQS → FastAPI Worker → Baseline 비교 → 심각도 분류
  - CraftOps 배포 프로젝트: CRITICAL 거부 → terraform apply 자동 롤백
  - 온보딩 프로젝트: 변경 내용 Slack 알림만

  **② Audit Log — 3-레이어 구조**
  - 레이어 1: AutoOps 플랫폼 행위 (배포, 온보딩, 페일오버, Drift 승인/거부)
  - 레이어 2: 고객 AWS 계정 변경 이력 (CloudTrail → 사람이 읽을 수 있는 형태로 가공)
  - 레이어 3: Validation 차단 이력 (tfsec/checkov CRITICAL 차단 사유 전체 기록)

#### 5. 🗺️ 향후 로드맵(v2, v3) 구체화
- **피드백**: "현재의 AutoOps를 넘어, v2 또는 v3 버전에서는 구체적으로 어떤 기능들이 추가될 것인지 방향성이 제시되어야 한다."
- **대응**: 운영 코어 기능 정의서를 v2 로드맵으로 구체화.

  ```
  v1 (완료, Epic 1~9)
    CraftOps — 자연어 → AWS 16개 리소스 자동 배포
    MirrorOps — 배포 완료 즉시 GCP DR Package 자동 생성

  v2 (진행 중, 운영 코어)
    Phase 1:   기존 인프라 온보딩 + Drift 감지 + 자동 롤백
    Phase 2:   Audit Log 3-레이어
    Phase 3: 리소스 그룹 모니터링 대시보드 + Prometheus + Grafana
    Phase 4: 아키텍처 다이어그램 자동 생성 (Bedrock + mermaid.js)

  v3 (예정)
    실시간 CDC 기반 RPO 최소화
  ```

**✅ 액션 아이템**

| 카테고리 | 항목 | 기한 |
|---------|------|------|
| 포지셔닝 | 타깃을 B2B 스타트업 2-레이어로 기획서 전면 수정 | 즉시 |
| 포지셔닝 | Lumos사 1막→2막 시나리오로 기획서 통일 | 즉시 |
| 경쟁 분석 | Terraform Cloud 실제 요금·기능 기반 비교표 작성 | 즉시 |
| 경쟁 분석 | Datadog CSPM 포함 모니터링 도구 비교표 작성 | 즉시 |
| 기능 정의 | 운영 코어 기능 정의서 작성 (Drift 감지, Audit Log, 모니터링) | 5/26 내 |
| 로드맵 | v1 → v2(Phase 1~4) → v3 로드맵 기획서 반영 | 5/26 내 |

**🔗 핵심 논거: 참고 자료**

- **Terraform Cloud 요금 및 기능**
  1. [HCP Terraform 가격 정책 (env0, 2026)](https://www.env0.com/blog/terraform-cloud)
     - 내용: Free → Essentials($0.10) → Standard($0.47) → Premium($0.99) 티어별 기능 비교. Drift 감지는 Standard 이상 필요.
  2. [Terraform Cloud Drift 감지 한계 (DistantJob, 2025)](https://distantjob.com/blog/terraform-drift-detection/)
     - 내용: Terraform Cloud의 Drift 감지는 State 파일에 등록된 리소스만 대상. 콘솔에서 직접 생성한 리소스는 감지 불가.
  3. [Terraform Cloud Drift 감지 플랜 요구사항 (Spacelift, 2026)](https://spacelift.io/blog/terraform-cloud-drift-detection)
     - 내용: Drift 감지 활성화를 위해 Standard 플랜 이상 필요. 감지 방식은 terraform plan 주기적 실행.

- **모니터링·APM 도구**
  1. [Datadog 공식 가격 (datadoghq.com)](https://www.datadoghq.com/pricing/)
     - 내용: APM 단독 $36/호스트/월. CSM(CSPM 포함)은 별도 과금.
  2. [WhaTap (Yahoo Finance, 2025)](https://finance.yahoo.com/news/whatap-named-representative-vendor-2025-000000689.html)
     - 내용: 서버·Kubernetes·네트워크 성능 모니터링.
  3. [Moncat Cloud 공식](http://www.youhost.co.kr/main/cloud.php)
     - 내용: 웹사이트 품질 + 시스템 장애감지 모니터링. 250개 이상 웹사이트, 1,700대 이상 서버 운영.

---

**일시**: 2026-05-27

**멘토**: 메가존 트레이너분들

**🗣️ 주요 피드백 및 대응 방향**

#### 1. 📋 요구조건 식별서 수정

- **피드백**: "요구조건 식별서는 고객의 요구에 맞춰서 작성해야 한다. 우리 시나리오(Lumos사)를 가정해서 고객 관점으로 작성하면 된다. 비고란에 AWS, 오픈소스 등 사용한 서비스를 명시하면 좋고, 본문 내용에는 서비스명을 너무 많이 넣지 않도록 한다."
- **대응 방향**:
  - 현재 개발자 관점으로 작성된 요구조건 식별서를 고객(Lumos사) 관점으로 전면 재작성
  - 비고란에 사용 서비스(AWS 서비스명, 오픈소스 툴 등) 명시
  - 본문에서 서비스명 최소화

---

#### 2. 🔧 기술 의사결정 문서화

- **피드백**: "AutoOps를 구현하면서 비슷한 기능의 서비스들이 있었을 텐데, 왜 그걸 선택했는지 문서화해두면 좋겠다. 예를 들어 MySQL vs PostgreSQL 중 PostgreSQL 선정 이유처럼, 각 기술 선택의 근거가 남아 있어야 한다."
- **검토 기준으로 언급된 항목**:
  - 운영 안정성
  - 보안
  - 백업
  - 데이터 처리
  - 로그
  - 정책 및 라이선스
  - 비용
  - 오픈소스 업데이트 및 유지보수 현황
  - 알려진 이슈 유무
- **범위 안내**:
  - 현재 위키에 작성된 수준은 적절함
  - 내부 문서(위키 등)에는 모두 기록해두는 것을 권장
- **대응 방향**:
  - 주요 기술 스택 선정 이유를 기술 의사결정 문서로 정리하여 위키에 추가

---

#### 3. 🧪 데모 테스트

- **피드백**: "데모 테스트를 자주 해보는 게 좋다. 아키텍처 완성하자마자 올려두면 좋겠다."
- **대응 방향**:
  - 아키텍처 완성 시점부터 즉시 배포하여 지속적으로 검증
  - 주기적인 데모 테스트 진행

---

#### 4. 🔐 SaaS 여부 명확화 및 개인정보 관리

- **피드백**: "SaaS인지 아닌지 명확하게 구분 짓고 문서에 명시하는 게 좋다. 고객의 정보(AWS 계정 정보, 인프라 구성 등)가 플랫폼에 유입되는 형태이다 보니, 개인정보 관리에 대한 부분이 강화되어야 한다."
- **대응 방향**:
  - AutoOps의 SaaS 여부 정의 및 문서 전반에 명시
  - 고객 데이터 수집·저장·접근 관련 개인정보 처리 방침 수립

---

**✅ 액션 아이템**

| 카테고리 | 항목 |
|---------|------|
| 문서 | 요구조건 식별서 고객(Lumos사) 관점으로 전면 재작성, 비고란 서비스 추가 |
| 문서 | 기술 의사결정 문서 작성 (주요 기술 스택 선정 이유 위키 정리) |
| 테스트 | 아키텍처 완성 시점부터 즉시 배포 및 주기적 데모 테스트 진행 |
| 문서 | AutoOps SaaS 여부 정의 및 문서 전반 명시 |
| 보안 | 고객 데이터 관련 개인정보 처리 방침 수립 |