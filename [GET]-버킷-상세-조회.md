| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| GET    | /api/v2/buckets/{bucketId} | 버킷 상세 조회 |


<br>

![스크린샷 2021-06-06 오후 12 43 50](https://user-images.githubusercontent.com/45676906/120911757-d8e97400-c6c4-11eb-9fb0-97b90822fb11.png)


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "accessToken": "access Token"
}
```

#### ㅤ
## Response
### < Success >
- 버킷 상세 조회
```json
{
    "status": 200,
    "message": "버킷 상세 조회 성공입니다",
    "data": {
        "bucket": {
            "id": 1,
            "bucketName": "규니",
            "createdDate": "2021-06-02 04:35:42",
            "endDate": "2020-02-02 00:00:00",
            "bucketState": 2,
            "categoryId": 2,
            "fin": true,
            "bookmark": true
        },
        "images": [
            {
                "imageUrl": "111"
            },
            {
                "imageUrl": "222"
            }
        ],
        "tags": [
            {
                "id": 1,
                "tagName": "태그1"
            }
        ],
        "bucketTimelines": [
            {
                "content": "2021-06-01 00:00:00",
                "modifiedDate": "2021-06-05"
            },
            {
                "content": "2021-06-01 00:00:00",
                "modifiedDate": "2021-06-05"
            }
        ]
    }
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