## 매칭 상세 정보
- **End point: GET /api/v1/matching-info/room/{id}**
- Request header

| key | value |
|:---:|:-----:|
| X-Authorization | askdnfoas39203ejransoi9qwf |

- Http status code : 200
- Response body
```
{
    "code": 200,
    "msg": "매칭 성공",
    "data": {
      "room_id": 1,
      "room_status: "MATCHED",
      "missions": [
        {
          "id": 1,
          "source_id": 1,
          "target_id": 3,
          "description": "사탕 사주기",
          "status": ?,
          "type": "USER"
        },
        {
          "id": 2,
          "source_id": 3,
          "target_id": 2,
          "description": "입에 발린 말 해주기",
          "status": ?,
          "type": "USER"
        },
        {
          "id": 3,
          "source_id": 2,
          "target_id": 1,
          "description": "머리 쓰다듬어 주는 척 하기",
          "status": ?,
          "type": "USER"
        }
      ]
    }
}