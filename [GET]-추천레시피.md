**URL**

/api/recipe/getRecommendedRecipe

**RESPONSE**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|recipe_idx|**Int**|||
|title|str|||
|titleImage|str|||
|priority|**int**|우선순위||


**RESPONSE BODY**

```
{
    "res_State": "success_get_ingredients",
    "res_Msg": "추천 레시피를 성공적으로 가져왔습니다.",
    "res_Data": [
        {
            "recipe_idx": 2,
            "title": "누드김밥",
            "titleImage": "http://file.okdab.com/recipe/148299332505800120.jpg",
            "priority": 1
        },
        {
            "recipe_idx": 6,
            "title": "배추만두",
            "titleImage": "http://file.okdab.com/recipe/148230648948900343.jpg",
            "priority": 1
        },

        ...

        {
            "recipe_idx": 536,
            "title": "오곡밥",
            "titleImage": "http://file.okdab.com/UserFiles/searching/recipe/000300.jpg",
            "priority": 2
        },
        {
            "recipe_idx": 537,
            "title": "나물비빔밥",
            "titleImage": "http://file.okdab.com/UserFiles/searching/recipe/000200.jpg",
            "priority": 2
        }
    ]
}
```
