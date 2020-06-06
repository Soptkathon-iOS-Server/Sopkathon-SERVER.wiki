| 메소드 | 경로 | 설명 |
| :----: | :---: | :---: |
| GET | /users/:id | 사용자가 본 영화 정보 출력(메인화면) |

ex) users/qwerty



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
                "idx": INT,
                "name": STRING,
                "content": STRING,
                "summary": STRING,
                "runningtime": STRING,
                "year": INT
          }
    ]
}
```

### < Success >
```json
{
    "status": 200,
    "success": true,
    "data": [
        [
            {
                "idx": 1,
                "name": "test",
                "content": "test",
                "summary": "est",
                "runningtime": 323,
                "year": 1992
            }
        ],
        [
            {
                "idx": 2,
                "name": "test2",
                "content": "test2",
                "summary": "test2",
                "runningtime": 324,
                "year": 1993
            }
        ]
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