# Learning (만들면서 익힌 CS 개념)

> 개념 / 프로젝트에서 어디에 썼나 / 한 줄 정리

| 개념 | 사용 위치 | 정리 |
|---|---|---|
| HTTP, REST | 조회 API | |
| XML 파싱, 직렬화 | DaejeonApiClient | |
| 인덱스 | 목록 필터 쿼리 | |
| 트랜잭션, upsert | 동기화 | |
| 페이지네이션 (offset vs cursor) | 목록 API | |
| 스케줄링, 멱등성 | 동기화 | |
| CORS | FE↔BE 연동 | |
| DNS, HTTPS, 리버스 프록시 | 배포 | |

## 퀴즈 복습 (틀리거나 헷갈린 개념)

> 형식: 날짜 / 개념 / 사용 위치 / 정리 / 관련 강의(구매한 인프런 강의)

### 2026-12-07 (M0 버전 확정 · docker-compose · M1 Spring Boot 생성) — 9문항 직접 답하지 않고 정답을 먼저 확인함 (전체 복습 대상)

| 개념 | 사용 위치 | 정리 | 관련 강의 |
|---|---|---|---|
| Gradle toolchain | `backend/build.gradle` `java.toolchain` | Gradle을 실행하는 JDK(27)와 빌드·테스트·실행 JDK(25)를 분리. 모든 환경에서 같은 Java 버전으로 빌드되고, 해당 JDK가 없으면 바로 실패한다 | [토비의 스프링 6 - 스프링과 JDK 업그레이드](https://www.inflearn.com/courses/lecture?courseId=332188&unitId=206962) / [공식 문서](https://docs.gradle.org/current/userguide/toolchains.html) |
| Spring Boot BOM (관리 버전) | `build.gradle` 버전 없는 의존성 | Boot가 서로 호환을 검증한 라이브러리 버전 목록(`spring-boot-dependencies`). 버전 충돌을 막고, Boot만 올리면 나머지도 맞춰 올라간다 | [실전! 스프링 데이터 JPA - 라이브러리 살펴보기](https://www.inflearn.com/courses/lecture?courseId=324474&unitId=27998) |
| 로컬·운영 DB 버전 일치 | `docker-compose.yml` `postgres:18` = RDS 18 | 버전이 다르면 로컬에서 통과한 SQL·마이그레이션이 운영에서 실패할 수 있다(새 버전 전용 문법, 신버전 덤프의 구버전 복원 불가) | - |
| `down` vs `down -v` | `docker compose` | `down`은 컨테이너·네트워크만 삭제하고 이름 있는 볼륨은 남아 데이터가 유지된다. `-v`는 볼륨까지 삭제해 빈 DB로 초기화된다 | [쉬운 도커 - 도커 볼륨](https://www.inflearn.com/courses/lecture?courseId=332726&unitId=199060) |
| Compose 변수 치환과 `$$` | healthcheck `$${POSTGRES_USER}` | Compose는 파일을 읽을 때 `${}`를 호스트/.env 값으로 바꾼다. `$$`는 치환하지 않고 `$`를 남겨 컨테이너 안의 환경변수를 쓰게 한다. `$` 하나면 .env에 없는 값이라 빈 문자열이 된다 | [공식 문서](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/) |
| 컨테이너 간 통신 주소 | M4 배포(backend → db) | 컨테이너 안의 `localhost`는 자기 자신. 같은 compose 네트워크에서는 서비스 이름 + 컨테이너 포트(`db:5432`)로 접속한다. `5433`은 호스트→컨테이너 매핑용 | [쉬운 도커 - 도커 가상네트워크 (2)](https://www.inflearn.com/courses/lecture?courseId=332726&unitId=199058) |
| `@ServiceConnection` | `TestcontainersConfiguration` | Testcontainers 컨테이너의 실제 호스트·랜덤 포트·계정을 DataSource에 자동 연결. 없으면 `spring.datasource.url`이 없어 컨텍스트 로딩이 실패한다(예전 방식: `@DynamicPropertySource`) | [더 자바, 테스트 - 컨테이너 정보를 스프링 테스트에서 참조하기](https://www.inflearn.com/courses/lecture?courseId=324509&unitId=28677) |
| Lombok `compileOnly` + `annotationProcessor` | `build.gradle` | Lombok은 컴파일 시점에만 필요하다. annotationProcessor가 컴파일 중 코드를 생성하고, compileOnly는 어노테이션을 인식만 시킨다. 실행 jar에는 들어가지 않는다 | [더 자바, 코드 조작 - 롬복은 어떻게 동작할까?](https://www.inflearn.com/courses/lecture?courseId=324184&unitId=23435) |
| HTTP 404 vs curl `000` | `bootRun` 확인 | 404는 서버가 요청을 받아 "처리할 핸들러 없음"으로 응답한 것(서버 정상). `000`은 HTTP 응답 자체가 없는 것(연결 거부, 서버 없음) | 「모든 개발자를 위한 HTTP 웹 기본 지식」(김영한, 수강 완료) HTTP 상태코드 섹션 |
