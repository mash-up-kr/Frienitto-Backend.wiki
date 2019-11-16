## 회원가입 요청
- **End point: POST /api/v1/sign-up/**
- Header

| Key | Value |
|:---:|:-----:|
| X-Register-Token | 0C5992AE8ACC151C4C0A02F9B156F2C4 |

- Request body
```json
{
  "email": "torchlight.service@gmail.com",
  "name": "김횃불",
  "password": "password123",
}
```

- Http status code: 201
- Request body
```json
{
    "code": 201,
    "msg": "회원가입이 완료되었습니다.",
    "data": {
      "access_token": "AB172F88ACC151C4C0A02F9B156F2A4"
    }
}
```

## 로그인
- **End point: POST /api/v1/sign-in**
- Request body
```json
{
  "email": "torchlight.service@gmail.com",
  "password": "password123"
}
```

- Http status code: 204
- Response body
```json
{
    "code": 204,
    "msg": "로그인이 성공하였습니다.",
    "data": {
      "access_token": "AB172F88ACC151C4C0A02F9B156F2A4"
    }
}
```