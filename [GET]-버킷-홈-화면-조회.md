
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
| state     | 버킷리스트 1(전체), 2(예정), 3(진행 중), 4(완료)  |
| catogory  | 1(전체), 2(여행), 3(취미), 4(소유), 5(재정), 6(건강) 7(목표), 8(조직), 9(봉사), 10(기타) |
| sort      | 1(작성 순), sortId = 2(가나다 순) | 


```
Default 요청 예시
http://{{base_url}}/shops?order=기본&location=전체

특정 지역, 정렬 조건 선택 예시
http://{{base_url}}/shops?order=찜&location=강남구
```


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "message": "회원가입 성공입니다",
    "data": {
        "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4IjoxNCwiaWF0IjoxNjA3NjA3NzY5LCJleHAiOjE2MDc2MTg1NjksImlzcyI6InByYWlzZSJ9.Z8KojP0Zd6hnIYibBJ6DCRHSI4pazPBC7cTLVbm6WEg",
        "refreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VySWR4IjoxNCwiaWF0IjoxNjA3NjA3NzY5LCJleHAiOjE2MDgyMTI1NjksImlzcyI6InByYWlzZSJ9.YmdeI8p6lDXOwEyTtHVjMM0w_o2GkerNpwOZvkShg0c"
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

- 닉네임 중복 
```json
{
    "status": 400,
    "message": "닉네임이 존재합니다."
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

