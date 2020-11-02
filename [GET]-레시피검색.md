**URL**

/api/recipe/searchRecipe?keyword=콩비

**RESPONSE**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|idx|**int**|||
|title|str|||


**RESPONSE BODY**

```
{
    "res_State": "success_search_recipe",
    "res_Msg": "레시피를 성공적으로 검색했습니다.",
    "res_Data": [
        {
            "idx": 1,
            "title": "콩비지동그랑땡"
        },
        {
            "idx": 481,
            "title": "콩비지찌개"
        }
    ]
}
```
