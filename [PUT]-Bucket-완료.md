| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| PUT    | /api/v2/buckets/{bucketId}/complete| 버킷 완료|

<br>

<img width="300" src="https://user-images.githubusercontent.com/69340410/120777864-b8080e00-c560-11eb-8c7a-3b5eefbd91ae.png" />


## Request Header
```json
{
    "Content-Type": "application/json",
    "token": "[토큰]"
}
```


### 예시
```
http://{{base_url}}/api/v2/buckets/1/complete // 1번 버킷 완료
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