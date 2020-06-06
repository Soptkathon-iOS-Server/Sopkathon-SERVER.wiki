| 메소드 | 경로 | 설명 |
| :----: | :---: | :---: |
| GET | /users/:id | 사용자가 본 영화 정보 출력(메인화면) |

ex) users/qwerty
### 
## Request Header

```json
{
    "Content-Type": "application/json"
}
```


#### ㅤ
## Response

### < Response Datatype >
```json
{
    "status": 200,
    "success": true,
    "message": "프로필 조회 성공",
    "data" :[
        {
            "name": STRING,
            "poster": STRING
        }
    ]
}
```

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "프로필 조회 성공",
    "data": [
        {
            "name": "올드보이",
            "poster": "http://~"
        },
        {
            "name": "공범",
            "poster": "http://~"
        },
        {
            "name": "해빙",
            "poster": "http://~"
        }
    ]
}
```

#### ㅤ
### < Fail >

- 데이터 누락
```json
{
    "status": 500,
    "message": "서버 에러"
}
```