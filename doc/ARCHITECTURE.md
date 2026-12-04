# Architecture

## 흐름
```
공공 API(XML) → [Spring 스케줄러] → PostgreSQL → [Spring REST API(JSON)] → [Next.js] → 사용자
```
- 사용자 요청 시 공공 API를 직접 호출하지 않는다 (속도·호출 제한·장애 격리).

## 버전 (2026-12-04 확정, 공식 소스 조회)
| 영역 | 기술 | 버전 | 확인 출처 |
|---|---|---|---|
| FE | Next.js (App Router) / React | 16.5.0 / 19.3.1 | npm registry |
| FE | TypeScript, Tailwind CSS | create-next-app 생성 시 기본값 고정 (Tailwind 4.x) | npm registry |
| FE 런타임 | Node.js | 24 LTS (EOL 2028-04) | nodejs.org, endoflife.date |
| BE | Spring Boot | 4.2.0 | start.spring.io |
| BE | Java | 25 LTS (Gradle toolchain으로 고정) | endoflife.date (Temurin) |
| BE | Gradle | start.spring.io wrapper 기본값 (9.x) | start.spring.io |
| BE | Spring Data JPA, Flyway, Validation | Boot 관리 버전 | Boot BOM |
| DB | PostgreSQL | 18 (로컬 Docker = RDS 동일) | endoflife.date (amazon-rds-postgresql) |
| 테스트 | JUnit5, Testcontainers | Boot 관리 버전 | Boot BOM |
| 테스트 | Vitest / Playwright | 5.x / 1.65.x | npm registry |
| 인프라 | Docker Compose, AWS EC2 + RDS, GitHub Actions | - | - |

## 이름 규칙
| 용도 | 값 |
|---|---|
| 저장소/폴더 | daejeon-paws |
| Java 패키지 | com.daejeonpaws (하이픈 불가) |
| DB 이름 | daejeon_paws |
| Docker 이미지 | daejeon-paws-backend, daejeon-paws-frontend |

## 폴더
```
daejeon-paws/
  backend/   Spring Boot
  frontend/  Next.js
  doc/
  docker-compose.yml   (로컬 DB)
```

## Backend 패키지 (기능별)
```
animal/  AnimalController, AnimalService, AnimalRepository, Animal(Entity), dto/
sync/    AnimalSyncScheduler, DaejeonApiClient, XML DTO
common/  예외처리(GlobalExceptionHandler), 설정
```

## API (v1)
- `GET /api/animals?page=0&size=20&species=&gu=&status=`
- `GET /api/animals/{animalSeq}`

## 배포 (MVP)
- EC2 1대: Docker로 backend, frontend 실행 + Nginx(HTTPS)
- RDS PostgreSQL (프리티어)
- 이후: GitHub Actions CI/CD
