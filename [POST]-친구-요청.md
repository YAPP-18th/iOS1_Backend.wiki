| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| POST    | /api/v2/friend/{friendId}/request | 친구 요청 |

<br>

![스크린샷 2021-06-10 오후 1 57 54](https://user-images.githubusercontent.com/45676906/121467356-dd2ecd80-c9f3-11eb-993b-1310e4e73e15.png)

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