# Tasks

> 하나 끝나면 체크하고, 배운 것/막힌 것은 LEARNING.md·TROUBLESHOOTING.md에 기록.

## M0 준비
- [x] Postman으로 API XML 응답 확인
- [x] git init, GitHub 저장소, .gitignore, .env.example
- [x] 버전 확정 (ARCHITECTURE.md 표)
- [x] docker-compose로 로컬 PostgreSQL 실행

## M1 백엔드 수집
- [x] Spring Boot 프로젝트 생성 (start.spring.io)
- [ ] DaejeonApiClient: XML 1페이지 호출 → DTO 변환 (+단위 테스트)
- [ ] animal 테이블 Flyway 마이그레이션
- [ ] 전체 페이지 동기화 + animalSeq 기준 upsert
- [ ] 스케줄러 등록, 실패 시 로그

## M2 백엔드 조회 API
- [ ] 목록 API (페이지네이션, 필터)
- [ ] 상세 API, 404 처리
- [ ] 통합 테스트 (Testcontainers)

## M3 프론트엔드
- [ ] Next.js 생성, 목록 페이지
- [ ] 필터/페이지네이션 (URL 쿼리 유지)
- [ ] 상세 페이지, 로딩/에러 화면

## M4 배포
- [ ] Dockerfile (backend, frontend)
- [ ] RDS + EC2 배포, 도메인/HTTPS
- [ ] README (아키텍처 그림, 실행법, 트러블슈팅 요약)

## M5 확장 (PRD v2에서 선택)
