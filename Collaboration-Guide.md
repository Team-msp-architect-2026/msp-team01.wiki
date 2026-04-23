# 🤝 Collaboration Guide
 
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
 
🚧 상세 설치 명령어 작성 예정
 
---
 
## Git 협업 규칙
 
### 브랜치 전략
 
🚧 작성 예정
 
### PR 규칙
 
🚧 작성 예정
 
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
 
🚧 .env.example 내용 작성 예정
 
---
 
## .gitattributes (줄바꿈 통일)
 
> Mac ↔ WSL2 협업 시 줄바꿈 충돌 방지 — LF 고정
 
```gitattributes
* text=auto eol=lf
*.sh text eol=lf
*.py text eol=lf
*.tf text eol=lf
```