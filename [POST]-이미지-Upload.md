| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| POST    | /api/v2/images| 이미지 리스트 업로드|

<br>

## Request Header
```json
{
    "Content-Type": "multipart/form-data",
    "token": "[토큰]"
}
```

## Request Body
```
form-data file로 전송 
key는 image로 설정 
```
#### Postman 예시
<img width="700" src="https://user-images.githubusercontent.com/69340410/120764419-14fcc780-c553-11eb-99ad-efb1de531eee.png" />
 

#### ㅤ
## Response
### < Success >
응답 Body에서 data에 해당 이미지 url 리스트를 반환합니다.
```json
{
    "status": 200,
    "message": "이미지 업로드 성공입니다.",
    "data": [
        "https://~"
    ]
}
```


#### ㅤ
### < Fail >

- key 이름 잘못된 경우
업데이트 예정
```json
{
    "message": "Server Error",
    "status": 500,
    "errors": [],
    "code": "C004"
}
```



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