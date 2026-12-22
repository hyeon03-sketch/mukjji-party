# 묵찌 종강파티 날짜 조율

2026.12.19(토) ~ 2027.01.10(일) 중 가능한 날짜(⭕)와 안 되는 날짜(❌)를 참여자별로 체크하고, 히트맵 달력·전체 현황표·추천 일정 TOP 5로 모아 보는 한 페이지짜리 사이트입니다.

- 사이트: https://hyeon03-sketch.github.io/mukjji-party/
- 저장: Firebase Firestore (`schedules/p0` ~ `p9`, 참여자 1명당 문서 1개), 익명 로그인 후 실시간 동기화
- 접근 제어: `firestore.rules` 참고 (Firebase 콘솔의 Firestore 규칙과 동일하게 유지)

## 묵찌들과 함께한 2026년 (추억 사이트)

`2026/` 폴더는 한 해의 사진·영상·편지를 모은 추억 사이트입니다. 날짜 조율 페이지와는 별개로 동작합니다.

- 사이트: https://hyeon03-sketch.github.io/mukjji-party/2026/
- 운영자 페이지: https://hyeon03-sketch.github.io/mukjji-party/2026/admin.html (GitHub 토큰을 연결한 브라우저에서만 저장 가능)
- 내용 수정: `2026/content.js` (제목·편지·링크·고친 글자·계절·추가 사진 목록)
- 추가 사진: `2026/photos/extra/`
