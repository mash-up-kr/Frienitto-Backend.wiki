## Issue Code
- **End point: POST /api/v1/issue/code**
- Request body:
```json
{
  "receiver_info": "frienitto@gmail.com",
  "type": "EMAIL"
}
```

- Http status code: 202
- Request body
```json
{
  "result": {
    "code": 202,
    "msg": "인증 코드가 발송되었습니다."
  }
}
```

## Auth Code
- **End point: POST /api/v1/verify/code**
- Request body
```json
{
  "receiver_info": "frienitto@gmail.com",
  "type": "EMAIL",
  "code": "1293AS3"
}
```

- Http status code: 200
- Response body
```json
{
  "result": {
    "code": 200,
    "msg": "인증 성공",
    "result": {
      "register_token": "1203kdajfasdf"
    }
}
```