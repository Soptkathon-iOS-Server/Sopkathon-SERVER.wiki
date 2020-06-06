| 메소드 | 경로 | 설명 |
| :----: | :---: | :---: |
| GET | /movie:idx | 선택한 영화에 대한 정보 출력 |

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
    "data" :
        {
            "name": STRING,
            "poster": STRING,
            "summary": STRING
        }
}
```

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "영화 목록 조회 성공",
    "data":
        {
            "name": "올드보이",
            "poster": "http://~",
            "summary": "올드보이 줄거리"
        }
}
```

#### ㅤ
### < Fail >

- 서버 에러
```json
{
  "status": 500,
  "message": "서버 에러"
}
```