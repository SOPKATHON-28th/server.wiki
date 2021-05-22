[GET] 벌칙
=====
URL : 13.59.52.111:5000/api/penalty

### 요청 헤더
```
Content-Type: application/json
```

### 요청 바디
x


### 응답 바디
| key | 설명 | 타입 | 비고 |
|---|:---:|:---:|---:|
| `penaltyIdx` | 0-2 | `Int` | 0-2 랜덤값 리턴 |
| `img` | url | `String` | penaltyIdx에 해당하는 이미지 url 리턴 |




#### 성공
```
{
    "status": 200,
    "success": true,
    "message": "성공",
    "data": {
        "penaltyIdx": 3,
        "img": "https://soptkathonimage.s3.ap-northeast-2.amazonaws.com/images/origin/1621615503255.jpeg"
    }
}
```

#### 실패
 - 서버 내부 에러
```
{
    "status": 500,
    "success": false,
    "message": "ServerErr"
}
```