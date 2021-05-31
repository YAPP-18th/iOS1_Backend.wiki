| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| POST    | /api/v2/users/nickname-check| 닉네임 존재 여부 확인 |

<br>

<img width="300" src="https://user-images.githubusercontent.com/69340410/120183551-cf868480-c24a-11eb-859b-6932648f4b5c.png" />


## Request Header
```json
{
    "Content-Type": "application/json"
}
```

## Request Body
```json
{
  "nickname": "애이용"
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