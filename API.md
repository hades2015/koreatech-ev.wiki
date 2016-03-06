분류 | URL | Method | 목적
----|----|----|----
Student | /student/login | GET | 로그인 뷰
Student | /student/login | POST | 로그인 체크
Student | /student/signup | GET | 회원가입 뷰
Student | /student/signup | POST | 회원가입 유효성체크
Student | /student/check_name | POST | 아이디 중복체크
Student | /student/update | GET | 회원정보 수정 뷰
Student | /student/update | POST | 회원정보 수정 요청
Student | /student/logout | GET | 로그아웃
Student | /student/delete | POST | 회원탈퇴
Evaluation | /evaluation/create | GET | 이슈생성 뷰
Evaluation | /evaluation/create | POST | 이슈생성 요청
Evaluation | /evaluation/evaluation_list_json | GET | 프로젝트의 모든 이슈 목록
Evaluation | /evaluation/evaluationId | GET | 이슈 뷰