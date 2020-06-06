| 메소드 | 경로 | 설명 |
| :----: | :---: | :---: |
| GET | /movie | DB에 있는 모든 영화 정보 출력(검색 화면) |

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
    "data" :[
        {
            "name": STRING,
            "poster": STRING,
            "synop": STRING
        }
    ]
}
```

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "영화 목록 조회 성공",
    "data": [
        {
            "name": "올드보이",
            "poster": "http://~",
            "synop": "올드보이 줄거리"
        },
        {
            "name": "올드보이",
            "poster": "http://~",
            "synop": "올드보이 줄거리"
        },
        {
            "name": "올드보이",
            "poster": "http://~",
            "synop": "올드보이 줄거리"
        }
    ]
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