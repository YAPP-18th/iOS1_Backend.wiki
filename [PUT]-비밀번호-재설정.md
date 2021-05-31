
| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| PUT    | /api/v2/users/password| 비밀번호 재설정을 진행합니다. |

<br>

<img width="200" src="https://user-images.githubusercontent.com/69340410/120214884-0ae77a00-c270-11eb-82a3-2e9a57fc086c.png" />

## Request Header
```json
{
    "Content-Type": "application/json",
    "token": "[액세스 토큰]"
}
```

## Request Body
```json
{
  "password": "[변경할 패스워드]"
}
```


#### ㅤ
## Response
### < Success >
```json
{
  "status": 200,
  "message": "비밀번호 재설정 성공입니다.",
  "data": null
}
```


#### ㅤ
### < Fail >

- 잘못된 토큰
```json
{
    "status": 401,
    "message": "[토큰 관련 메세지]",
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