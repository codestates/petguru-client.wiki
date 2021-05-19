[이슈카드 아키텍처](https://github.com/codestates/PetGuru-client/wiki/%EC%9D%B4%EC%8A%88%EC%B9%B4%EB%93%9C-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98)

# Bare minimum requirements

## Features
- 회원가입, 로그인, 로그아웃
  - Role Based Authorization(BE) / 멘토 멘티 비회원별 인증에 따른 권한 부여
  - 소셜: 구글

- 사진 및 동영상 업로드
- 댓글(일반 유저), 답글(멘토 유저) 구현 

# Advanced
## Features
- 무한스크롤링
- 실종 동물 신고하기 : 로컬 기반 구현 및 필터링
  - Geolocation -> 위치정보 -> 좁은 범위로 look up
  - 유기견 실종 DB view mode(map & list) 전환 
- SSR
- 영어 버전: localization


# Nightmare
## Features
- 대댓글
- 소셜 로그인 추가