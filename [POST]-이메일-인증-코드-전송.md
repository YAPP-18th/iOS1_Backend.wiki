| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| POST    | /api/v2/email/send| 비밀번호 재설정을 위한 이메일 인증 코드를 전송합니다. <br> 인증 코드는 5분 유효합니다.|



<br>


<img width="300" src="https://user-images.githubusercontent.com/69340410/120213128-ceb31a00-c26d-11eb-8cd2-cdc17fd313f6.png" />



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
```json
{
  "status": 200,
  "message": "이메일 전송 성공입니다.",
  "data": null
}
```

<img width="300" src="https://user-images.githubusercontent.com/69340410/120215968-5d756600-c271-11eb-80b3-740b0b663c38.png" />


#### ㅤ
### < Fail >

- 존재하지 않는 회원인 경우

<img width="300" src="https://user-images.githubusercontent.com/69340410/120213415-218cd180-c26e-11eb-8f12-ad6f55993a52.png" />
<br>

```json
{
  "message": "User is not Exist",
  "status": 400,
  "errors": [],
  "code": "M003"
}
```

- 이메일 전송 실패
```json
{
  "message": "Email Send Error",
  "status": 500,
  "errors": [],
  "code": "P001"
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


