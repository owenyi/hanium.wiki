**URL**

api/user/signin


**REQUEST**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|id|str|아이디||
|pw|str|비밀번호||
|token|str|기기토큰||

**REQUEST BODY**

```
{
    "id" : "email@google.com",
    "pw" : "12345678"
    "token" : ""
}
```


**RESPONSE BODY**

실패
``````
{
    "res_State": "invalid_data",
    "res_Msg": "잘못된 아이디 혹은 잘못된 비밀번호입니다."
}

``````



성공


``````
{
    "res_State": "success",
    "res_Msg": "로그인 되었습니다.",
    "res_Data": [
        {
            "idx": "14",
            "id": "email@gmail.com",
            "nickName": "temp",
            "userName": "",
            "memNum": "4",
            "token": "undefined",
            "fstLoginDatetime": "2020-08-15 14:16:30",
            "lstLoginDatetime": "2020-08-15 14:30:52"
        }
    ]
}

``````