# 대전 유기동물 공고 API

- URL: `https://apis.data.go.kr/6300000/animalDaejeonService/animalDaejeonList`
- 파라미터: `serviceKey`(.env의 `DAEJEON_API_KEY`), `pageNo`, `numOfRows`
- 응답: XML

## 구조
```
ServiceResult
  comMsgHeader: returnCode(00=정상), returnMessage, successYN
  msgHeader:    numOfRows, pageNo, totalCount, totalPage
  MsgBody/items (반복)
```

## items 필드 → DB 컬럼
| API 필드 | 예시 | 컬럼 | 비고 |
|---|---|---|---|
| animalSeq | 48316 | animal_seq (PK/UNIQUE) | upsert 기준 |
| regId | 26-2-189 | notice_no | 공고번호 |
| adoptionStatusCd | 1 | adoption_status | 코드표 확인 필요 |
| classification | 417000 | species_code | 코드표 확인 필요 |
| species | 믹스 | breed | |
| gender | M/F | gender | |
| age | 4년령(추정) | age_text | 문자열 그대로 |
| weight | 9kg | weight_text | 문자열 그대로 |
| hairColor | 황백색 | hair_color | |
| gu | 3650000 | gu_code | 구 코드표 확인 필요 |
| foundPlace | 당디로 122 주변 | found_place | |
| memo | 홍역음성... | memo | |
| rescueDate | 2026-12-04 | rescue_date | |
| noticeDate | 2026-12-04 | notice_date | **없을 수 있음(nullable)** |
| filePath, fileNm | FileUpload/ANI/... | image_path | 이미지 호스트 확인 필요 |
| hitCnt | 24 | hit_count | |
| regDtTm, modDtTm | 2026-12-03 | registered_at, modified_at | 변경 감지용 |

## 관찰된 특이사항 (2026-12-04)
- `numOfRows=2` 요청 시 items는 2개지만 헤더 `numOfRows`는 10으로 응답됨 → 헤더 값을 믿지 말고 totalCount로 페이지 계산.
- 일부 item에 `noticeDate` 누락.
- 총 4,185건.

## TODO
- [ ] data.go.kr 활용가이드에서 코드표(상태/축종/구) 확인 후 위 표 갱신
- [ ] 이미지 전체 URL 규칙 확인
