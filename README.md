# 묵찌 종강파티 날짜 조율

2026.12.19(토) ~ 2027.01.10(일) 중 가능한 날짜(⭕)와 안 되는 날짜(❌)를 참여자별로 체크하고, 히트맵 달력·전체 현황표·추천 일정 TOP 5로 모아 보는 한 페이지짜리 사이트입니다.

- 사이트: https://hyeon03-sketch.github.io/mukjji-party/
- 저장: Firebase Firestore (`schedules/p0` ~ `p9`, 참여자 1명당 문서 1개), 익명 로그인 후 실시간 동기화
- 접근 제어: `firestore.rules` 참고 (Firebase 콘솔의 Firestore 규칙과 동일하게 유지)
