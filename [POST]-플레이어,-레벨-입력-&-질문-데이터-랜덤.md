[POST] 플레이어 수 입력
=====
URL : 13.59.52.111:5000/api/player
### 요청 헤더
```
Content-Type: application/json
```

### 요청 바디
| key | 설명 | 타입 | 비고 |
|---|:---:|:---:|---:|
| `player` | 입력된 플레이어 수 | `Number` | NOT-NULL |
| `level` | 질문 레벨 선택 (1: 순한, 2: 매운) | `Number` | NOT-NULL |



### 응답 바디
| key | 설명 | 타입 | 비고 |
|---|:---:|:---:|---:|
| `success` | 성공 여부 | `Boolean` |  |
| `message` | 성공 상세 메세지 | `String` |  |
| `player` | 플레이어 수 | `Number` |  |
| `question` - `_id` | id값 | `String` |  |
| `question` - `title` | 질문 내용 | `String` |  |
| `question` - `level` | 질문 레벨 값 (1: 순한, 2: 매운) | `Number` |  |


#### 성공
```
{
    "status": 200,
    "success": true,
    "message": "레벨, 플레이어 수 입력 성공",
    "data": {
        "player": 2,
        "question": [
            {
                "_id": "60a920a0708bc4a7ceb614ba",
                "title": "양다리를 걸쳐본 적이 있나요? (세다리 벌칙면제)",
                "level": 2
            },
            {
                "_id": "60a920a0708bc4a7ceb614c1",
                "title": "시험 컨닝 해본 적 있나요?",
                "level": 2
            }
        ]
    }
}
```

#### 실패
 - 플레이어 수 오입력
```
{
    "status": 400,
    "success": false,
    "message": {
        "errors": [
            {
                "value": 1,
                "msg": "플레이어는 2~8명 사이로 입력해주세요.",
                "param": "player",
                "location": "body"
            }
        ]
    },
    "data": null
}
```