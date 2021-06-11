
| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| PUT    | /api/v2/profile | 프로필 수정 |

<br>

1. 프로필 편집 화면 <br><br>
   <img width="200" src="https://user-images.githubusercontent.com/69340410/120187371-a9afae80-c24f-11eb-91d4-10f7d165c638.png" /><br>


2. 소셜 회원가입 후, 프로필 업데이트 (닉네임, 자기소개)<br><br>
   <img width="200" src="https://user-images.githubusercontent.com/69340410/120180702-0d81a980-c247-11eb-9b5b-362a0979d229.png" />
   <img width="200" src="https://user-images.githubusercontent.com/69340410/120179947-305f8e00-c246-11eb-80d4-45b9fe044836.png" />

## Request Header
```json
{
    "Content-Type": "application/json",
    "accessToken": "[토큰]"
}
```

## Request Body
```json
{
  "email": "test@naver.com",
  "intro": "테스트입니다.",
  "nickname": "test",
  "password": "test"
}
```


#### ㅤ
## Response
### < Success >
```json
{
  "status": 200,
  "message": "프로필 수정 성공입니다.",
  "data": null
}
```


#### ㅤ
### < Fail >
- 닉네임 중복인 경우
```json
{
  "message": "NickName is Duplication",
  "status": 400,
  "errors": [],
  "code": "M004"
}
```


- 서버 에러
```json
{
  "message": "Server Error",
  "status": 500,
  "errors": [],
  "code": "C004"
}
```
