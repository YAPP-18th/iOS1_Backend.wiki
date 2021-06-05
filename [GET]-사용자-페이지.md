
| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| GET    | /api/v2/users/{userId}| 사용자 페이지 조회 |

```
Default 요청 예시
http://{{base_url}}/api/v2/users/1
```

<br>

<img width="300" src="https://user-images.githubusercontent.com/69340410/120298439-0a4cf300-c305-11eb-98ea-b3aaa21b74fe.png" />
<img width="300" src="https://user-images.githubusercontent.com/69340410/120300153-9f9cb700-c306-11eb-83ab-8c4bb61add9e.png" />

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
1. 친구인 사용자 페이지 조회
```
사용자 정보, isFriend=true, 버킷 수, 친구 수, 북마크 리스트(북마크 수 포함), 버킷 리스트를 응답합니다.
```
```json
{
  "status": 200,
  "message": "사용자페이지 정보입니다.",
  "data": {
    "user": {
      "id": 5,
      "email": "test@naver.com",
      "nickname": "dd소로로",
      "createdDate": "2021-05-01 08:33:41",
      "intro": "테스트다",
      "profileUrl": "sdsdsd",
      "socialType": null,
      "socialId": null
    },
    "friendCount": 0,
    "bucketCount": 3,
    "bookmark": {
      "bookmarkList": [
        {
          "id": 58,
          "bucketName": "취미222",
          "endDate": "2021-05-05 00:00:00",
          "categoryId": 2
        },
        {
          "id": 85,
          "bucketName": "버킷리스트 제목",
          "endDate": "2021-05-05 00:00:00",
          "categoryId": 2
        },
        {
          "id": 92,
          "bucketName": "버킷리스트 제목",
          "endDate": "2021-05-05 00:00:00",
          "categoryId": 2
        }
      ],
      "bookMarkCount": 3
    },
    "isFriend": true,
    "bucket": [
      {
        "id": 58,
        "bucketName": "취미222",
        "startDate": "2021-03-21 00:00:00",
        "endDate": "2021-05-05 00:00:00",
        "bucketState": "1",
        "categoryId": 0
      },
      {
        "id": 85,
        "bucketName": "버킷리스트 제목",
        "startDate": "2021-03-21 00:00:00",
        "endDate": "2021-05-05 00:00:00",
        "bucketState": "3",
        "categoryId": 0
      },
      {
        "id": 92,
        "bucketName": "버킷리스트 제목",
        "startDate": "2021-03-21 00:00:00",
        "endDate": "2021-05-05 00:00:00",
        "bucketState": "3",
        "categoryId": 0
      }
    ]
  }
}
```

2. 친구가 아닌 사용자 페이지 조회 
```
사용자 정보, isFriend=false, 버킷 수, 친구 수, 북마크 리스트(북마크 수 포함)를 응답합니다.
```

```json
{
  "status": 200,
  "message": "사용자페이지 정보입니다.",
  "data": {
    "user": {
      "id": 7,
      "email": "test2@naver.com",
      "nickname": "테스트2",
      "createdDate": "2021-05-01 08:35:37",
      "intro": "테스트다",
      "profileUrl": "123123",
      "socialType": null,
      "socialId": null
    },
    "friendCount": 0,
    "bucketCount": 0,
    "bookmark": {
      "bookmarkList": [],
      "bookMarkCount": 0
    },
    "isFriend": false
  }
}
```

3. 마이 페이지인 경우 (마이 페이지 조회 API와 동일합니다.)
```json
{
  "status": 200,
  "message": "마이페이지 정보입니다.",
  "data": {
    "user": {
      "id": 7,
      "email": "test2@naver.com",
      "nickname": "테스트2",
      "createdDate": "2021-05-01 08:35:37",
      "intro": "테스트다",
      "profileUrl": "123123",
      "socialType": null,
      "socialId": null
    },
    "friendCount": 0,
    "bucketCount": 0,
    "bookmark": {
      "bookmarkList": [],
      "bookMarkCount": 0
    }
  }
}
```

#### ㅤ
### < Fail >

- 존재하지 않는 사용자 조회
```json
{
  "message": "User is not Exist",
  "status": 400,
  "errors": [],
  "code": "M003"
}
```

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
  "message": "User is not Exist",
  "status": 400,
  "errors": [],
  "code": "M003"
}
```

