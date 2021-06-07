| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| PUT    | /api/v2/buckets/{bucketId}/state/{bucketStateId}| 버킷 상태 변경 |

- bucketStateId: 2(예정), 3(진행 중), 4(완료), 5(실패)

<br>

![스크린샷 2021-06-07 오후 10 59 52](https://user-images.githubusercontent.com/45676906/121030040-1395fe00-c7e4-11eb-8319-13936d8b36ae.png)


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
    "message": "버킷 상태 변경 성공입니다",
    "data": null
}
```

#### ㅤ
### < Fail >
- 버킷 수정 권한 없는 경우
```json
{
  "message": "User is not Authentication",
  "status": 401,
  "errors": [],
  "code": "M005"
}
```

- 버킷이 존재하지 않는 경우
```json
{
    "message": " Entity Not Found",
    "status": 400,
    "errors": [],
    "code": "C003"
}
```

- state에 잘못된 value 입력한 경우
```json
{
    "message": " Invalid Type Value",
    "status": 400,
    "errors": [
        {
            "field": "state",
            "value": "test",
            "reason": "typeMismatch"
        }
    ],
    "code": "C005"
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