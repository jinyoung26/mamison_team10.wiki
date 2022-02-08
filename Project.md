### 넷플릭스 클론 코딩 
### Team 10 / 개발참10조

* 서비스 소개: 사용자 맞춤 요리를 추천해주는 요리 추천 웹사이트
* 웹 서비스 이름: Mommyson

![Figma Plan](https://camo.githubusercontent.com/3bc4ef893822a530be8cc2f5a759037298d0d62bd91520c15e9dee7ab364c194/68747470733a2f2f696d67312e6461756d63646e2e6e65742f7468756d622f523132383078302f3f73636f64653d6d746973746f72793226666e616d653d6874747073253341253246253246626c6f672e6b616b616f63646e2e6e6574253246646e253246624f6b76626c25324662747272506f4870506d6725324674474352366d67505364555650416b4576756a6b7531253246696d672e706e67)

| NO. | 기능 | 요청방식 | url | request | response | 비고 |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 첫 화면/인트로 | GET | / |  | intro.html |  |
| 2 | 인트로에서 회원가입or로그인 넘어가기 버튼 | GET | /sign-up 
/sign-in |  |  |  |
| 3 | 회원가입 | POST | /sign-up | {’nickname’:nickname,
 ‘email’ : email,
’pw’ : pw,
’pw2’ : pw2,
’bio’:’bio} | user앱의 models.py형태로 db에 추가.
회원가입 성공시 /login로 이동 | bio
자기소개글 |
| 4 | 회원가입 페이지 출력 | GET | /sign-up |  |  |  |
| 5 | 로그인 | POST | /sign-in | {’nickname’ : nickname,
’pw’ : pw} | user_id user_profile_image |  |
| 6 | 로그인페이지 출력 | GET | /sign-in |  | password1   
id |  |
| 7 | 비번재설정 | POST | /change_password | {‘email’ : email,} | password
password2 |  |
| 8 | 로그아웃 | POST | /logout | {‘email’ : email,} | redirect('/') |  |
| 9 | 메인 | GET | /main | {user_login: user_id, 
recipe_num: recipe_num, 
recipe_kinds: recipe_kinds
recipe_title: recipe_title,
recipe_img: recipe_img, recipe_like_num: recipe_like_num, recipe_comment:recipe_comment,
recipe_keyword, recipe_keyword
} | user_id 기준 메인페이지.
recipe_kinds 기준으로 recipe 썰네임 관련 정보 GET해서 for 문으로 노출.
썰네임 테그 클릭시 각각의 상세페이지로 이동
(redirect(’/detail/{recipe_num}) |  |
| 10 | 상세페이지 | GET | /main/detail/{recipe_num} | {user_login: user_id, 
recipe_num: recipe_num, 
recipe_title: recipe_title,
recipe_img: recipe_img, recipe_like_num: recipe_like_num:, recipe_comment:recipe_comment,
recipe_keyword, recipe_keyword,
#desc = description
recipe_desc: recipe_desc,
#ingre = ingredients
recipe_ingre: recipe_ingre
} | recipe_num 기준 url에서 recipe의 상세 정보 GET.
description, incredient 포함 |  |