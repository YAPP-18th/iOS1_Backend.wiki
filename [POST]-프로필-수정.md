
| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| PUT    | /api/v2/users| 프로필 수정 |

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
  "status": 400,
  "message": "닉네임 중복입니다.",
  "data": null
}
```

- 데이터베이스 에러
```json
{
    "status": 500,
    "message": "데이터베이스 오류입니다.",
    "data": null
}
```

- 서버 에러
```json
{
    "status": 500,
    "message": "서버 내부 에러입니다."
}
```
