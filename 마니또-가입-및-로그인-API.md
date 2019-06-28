## Sign Up

- **End point: POST /api/v1/register/user**
- Request header

| key | value |
|:---:|:-----:|
| X-Register-Token | dalsji9123 |

- Request body
```json
{
  "username": "휴벗",
  "description": "망나니",
  "image_code": 1,
  "email": "frienitto@gmail.com",
  "password": "askjvzcv"
}
```
> image_code : 프로필 이미지에 매핑 될 코드

- Http status code: 201
- Response body
```json
{
  "result" :{
    "code": 201,
    "msg": "가입 완료",
    "data": {
      "username": "휴벗",
      "nickname": "닉넴 휴벗",
      "description": "망나니",
      "image_code": 1,
      "email": "frienitto@gmail.com"
    }
  }
}
```

## Sign In
- **End point: POST /api/v1/login**
- Request body
```json
{
  "email": "frienitto@gmail.com",
  "password": "askjvzcv"
}
```

- Http status code: 200
- Response body
```json
{
  "result": {
    "code": "200",
    "msg": "로그인 성공",
    "data": {
      "token": "askdnfoas39203ejransoi9qwf",
      "token_expires_date": "2021-01-01"
    }
  }
}
```