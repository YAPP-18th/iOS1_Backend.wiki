| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| PUT    | /api/v2/buckets| 버킷 수정 |

<br>

<img width="300" src="https://user-images.githubusercontent.com/69340410/120409035-1ed3ce80-c38b-11eb-902d-b98e42b2d090.png" />

## Request Header
```json
{
    "Content-Type": "application/json",
    "token": "[토큰]"
}
```

## Request Body
- 업뎃 전(업뎃하면 지울 예정)
```json
{
  "bucketName": "[버킷 이름]",
  "categoryId": 2,
  "content": "[버킷 내용]",
  "endDate": "2021-07-03",
  "imageList": [
    "https://~.png"
  ],
  "startDate": "2021-06-01",
  "state": 2,
  "tagList": [
    "태그1",
    "태그2",
    "태그3"
  ]
}
```

- 업뎃 예정
```json
{
  "bucketName": "[버킷 이름]",
  "bucketState": 2,
  "categoryId": 2,
  "content": "[버킷 내용]",
  "imageList": [
    "https://~.png"
  ],
  "endDate": "2021-06-01",
  "tagList": [
    "태그1",
    "태그2",
    "태그3"
  ]
}
```

### categoryId, bucketState 설명

| Key | 설명                                       |
| --------- | ------------------------------------------|
| bucketState     | 2(예정), 3(진행 중), 4(완료)  |
| categoryId  | 2(여행), 3(취미), 4(소유), 5(재정), 6(건강) 7(목표), 8(조직), 9(봉사), 10(기타) |



#### ㅤ
## Response
### < Success >
```json
{
  "status": 200,
  "message": "AccessToken, RefreshToken 발급합니다.",
  "data": {
    "accessToken": "[액세스 토큰]",
    "refreshToken": "[리프레시 토큰]",
    "accessExpiredAt": "2021-06-21 15:56:28",
    "refreshExpiredAt": "2021-06-30 19:56:28"
  }
}
```


#### ㅤ
### < Fail >

- 데이터베이스 에러
```json
{
    "status": 500,
    "message": "데이터베이스 오류입니다.",
    "data": null
}
```

- 서버 에러
```json
{
    "status": 500,
    "message": "서버 내부 에러입니다."
}
```