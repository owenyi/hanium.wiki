**URL**

/api/rating/postrating?user_idx=6

**REQUEST**

| key | type | description | remark |
|-----|------|-------------|--------|
| user_idx | **int** |  |  |
| recipe_idx | **int** |  |  |
| rating | **int** |  |  |

**REQUEST BODY**

```
{
    "user_idx" : 6,
    "recipe_idx" : 13,
    "rating" : 4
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
    "res_Msg": "평점이 등록되었습니다."
}
```