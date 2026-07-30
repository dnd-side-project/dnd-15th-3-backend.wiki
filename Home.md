# dnd-15th-3-backend Wiki

DND 15기 3조 백엔드 팀의 개발 문서입니다.

## 📖 문서 목록

| 문서 | 설명 |
| --- | --- |
| [[Git Flow]] | 브랜치 전략과 PR / 머지 규칙 |
| [[Commit Convention]] | 커밋 메시지 작성 규칙 |
| [[Code Convention]] | 코드 스타일 및 네이밍 규칙 |
| [[Folder Structure]] | NestJS 폴더 구조와 모듈 설계 규칙 |
| [[Environment Variables]] | 환경 변수 설정과 zod 검증, mise 역할 분리 |
| [[Deployment]] | OCI k3s + ArgoCD GitOps 배포와 환경별 운영 규칙 |
| [[Storage API]] | OCI Object Storage pre-signed URL 사용법 |

## 🚀 Quick Start

```bash
# 최초 환경 세팅 (mise 기준)
mise run setup

# 로컬 DB / Redis 시작
pnpm db:start
pnpm redis:start

# 개발 서버 실행
pnpm start:dev
```
