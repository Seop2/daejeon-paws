# Decisions (기술 선택 기록)

> 형식: 날짜 / 결정 / 대안 / 이유. 면접 "왜 이걸 썼나요?" 답변용.

## 2026-12-04 공공 API를 DB에 동기화 후 제공

- 대안: 요청마다 공공 API 직접 호출
- 이유: 응답 속도, 호출 제한, 외부 장애 격리, 필터/통계 쿼리 가능

## 2026-12-04 Spring Boot 4.2.0 사용 (계획: 4.1.x)

- 대안: 4.1.3 (패치가 더 쌓인 안정 라인)
- 이유: 착수일 기준 start.spring.io 기본 GA. 새 프로젝트라 마이그레이션 부담이 없고 지원 기간이 가장 길다

## 2026-12-04 PostgreSQL 18 고정 (최신은 19)

- 대안: 19
- 이유: AWS RDS가 18까지만 지원. 로컬과 운영 버전을 맞춘다

## 2026-12-04 Java 25 LTS, Node 24 LTS

- 대안: Java 27 (로컬 설치본, 비 LTS), Node 26 LTS / 22 LTS
- 이유: Java 25는 LTS(지원 ~2033). Node 24는 검증된 LTS(지원 ~2028-04)이고 22는 운영 기간 중 EOL(2027-04)

## 2026-12-07 백엔드 개발 편의 의존성: Lombok, DevTools, Docker Compose Support

- 대안: Java record만 사용 / 수동 재시작 / DB 접속 정보를 application.yaml에 직접 설정
- 이유: 반복 코드 감소, 코드 변경 시 자동 재시작, bootRun 시 루트 docker-compose.yml의 DB 접속 정보 자동 주입(설정·비밀값을 Spring 쪽에 중복하지 않음). DevTools·Compose Support는 developmentOnly라 운영 jar에 포함되지 않는다

## 2026-12-07 Gradle 빌드 스크립트는 Groovy DSL

- 대안: Kotlin DSL
- 이유: start.spring.io 기본값이며 참고 자료가 가장 많다
