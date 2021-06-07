
| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| POST    | /api/v2/follow/{friendId}/{alarmId}?accept=true | 친구 요청 수락, 거절 |

- accept: true 수락, false 거절

<br>

![스크린샷 2021-06-05 오전 2 51 30](https://user-images.githubusercontent.com/45676906/120843318-ef021200-c5a8-11eb-9a3a-aa31ae6bf875.png)


## Request Header

```json
{
    "Content-Type": "application/json",
    "accessToken": "token"
}
```

#### ㅤ
## Response

### < Success >

```json
{
    "status": 201,
    "message": "팔로우 응답 성공입니다.",
    "data": true
}
```

- 수락했을 때

<br>

```json
{
    "status": 201,
    "message": "팔로우 응답 성공입니다.",
    "data": false
}
```

- 거절 했을 때


#### ㅤ
### < Fail >

- 서버 에러
```json
{
    "message": "Server Error",
    "status": 500,
    "errors": [],
    "code": "C004"
}
```
