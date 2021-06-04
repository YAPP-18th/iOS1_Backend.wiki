| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| PUT    | /api/v2/buckets/{bucketId}/bookmark| 북마크 추가/해제 |

<br>

<img width="300" src="https://user-images.githubusercontent.com/69340410/120772617-745ed580-c55b-11eb-8c71-acca9f39bebc.png" />


## Request Header
```json
{
    "Content-Type": "application/json",
    "token": "[토큰]"
}
```

## Query String 설명

| Parameter | 설명                                       |
| --------- | ------------------------------------------|
|  state    | true : 북마크 추가, false : 북마크 해제  |

### 예시
```
1. http://{{base_url}}/api/v2/buckets/1/bookmark?state=true // 1번의 버킷을 북마크 추가한다.
2. http://{{base_url}}/api/v2/buckets/1/bookmark?state=false // 1번의 버킷을 북마크 해제한다.
```


#### ㅤ
## Response
### < Success >
```json
{
  "status": 200,
  "message": "버킷 수정 성공입니다.",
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