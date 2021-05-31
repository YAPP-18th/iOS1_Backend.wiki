
| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| POST    | /api/v2/users/signup| (닉네임 중복 확인 이후) 회원가입을 진행합니다. |

<br>

<img width="300" src="https://user-images.githubusercontent.com/69340410/120179426-86800180-c245-11eb-9bb2-eabe77a53ab0.png" />
<img width="300" src="https://user-images.githubusercontent.com/69340410/120179539-b16a5580-c245-11eb-81b7-0bf8421d62c1.png" />
<img width="300" src="https://user-images.githubusercontent.com/69340410/120180702-0d81a980-c247-11eb-9b5b-362a0979d229.png" />
<img width="300" src="https://user-images.githubusercontent.com/69340410/120179947-305f8e00-c246-11eb-80d4-45b9fe044836.png" />

## Request Header
```json
{
    "Content-Type": "application/json"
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
  "status": 201,
  "message": "회원가입 성공입니다.",
  "data": {
    "accessToken": "[액세스 토큰]",
    "refreshToken": "[리프레시 토큰]",
    "accessExpiredAt": "2021-06-21 15:40:35",
    "refreshExpiredAt": "2021-06-30 19:40:35"
  }
}
```


#### ㅤ
### < Fail >
- 이미 존재하는 회원인 경우 (이메일 중복 or 닉네임 중복)
```json
{
  "status": 400,
  "message": "존재하는 회원입니다.",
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