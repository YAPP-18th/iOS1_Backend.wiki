
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /api/v2/buckets| 버킷 홈 화면 조회 |


<br>


![스크린샷 2021-05-30 오후 10 04 56](https://user-images.githubusercontent.com/45676906/120105242-12852100-c193-11eb-98e1-4d47a6bc5716.png)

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
| state     | 버킷리스트 1(전체), 2(예정), 3(진행 중), 4(완료), 5(실패)  |
| catogory  | 1(전체), 2(여행), 3(취미), 4(소유), 5(재정), 6(건강) 7(목표), 8(조직), 9(봉사), 10(기타) |
| sort      | 1(작성 순), 2(가나다 순) | 


```
Default 요청 예시
http://{{base_url}}/api/v2/buckets?state=1&category=1&sort=1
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
                "categoryId": 1,
                "fin": true,
                "bookmark": true
            },
            {
                "id": 2,
                "bucketName": "취뽀 성공하기",
                "startDate": "2021-02-02 00:00:00",
                "endDate": "2021-03-05 00:00:00",
                "bucketState": "1",
                "categoryId": 6,
                "fin": true,
                "bookmark": true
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

