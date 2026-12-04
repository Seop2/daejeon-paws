# Architecture

## 흐름
```
공공 API(XML) → [Spring 스케줄러] → PostgreSQL → [Spring REST API(JSON)] → [Next.js] → 사용자
```
- 사용자 요청 시 공공 API를 직접 호출하지 않는다 (속도·호출 제한·장애 격리).

## 버전 (착수일에 공식 문서로 재확인 후 고정)
| 영역 | 기술 | 기준 버전 |
|---|---|---|
| FE | Next.js (App Router), React, TypeScript, Tailwind | 16.x |
| BE | Spring Boot, Java, Gradle | 4.1.x / Java 25 LTS |
| BE | Spring Data JPA, Flyway, Validation | Boot 관리 버전 |
| DB | PostgreSQL | 18 |
| 테스트 | JUnit5, Testcontainers / Vitest, Playwright | Boot 관리 버전 |
| 인프라 | Docker Compose, AWS EC2 + RDS, GitHub Actions | - |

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
