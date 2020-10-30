**URL**

/api/ingredients/getIngredients

**RESPONSE**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|idx|**int**|인덱스||
|name|str|식재료명||


**RESPONSE BODY**

```
{
    "res_State": "success",
    "res_Msg": "get_Ingredients_success",
    "res_Data": [
        {
            "idx": 1,
            "name": "정보 없음"
        },
        {
            "idx": 2,
            "name": "산마늘",
        },
        ...
    ]
}
    
```
