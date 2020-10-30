**URL**

api/user/signup


**REQUEST**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|id|str|아이디|이메일 형식|
|pw|str|비밀번호||
|pw2|str|비밀번호 확인||
|nickName|str|닉네임||
|userName|str|이름|NULL 허용|
|memNum|**int**|구성원 수||


**REQUEST BODY**

```
{
    "id" : "sangsoon@gmail.com",
    "pw" : "12345678",
    "pw2" : "12345678",
    "nickName" : "상순이",
    "userName" : "이상순",
    "memNum" : "2"
}
```


**RESPONSE BODY**

invalid ID(글자수 > 50, id = '' or 이메일X)
```
{
    "res_State": "id_is_invalid_form",
    "res_Msg": "올바른 이메일을 입력해주세요."
}
```

invalid PW(글자수 > 16 or 글자수 < 8)
```
{
    "res_State": "pw_is_invalid_form",
    "res_Msg": "올바른 비밀번호를 입력해주세요."
}
```

pw != pw2
```
{
    "res_State": "pw_do_not_match",
    "res_Msg": "비밀번호가 일치하지 않습니다."
}
```

invalid nickname(글자수 > 20 , nickName = '' or not nickNamePattern(=/[가-힣0-9a-zA-Z]/))
```
{
    "res_State": "nickName_is_invalid_form",
    "res_Msg": "올바른 닉네임을 입력해주세요."
}
```

invalid userName(글자수 > 10 or not userNamePattern(=/[가-힣]]/))
```
{
    "res_State": "userName_is_invalid_form",
    "res_Msg": "올바른 이름을 입력해주세요."
}
```

duplicate id
```
{
    "res_State": "email_is_already_used",
    "res_Msg": "사용중인 이메일 입니다."
}
```

duplicate nickname
```
{
    "res_State": "nickname_is_already_used",
    "res_Msg": "사용중인 닉네임 입니다."
}
```

seccess
```
{
    "res_State": "success",
    "res_Msg": "회원가입을 축하드립니다."
}
```

