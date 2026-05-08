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

**시간**: 16:00 ~ 17:00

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

## 피드백
 
🚧 작성 예정
 