
| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| POST    | /api/v2/social/google| 구글 로그인 |
| POST    | /api/v2/social/kakao| 카카오 로그인 |
| POST    | /api/v2/social/apple| 애플 로그인 |

<br>

<img width="400" src="https://user-images.githubusercontent.com/69340410/120176378-29cf1780-c242-11eb-88f2-dc2e87840eb2.png" />

## Request Header

```json
{
    "Content-Type": "application/json"
}
```

## Request Body
### 구글/카카오
```json
{
  "token": "[소셜 액세스 토큰]"
}
```

### 애플
수정 필요.
```json
{
  "email": "[이메일]",
  "token": "[identityToken]"
}
```

#### ㅤ
## Response
### < Success >
- 신규 회원인 경우
이메일, socialId만 회원가입 시킨 후, 토큰을 전달합니다. <br>
이후 회원가입 2단계로 넘어갑니다. (프로필 수정 API 호출)
```json
{
    "status": 201,
    "message": "AccessToken, RefreshToken 발급합니다.",
    "data": {
        "accessToken": "[액세스 토큰]",
        "refreshToken": "[리프레시 토큰]",
        "accessExpiredAt": "2021-06-21 15:10:42",
        "refreshExpiredAt": "2021-06-30 19:10:42"
    }
}
```
- 기존 회원인 경우
```json
{
    "status": 200,
    "message": "AccessToken, RefreshToken 발급합니다.",
    "data": {
        "accessToken": "[액세스 토큰]",
        "refreshToken": "[리프레시 토큰]",
        "accessExpiredAt": "2021-06-21 15:07:47",
        "refreshExpiredAt": "2021-06-30 19:07:47"
    }
}
```

#### ㅤ
### < Fail >


- 소셜 로그인 요청 에러
```json
{
    "status": 400,
    "message": "소셜 로그인 실패입니다.",
    "data": null
}
```

- 토큰 잘못된 경우
```json
{
  "message": "Social Login is Token Error",
  "status": 401,
  "errors": [],
  "code": "M006"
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

