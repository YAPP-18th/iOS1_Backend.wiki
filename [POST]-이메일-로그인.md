| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| POST    | /api/v2/users/signin| 자체 이메일 로그인 |

<br>

<img width="300" src="https://user-images.githubusercontent.com/69340410/120182853-eb3d5b00-c249-11eb-9561-5ddde84fe17c.png" />
<img width="300" src="https://user-images.githubusercontent.com/69340410/120182873-ef697880-c249-11eb-90e4-ff5b1a2ec7d5.png" />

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
  "password": "test"
}
```


#### ㅤ
## Response
### < Success >
```json
{
  "status": 200,
  "message": "AccessToken, RefreshToken 발급합니다.",
  "data": {
    "accessToken": "[액세스 토큰]",
    "refreshToken": "[리프레시 토큰]",
    "accessExpiredAt": "2021-06-21 15:56:28",
    "refreshExpiredAt": "2021-06-30 19:56:28"
  }
}
```


#### ㅤ
### < Fail >
- 비밀번호 오류인 경우
```json
{
  "message": "Password MisMatch Error",
  "status": 400,
  "errors": [],
  "code": "M008"
}
```

- 존재하지 않는 회원인 경우
```json
{
  "message": "User is not Exist",
  "status": 400,
  "errors": [],
  "code": "M003"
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