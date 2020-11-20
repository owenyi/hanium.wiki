**URL**
/api/basket/getBasket?user_idx=1

**RESPONSE**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|user_idx|**int**|||
|ingredients_idx|**int**|||
|ingredients_name|str|||


**RESPONSE BODY**



```
{
    "res_State": "success_get_ingredients",
    "res_Msg": "장바구니를 성공적으로 가져왔습니다.",
    "res_Data": [
        {
            "user_idx": 1,
            "ingredients_idx": 1,
            "ingredients_name": "계란"
        },
        {
            "user_idx": 1,
            "ingredients_idx": 15,
            "ingredients_name": "두부"
        },

        ...

    ]
}
```
