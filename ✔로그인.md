## 로그인

| 메소드 | 경로 | 설명 |
| :----: | :---: | :---: |
| POST | /user/login | 로그인 |

### 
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
  "email": "example@gmail.com",
  "password": "password1234"
}
```


#### ㅤ
## Response

### < Success >
```json
{
  "status": 200,
  "message": "로그인 성공"
}
```

#### ㅤ
### < Fail >

- 로그인 실패
```json
{
  "status": 403,
  "message": "로그인 실패"
}
```

- 서버 에러
```json
{
  "status": 500,
  "message": "서버 에러"
}
```