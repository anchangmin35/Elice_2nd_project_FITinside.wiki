> > > 
***
<h2>회원</h2>
<hr>

MVP | Method | URI | Description | Request Body | Request Params | Response
-- | -- | -- | -- | -- | -- | --
사용자 정보 조회 | GET | /api/user/me | 토큰 기반 사용자 정보 조회 | - | - | `{ "username": "string", "email": "string",
"phone": "string", |   |   |   |   |   |  
"creatAt": "localDateTime"}` |   |   |   |   |   |  
회원가입 | POST | /api/auth | 회원가입 | `{ "userName": "string", "email": "string", "password": "string", |   |  
"phone" : "string" }` | - | 200 : |   |   |   |  
{ "id": "long", "userName": "string", "email": "string", "phone" : "string", "createdAt": "datetime" } |   |   |   |   |   |  
`401 : |   |   |   |   |   |  
{ "error": "UNAUTHORIZED" }` |   |   |   |   |   |  
로그인 | POST | /api/auth/login | 로그인 | { "email": "string", "password": "string" } | - | `200 :
{ "token": "JWT_ACCESS_TOKEN" }` |   |   |   |   |   |  
`401 : |   |   |   |   |   |  
{ "error": "UNAUTHORIZED" }` |   |   |   |   |   |  
회원 정보 수정 | PUT | /api/user/username | 회원 정보 수정 | { "userName" : "string" } | - | `200 :
{ "id": "long", "userName": "string", "email": "string", "phone" : "string", "createdAt": "datetime" }` |   |   |   |   |   |  
401 : |   |   |   |   |   |  
{ “error”: “Not_found_Memeber” } |   |   |   |   |   |  
회원 정보 수정 | PUT | /api/user/password | 회원 정보 수정 | { "password" : "string" } | - | `200 :
{ "id": "long", "userName": "string", "email": "string", "phone" : "string", "createdAt": "datetime" }` |   |   |   |   |   |  
401 : |   |   |   |   |   |  
{ “error”: “Not_found_Memeber” } |   |   |   |   |   |  
회원 정보 수정 | PUT | /api/user/phone | 회원 정보 수정 | { "phone" : "string" } | - | `200 :
{ "id": "long", "userName": "string", "email": "string", "phone" : "string", "createdAt": "datetime" }` |   |   |   |   |   |  
401 : |   |   |   |   |   |  
{ “error”: “Not_found_Memeber” } |   |   |   |   |   |  
회원 탈퇴 | DELETE | /api/users | 토큰 기반 회원 탈퇴 | - | - | `200 :
{ "id": "long", "userName": "string", "email": "string", "phone" : "string", "createdAt": "datetime" }` |   |   |   |   |   |  
401 : |   |   |   |   |   |  
{ “error”: “Not_found_Memeber” } |   |   |   |   |   |  


<hr>
<!-- notionvc: 9b1288d1-a56c-4c26-b604-e87e09115685 -->
***
