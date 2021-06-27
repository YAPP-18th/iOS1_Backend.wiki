
| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| DELETE    | /api/v2/{friend}/{friendId} | 친구 삭제 |



## Request Header

```json
{
    "Content-Type": "application/json",
    "token": "[토큰]"
}
```


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "message": "친구 끊기 성공입니다",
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

- 서버 에러
```json
{
    "status": 500,
    "message": "서버 내부 에러입니다"
}
```
### ㅤ


