
| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| DELETE    | /api/v2/users| 사용자 탈퇴 |

<br>

## Request Header

```json
{
    "accessToken": "[토큰]"
}
```


#### ㅤ
## Response

### < Success >
```json
{
  "status": 200,
  "message": "탈퇴 성공입니다.",
  "data": null
}
```

#### ㅤ
### < Fail >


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



