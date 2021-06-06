
| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| POST    | /api/v2/social/google| 구글 로그인 |
| POST    | /api/v2/social/kakao| 카카오 로그인 |
| POST    | /api/v2/social/apple| 애플 로그인 |

'google', 'kakao', 'apple' 대문자 불가능합니다.

<br>

<img width="400" src="https://user-images.githubusercontent.com/69340410/120176378-29cf1780-c242-11eb-88f2-dc2e87840eb2.png" />

## Request Header

```json
{
    "Content-Type": "application/json"
}
```

## Request Body

```json
{
  "email": "[이메일]",
  "socialId": "[소셜고유ID]"
}
```
email은 빈문자열("") 이거나 이메일 형식을 따라야 합니다.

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


- 소셜 타입 잘못된 경우
```json
{
  "message": "Invalid Type Value",
  "status": 400,
  "errors": [
      {
          "field": "social_type",
          "value": "GOogle",
          "reason": "typeMismatch"
      }
   ],
  "code": "C005"
}
```

- 이메일 null인 경우
```json
{
  "message": " Invalid Input Value",
  "status": 400,
  "errors": [
    {
      "field": "email",
      "value": "",
      "reason": "널이어서는 안됩니다"
    }
  ],
  "code": "C001"
}
```

- 이메일 형식 잘못된 경우
```json
{
  "message": " Invalid Input Value",
  "status": 400,
  "errors": [
    {
      "field": "email",
      "value": "test",
      "reason": "올바른 형식의 이메일 주소여야 합니다"
    }
  ],
  "code": "C001"
}
```

- 회원가입이지만, 이메일 중복인 경우
```json
{
  "message": "Email is Duplication",
  "status": 400,
  "errors": [],
  "code": "M001"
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


- 서버 에러
```json
{
  "message": "Server Error",
  "status": 500,
  "errors": [],
  "code": "C004"
}
```

