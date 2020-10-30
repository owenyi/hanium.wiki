**URL**

/api/ingredients/searchIngredients?keyword=

**RESPONSE**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|idx|**int**|||
|name|str|||


**RESPONSE BODY**

keyword=부추
```
{
    "res_State": "success_search_ingredients",
    "res_Msg": "식재료를 성공적으로 검색했습니다.",
    "res_Data": [
        {
            "idx": 117,
            "name": "솔부추"
        },
        {
            "idx": 236,
            "name": "부추"
        }
    ]
}
```
