**URL**

api/basket/postBasketToRefrigerator


**REQUEST**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
| user_idx | str ||
| buyDate | str ||
| shopping_list | **array** ||

shopping_list

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
| ingredients_idx | **int** ||

**REQUEST BODY**

```
{
"user_idx":1,

"buyDate":"2020-10-24",

"shopping_list":[
              {
                  "ingredients_idx":"1"
              },
              {
                  "ingredients_idx":"43""
              },
              {
                  "ingredients_idx":"4"
              }
              ]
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
    "res_Msg": "성공적으로 등록되었습니다."
}
```

