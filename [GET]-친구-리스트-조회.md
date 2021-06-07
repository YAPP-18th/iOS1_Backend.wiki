| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| GET    | /api/v2/users/{userId}/friends| 친구 리스트 조회|

<br>

<img width="300" src="https://user-images.githubusercontent.com/69340410/120931042-d91c5a80-c72a-11eb-9f91-91a37d5b5312.png" />



### 예시
```
http://{{base_url}}/api/v2/users/1/friends // 1번 user의 친구 리스트 조회
```


#### ㅤ
## Response
### < Success >
```json
{
    "status": 200,
    "message": "친구 목록입니다.",
    "data": [
        {
            "userId": 137,
            "email": "ayong@naver.com",
            "nickName": null,
            "intro": "친구리스트 테스트",
            "profileUrl": "sdsdsdsdsd",
            "friendStatus": 2
        },
        {
            "userId": 4,
            "email": "local@naver.com",
            "nickName": null,
            "intro": "규니",
            "profileUrl": "urll~~",
            "friendStatus": 2
        }
    ]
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