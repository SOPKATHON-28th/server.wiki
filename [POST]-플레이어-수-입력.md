[POST] 플레이어 수 입력
=====
URL : 13.59.52.111:5000/api/penalty
### 요청 헤더
```
Content-Type: application/json
```

### 요청 바디
| key | 설명 | 타입 | 비고 |
|---|:---:|:---:|---:|
| `player` | 입력된 플레이어 수 | `Number` | NOT-NULL |



### 응답 바디
| key | 설명 | 타입 | 비고 |
|---|:---:|:---:|---:|
| `success` | 성공 여부 | `Boolean` |  |
| `message` | 성공 상세 메세지 | `String` |  |
| `player` | 플레이어 수 | `Number` |  |


#### 성공
```
{
    "status": 200,
    "success": true,
    "message": "로그인 성공.",
    "data": {
        "email": "홍길동@naver.com",
        "password": "어쩌구",
        "userName": "저쩌구"
    }
}
```

#### 실패
 - Request null values (email, password 값이 들어오지 않음)
```
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
```

 - miss matched password (비밀번호 불일치)
```
{
    "status": 400,
    "success": false,
    "message": "비밀번호가 일치하지 않습니다"
}
```

 - 서버 내부 에러
```
{
    "status": 500,
    "success": false,
    "message": "로그인 실패."
}
```