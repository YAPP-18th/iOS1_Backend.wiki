| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| GET    | /api/v2/users/nickname-check?nickname=닉네임 | 닉네임 존재 여부 확인 |


<br>

<img width="300" src="https://user-images.githubusercontent.com/69340410/120183551-cf868480-c24a-11eb-859b-6932648f4b5c.png" />

### QueryString 설명

| Parameter | 설명                                       |
| --------- | ------------------------------------------|
| nickname     | 확인하려는 닉네임  |


```
요청 예시
http://{{base_url}}/api/v2/users/nickname-check?nickname=ayoung
```

#### ㅤ
## Response
### < Success >
- 닉네임 사용 가능한 경우
```json
{
  "status": 200,
  "message": "사용가능한 닉네임 입니다.",
  "data": null
}
```

- 닉네임 사용 불가인 경우(중복)
```json
{
  "message": "NickName is Duplication",
  "status": 400,
  "errors": [],
  "code": "M004"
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