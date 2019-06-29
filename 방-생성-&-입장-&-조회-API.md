## Create Room
- **End point: POST /api/v1/register/room**
- Request header

| key | value |
|:---:|:-----:|
| X-Authorization | askdnfoas39203ejransoi9qwf |

- Request body
```json
{
  "name": "망나니들 모임",
  "code": "dkaf931",
  "expires_date": "2020-01-01"
}
```

- Http status code: 201
- Request body
```json
{
  "result": {
    "code": 201,
    "msg": "방 생성 성공",
    "data": {
      "id": 1,
      "title": "망나니들 모임",
      "expires_date": "2020-01-01",
      "url": "",
      "participant": [{"id": 1, "username": "한태웅", "image_code": 1}]
    }
  }
}
```

## Join Room
- **End point: GET /api/v1/join/room/{id}**
- Request header

| key | value |
|:---:|:-----:|
| X-Authorization | askdnfoas39203ejransoi9qwf |

- Http status code: 200
- Response body
```json
{
  "result": {
    "code": 200,
    "msg": "방 입장 성공",
    "data": {
      "id": 1,
      "title": "망나니들 모임",
      "expires_date": "2020-01-01",
      "url": "",
      "participant": []
    }
  }
}
```

## Retrieve Room Detail
- **End point: GET /api/v1/room/{id}**
- Request header

| key | value |
|:---:|:-----:|
| X-Authorization | askdnfoas39203ejransoi9qwf |

- Http status code: 200
- Request body
```json
{
  "result": {
    "code": 200,
    "msg": "조회 성공",
    "data": {
      "id": 1,
      "title": "망나니들 모임",
      "expires_date": "2020-01-01",
      "url": "",
      "participant": []
    }
  }
}
```

## Retrieve Room List
- **End point: GET /api/v1/room/list**
- Request header

| key | value |
|:---:|:-----:|
| X-Authorization | askdnfoas39203ejransoi9qwf |

- Request param

| key | value | description |
|:---:|:-----:|:-----------:|
| param1 | value1 | ... |
| param2 | value2 | ... |
| param3 | value3 | ... |

- Http status code: 200
- Request body
```json
{
  "result": {
    "code": 200,
    "msg": "조회 성공",
    "data": [
      {
        "id": 1,
        "title": "망나니들 방",
        "expires_date": "2020-01-01"
      },
      {
        "id": 2,
        "title": "프렌또 방",
        "expires_date": "2020-01-01"
      }
    ]
  }
}
```

## Matching Start
- **End point: POST /api/v1/matching**
- Request header

| key | value |
|:---:|:-----:|
| X-Authorization | askdnfoas39203ejransoi9qwf |

- Request body
```json
{
  "room_id": 1,
  "participant_id": [1, 2, 3, 4]
}
```

- Response body
```
{
  "result": {
    "code": 200,
    "msg": "매칭 성공",
    "data": {
      "room_id": 1,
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
}
```