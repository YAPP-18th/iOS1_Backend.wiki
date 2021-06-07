| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| POST    | /api/v2/follow/request/{friendId} | 친구 요청 |

<br>

![스크린샷 2021-06-05 오전 2 41 29](https://user-images.githubusercontent.com/45676906/120842343-89615600-c5a7-11eb-8ff1-8f090a16c7db.png)

## Request Header
```json
{
    "Content-Type": "application/json",
    "accessToken": "[토큰]"
}
```



#### ㅤ
## Response
### < Success >
```json
{
    "status": 201,
    "message": "팔로우 요청 성공입니다.",
    "data": null
}
```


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