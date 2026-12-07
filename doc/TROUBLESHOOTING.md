# Troubleshooting (이력서용 문제해결 기록)

> 형식(STAR 축약): 문제 → 원인 → 해결 → 결과(수치) → 배운 점

## 템플릿
### [날짜] 제목
- 문제:
- 원인: (어떻게 찾았는지 포함)
- 해결:
- 결과: (예: 응답 1.2s → 80ms)
- 배운 점:

### [2026-12-07] 로컬 PostgreSQL 컨테이너 포트 충돌
- 문제: Docker DB를 5432로 띄우면 이미 설치된 로컬 postgres와 포트가 겹침
- 원인: `lsof -iTCP:5432 -sTCP:LISTEN`으로 로컬 postgres 프로세스가 5432를 점유 중인 것을 확인
- 해결: 호스트 포트를 5433으로 매핑(`5433:5432`), `.env.example`의 DB_URL도 5433으로 변경. 기존 postgres는 건드리지 않음
- 결과: `nc -z localhost 5433` 접속 성공, 컨테이너 healthy
- 배운 점: 포트 매핑 `호스트:컨테이너` 중 바꿀 것은 호스트 쪽. 컨테이너 내부는 계속 5432

### [2026-12-07] PostgreSQL 18 이미지의 볼륨 경로 변경
- 문제: 예전 예제처럼 `/var/lib/postgresql/data`에 볼륨을 걸면 18에서는 데이터가 유지되지 않을 수 있음
- 원인: 공식 이미지 문서(hub.docker.com/_/postgres, PGDATA 항목) — 18부터 PGDATA가 `/var/lib/postgresql/18/docker`, VOLUME이 `/var/lib/postgresql`로 바뀜
- 해결: 볼륨을 `pgdata:/var/lib/postgresql`에 마운트
- 결과: `show data_directory` = `/var/lib/postgresql/18/docker`, 테이블 생성 → `docker compose down` → `up` 후 데이터 1건 유지 확인
- 배운 점: 블로그/기억 속 설정은 버전이 바뀌면 틀릴 수 있다. 메이저 버전은 공식 문서로 확인

### [2026-12-07] bootRun 시 Docker Compose 지원이 `docker context ls`에서 실패
- 문제: `./gradlew bootRun` → `ProcessExitException: 'docker context ls --format={{ json . }}' failed` / `.../contexts/meta/<hash>/meta.json: no such file or directory`
- 원인: 터미널에서 `docker context ls`도 같은 오류. `~/.docker/contexts/meta/`에 meta.json 없는 빈 폴더(예전 Docker 설치 잔재)가 남아 있었음. Spring Boot Docker Compose 지원은 시작 시 현재 context를 조회하므로 함께 실패
- 해결: 빈 폴더를 `rmdir`로 제거(비어있지 않으면 실패하므로 안전)
- 결과: `docker context ls` 정상, bootRun 3.2초 만에 기동, 5433 DB(PostgreSQL 18.7) 연결
- 배운 점: 프레임워크 오류 스택에 나온 외부 명령은 터미널에서 직접 실행해 재현하면 원인 범위가 빨리 좁혀진다
