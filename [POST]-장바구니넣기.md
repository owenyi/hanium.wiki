**URL**

api/ingredients/insertRefrigerator


**REQUEST**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|user_idx|**int**|||
|ingredients_idx|**int**|||
|buyDate|str|||

**REQUEST BODY**

```
{
    "user_idx" : 6,
    "ingredients_idx" : 13,
    "buyDate" : "2020-08-21"
}
```


**RESPONSE BODY**

실패
```
{
    "res_State": "sql_error",
    "res_Msg": "잠시 후에 시도해주세요."
}
```

성공
```
{
    "res_State": "success",
    "res_Msg": "냉장고에 성공적으로 넣었습니다."
}
```

