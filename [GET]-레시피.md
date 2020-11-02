**URL**

/api/recipe/getRecipe

**RESPONSE**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|idx|**int**|||
|title|str|||
|titleImage|str|||


**RESPONSE BODY**



```
{
    "res_State": "success_get_recipe",
    "res_Msg": "레시피 목록을 성공적으로 가져왔습니다.",
    "res_Data": [
        {
            "idx": 1,
            "title": "콩비지동그랑땡",
            "titleImage": "http://file.okdab.com/recipe/148299577268400131.jpg"
        },
    ...
}
```
