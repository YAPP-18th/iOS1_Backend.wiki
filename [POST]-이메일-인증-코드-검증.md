| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| POST    | /api/v2/email/verify| 인증 코드 검증합니다. |



<br>

<img width="300" src="https://user-images.githubusercontent.com/69340410/120214206-21410600-c26f-11eb-86f4-f183012f21e4.png" />




## Request Header
```json
{
    "Content-Type": "application/json"
}
```

## Request Body
```json
{
  "code": "36P8VT4"
}
```


#### ㅤ
## Response
### < Success >
인증 성공 시, 비밀번호 재설정할 수 있는 토큰을 전달합니다.
```json
{
  "status": 200,
  "message": "이메일 인증 성공입니다.",
  "data": "[액세스 토큰]"
}
```



#### ㅤ
### < Fail >

- 인증 실패한 경우
<img width="300" src="https://user-images.githubusercontent.com/69340410/120214190-1ab28e80-c26f-11eb-8d29-d8ba7782a579.png" />

<br>

```json
{
  "status": 400,
  "message": "이메일 인증 실패입니다.",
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
