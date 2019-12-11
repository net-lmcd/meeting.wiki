유저 가입 POST /users
유저 탈퇴 DELETE /users/{userid}
유저 정보 수정 PUT /users/{userid}
유저 비밀번호 변경 PUT /users/password
아이디 찾기 GET /users/{userid}/id
비밀번호 찾기 GET /users/{userid}/password (바로 변경 or 랜덤 생성 비번)
아이디 중복 검사 GET /users/{userid}/confirm
유저 정보 조회 GET /users/{userid}