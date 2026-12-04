# Conventions

## 공통
- 커밋: `feat|fix|refactor|test|docs|chore: 요약` (한 커밋 = 한 의도)
- 브랜치: `main` + `feat/기능명`, PR로 병합 (혼자여도 PR 설명에 무엇/왜 기록)
- 비밀값은 `.env`, 커밋은 `.env.example`만

## Backend
- Controller → Service → Repository. Controller에 로직 금지.
- Entity를 API 응답으로 직접 반환하지 않고 DTO(record) 사용.
- DB 스키마 변경은 Flyway 마이그레이션으로만 (`ddl-auto=validate`).
- 예외는 GlobalExceptionHandler에서 공통 JSON 형식으로.
- 새 Service 메서드에는 테스트 1개 이상.

## Frontend
- 서버 컴포넌트 기본, 상호작용 필요할 때만 `"use client"`.
- API 호출은 `lib/api.ts` 한 곳에서. 응답 타입 정의.
- 백엔드 주소는 환경변수(`API_BASE_URL`).
