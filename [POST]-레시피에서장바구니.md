**URL**

api/recipe/postRecipeToBasket


**REQUEST**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
| user_idx | **int** |||
| recipe_idx | **int** |||

**REQUEST BODY**

```
{
    "user_idx": 1,
    "recipe_idx":1
}
```


**RESPONSE BODY**

```
{
    "res_State": "success",
    "res_Msg": "성공적으로 등록되었습니다."
}
```

