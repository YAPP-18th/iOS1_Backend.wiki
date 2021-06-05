
| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| GET    | /api/v2/users| 사용자 정보 조회 |

<br>

<img width="400" src="https://user-images.githubusercontent.com/69340410/120156682-2d0bd880-c22d-11eb-82a3-127f71c43e3d.png" />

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
    "message": "프로필 가져오기 성공.",
    "data": {
        "id": 1,
        "email": "ayong0310@naver.com",
        "nickname": "에이용",
        "createdDate": "2021-04-20 14:57:34",
        "intro": "프로필 자기소개",
        "profileUrl": "testurl.png",
        "socialType": null,
        "socialId": null
    }
}
```
- 소셜 로그인 예시
```json
{
    "status": 200,
    "message": "프로필 가져오기 성공.",
    "data": {
        "id": 19,
        "email": "ayong703@gmail.com",
        "nickname": "테스",
        "createdDate": "2021-05-07 12:38:14",
        "intro": "테스 ",
        "profileUrl": "21415",
        "socialType": "GOOGLE",
        "socialId": "115424264480722165199"
    }
}
```

#### ㅤ
### < Fail >


- 잘못된 토큰
```json
{
  "message": "JWT가 없거나 잘못된 값 입니다",
  "status": 401,
  "errors": [],
  "code": "J001"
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



