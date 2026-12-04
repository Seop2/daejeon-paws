# 작업 방식 (AI로 빠르게 + 이해하며)

## 기능 1개 사이클
1. **계획**: AI에게 "코드 쓰지 말고 계획만" 요청 → 파일/흐름 확인
2. **생성**: 작은 단위(파일 1~3개)로 생성
3. **검증**: 아래 체크리스트
4. **설명**: 모르는 줄은 "이 줄이 없으면 무슨 일이 생겨?"로 질문
5. **기록**: 커밋 + LEARNING/TROUBLESHOOTING 기록

## 검증 체크리스트
- [ ] 실행된다 (bootRun / npm run dev)
- [ ] 테스트가 통과한다. 테스트를 **일부러 깨뜨려** 실패하는지도 본다
- [ ] 실제 데이터로 확인 (Postman/브라우저, DB 조회)
- [ ] 경계값: 빈 결과, 없는 ID, page=-1, 필드 누락(noticeDate)
- [ ] 내가 코드를 보고 흐름을 말로 설명할 수 있다
- [ ] 공식 문서와 사용법이 일치한다 (deprecated API 아닌지)
- [ ] 비밀값이 코드/커밋에 없다

## 도구로 자동 검증
- 테스트: JUnit/Testcontainers, Vitest
- 정적 분석: `npm run lint`, TypeScript strict, (선택) Spotless/Checkstyle
- CI: GitHub Actions에서 PR마다 test + lint
- 리뷰: Claude Code `/code-review` 로 diff 검토 후 지적사항을 직접 판단
