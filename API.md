분류 | URL | Method | 목적
----|----|----|----
Student | /login | GET | 로그인 뷰
Student | /login | POST | 로그인 체크
Student | /signup | GET | 회원가입 뷰
Student | /signup | POST | 회원가입 유효성체크
Student | /student/check_name | POST | 아이디 중복체크
Student | /student/update | GET | 회원정보 수정 뷰
Student | /student/update | POST | 회원정보 수정 요청
Student | /student/logout | GET | 로그아웃
Student | /student/delete | POST | 회원탈퇴
Evaluation | /evaluation| GET | 강의평가 홈 뷰
Evaluation | /evaluation/create | GET | 강의평가 생성 뷰
Evaluation | /evaluation/create | POST | 강의평가 생성 요청
Evaluation | /evaluation/evaluation_list_json | GET | 강의 평가 목록
Evaluation | /evaluation/{evaluationId} | GET | 강의평가 조회(수정) 뷰
Evaluation | /evaluation/update_title | POST | 강의평가 제목 수정
Evaluation | /evaluation/update_description | POST | 강의평가 내용 수정