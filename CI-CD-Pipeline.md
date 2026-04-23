# 🚀 CI/CD Pipeline
 
---
 
## 파이프라인 흐름
 
🚧 작성 예정
 
---
 
## GitHub Actions
 
🚧 작성 예정
 
---
 
## Docker 플랫폼 주의사항
 
> ECS Fargate와 Ephemeral Terraform Runner는 `linux/amd64` 실행
> Mac (Apple Silicon) 기본 빌드는 `linux/arm64` → ECS 실행 불가
 
```bash
# 빌드 시 반드시 플랫폼 명시
docker buildx build --platform linux/amd64 -t {image}:{tag} .
```
 
```yaml
# docker-compose.yml
services:
  backend:
    platform: linux/amd64
```
 
---
 
## 배포 흐름
 
🚧 작성 예정