| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| POST    | /api/v2/users/email-check| 이메일 존재 여부 확인 |



<br>

존재 여부에 따라 로그인인지 회원가입인지 확인합니다.<br><br>
<img width="300" src="https://user-images.githubusercontent.com/69340410/120184215-ad413680-c24b-11eb-9b0f-29c99f917142.png" />



## Request Header
```json
{
    "Content-Type": "application/json"
}
```

## Request Body
```json
{
  "email": "test@naver.com"
}
```


#### ㅤ
## Response
### < Success >
- 존재하는 경우
```json
{
  "status": 200,
  "message": "존재하는 회원입니다.",
  "data": null
}
```

- 존재하지 않는 경우
```json
{
  "status": 404,
  "message": "존재하지 않는 회원입니다.",
  "data": null
}
```


#### ㅤ
### < Fail >
- 잘못된 이메일 형식
```json
{
  "message": " Invalid Input Value",
  "status": 400,
  "errors": [
    {
      "field": "email",
      "value": "test",
      "reason": "이메일 형식 제대로 입력해주세요."
    }
  ],
  "code": "C001"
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

