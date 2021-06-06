| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| PUT    | /api/v2/buckets/{bucketId}/fin| 핀 추가/해제 |

<br>

![스크린샷 2021-06-06 오후 4 55 36](https://user-images.githubusercontent.com/45676906/120917044-0693e480-c6e8-11eb-942f-dec701f1891e.png)


## Request Header
```json
{
    "accessToken": "[토큰]"
}
```

## Query String 설명

| Parameter | 설명                                       |
| --------- | ------------------------------------------|
|  state    | true : 핀 추가, false : 핀 해제  |

### 예시
```
1. http://{{base_url}}/api/v2/buckets/1/bookmark?state=true // 1번의 버킷을 핀 추가한다.
2. http://{{base_url}}/api/v2/buckets/1/bookmark?state=false // 1번의 버킷을 핀 해제한다.
```


#### ㅤ
## Response
### < Success >
```json
{
    "status": 200,
    "message": "버킷 핀 등록 성공입니다",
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