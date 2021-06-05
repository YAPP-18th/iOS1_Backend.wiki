| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| POST    | /api/v2/token/refresh| Access Token, Refresh Token 재발급합니다. |

<br>

## Request Header
```json
{
    "Content-Type": "application/json",
    "refreshToken": "[리프레시 토큰]"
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
- 토큰 만료된 경우
```json
{
  "message": "JWT Expired Error",
  "status": 401,
  "errors": [],
  "code": "J003"
}
```

- 잘못된 토큰
```json
{
  "message": "JWT가 없거나 잘못된 값 입니다",
  "status": 401,
  "errors": [],
  "code": "J001"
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