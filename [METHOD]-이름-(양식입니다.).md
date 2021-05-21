[METHOD] 이름
=====

### 요청 헤더
```
Content-Type: application/json
token: token
```

### 요청 바디
| key | 설명 | 타입 | 비고 |
|---|:---:|:---:|---:|
| `key` | 설명 | `타입` | 비고란 |


### 응답 바디
| key | 설명 | 타입 | 비고 |
|---|:---:|:---:|---:|
| `key` | 설명 | `타입` | 비고란 |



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
 - 원인은 여기에 작성
```
{
    "status": 400,
    "success": false,
    "message": "필요한 값이 없습니다."
}
```

 - 원인은 여기에 작성
```
{
    "status": 500,
    "success": false,
    "message": "로그인 실패."
}
```