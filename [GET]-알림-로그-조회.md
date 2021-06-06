| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| GET    | /api/v2/alarm| 알람 목록 조회|

<br>

![스크린샷 2021-06-07 오전 1 21 56](https://user-images.githubusercontent.com/45676906/120931953-c441c600-c72e-11eb-88ac-55980976eb64.png)


#### ㅤ
## Response
### < Success >
```json
{
    "status": 200,
    "message": "알람 로그 조회 성공입니다",
    "data": [
        {
            "alarmId": 23,
            "myUserId": 1,
            "friendId": 137,
            "title": null,
            "message": "팔로 승낙 메세지",
            "profileUrl": "urll~~",
            "friendStatus": 2,
            "createdAt": "2021-06-06 19:20:03"
        },
        {
            "alarmId": 1,
            "myUserId": null,
            "friendId": null,
            "title": "제목1",
            "message": "메세지1",
            "profileUrl": null,
            "friendStatus": null,
            "createdAt": "2021-06-07"
        },
        {
            "alarmId": 2,
            "myUserId": null,
            "friendId": null,
            "title": "제목2",
            "message": "메세지2",
            "profileUrl": null,
            "friendStatus": null,
            "createdAt": "2021-06-10"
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