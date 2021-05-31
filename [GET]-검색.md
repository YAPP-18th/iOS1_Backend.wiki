
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /api/v2/search| 검색 |


<br>

![스크린샷 2021-05-31 오후 4 01 04](https://user-images.githubusercontent.com/45676906/120153220-6a6e6700-c229-11eb-8cec-35a7231b0fd9.png)


### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json",
    "token": "access Token"
}
```

### QueryString 설명

| Parameter | 설명                                       |
| --------- | ------------------------------------------|
| type     | my(마이북), user(유저), mark(북마크)  |
| keyword  | 검색 키워드 |


```
Default 요청 예시
http://{{base_url}}/api/v2/search?type=my&keyword=여행
```


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "message": "버킷 리스트 조회 성공입니다.",
    "data": {
        "buckets": [
            {
                "id": 1,
                "bucketName": "국내 한바퀴 돌아보기",
                "startDate": "2002-02-02 00:00:00",
                "endDate": "2021-02-05 00:00:00",
                "bucketState": "3",
                "categoryId": 1
            },
            {
                "id": 2,
                "bucketName": "취뽀 성공하기",
                "startDate": "2021-02-02 00:00:00",
                "endDate": "2021-03-05 00:00:00",
                "bucketState": "1",
                "categoryId": 6
            }
        ],
        "bucketCount": 2
    }
}
```

#### ㅤ
### < Fail >


- 데이터 누락 
```json
{
    "status": 400,
    "message": "필요한 값이 없습니다."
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
### ㅤ

