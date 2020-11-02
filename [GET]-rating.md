**URL**

/api/rating/getRating?user_idx=1&recipe_idx=1

**RESPONSE**

| key | type | description | remark |
|-----|------|-------------|--------|
| user_idx | **int** |  |  |
| recipe_idx | **int** |  |  |
| rating | **int** |  |  |
| rateDate | str |  |  |

**RESPONSE BODY**

```
{
    "res_State": "success_get_rating",
    "res_Msg": "평점을 성공적으로 가져왔습니다.",
    "res_Data": [
        {
            "user_idx": 1,
            "recipe_idx": 1,
            "rating": 3,
            "rateDate": "0000-00-00"
        }
    ]
}
```