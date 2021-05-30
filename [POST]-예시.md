
| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| POST    | /users/signup| 회원가입  |


<br>


![스크린샷 2020-12-10 오후 11 02 15](https://user-images.githubusercontent.com/45676906/101781914-bfafa280-3b3b-11eb-9875-cb40c720f658.png)

### ㅤ
## Request Header

```json
{
    "Content-Type": "application/json"
}
```

### ㅤ
## Request Body

```json
{
    "nickName": "Gyunny",
    "whaleName": "남궁고래",
    "deviceToken": "sdsdsdsdadqwda"
}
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

