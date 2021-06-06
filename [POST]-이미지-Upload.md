| 메소드 | 경로                                        | 설명      |
| ------ | ---------------------------- | --------- |
| POST    | /api/v2/images| 이미지 리스트 업로드|

<br>

## Request Header
```json
{
    "Content-Type": "multipart/form-data",
    "accessToken": "[토큰]"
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
파일명은 userId + [랜덤값] + originFileName 으로 저장됩니다.
```json
{
    "status": 200,
    "message": "이미지 업로드 성공입니다.",
    "data": [
        "https://~.amazonaws.com/~/6-ee5c9f3c-0699-47a6-a794-70d8a0bfdc6f-buok_logo.png"
    ]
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