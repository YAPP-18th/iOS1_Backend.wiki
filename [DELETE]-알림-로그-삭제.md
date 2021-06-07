
| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| DELETE    | /api/v2/alarm/{alarmId}?alarm_status=1 | 알람 로그 삭제 |

- alarm_status: 1(전체 알람), 2(친구 알람)

<br>

![스크린샷 2021-06-05 오전 2 22 40](https://user-images.githubusercontent.com/45676906/120840222-e8719b80-c5a4-11eb-8b2a-72416ea59360.png)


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
- 자체 로그인 예시
```json
{
    "status": 200,
    "message": "알람 로그 삭제되었습니다",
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


