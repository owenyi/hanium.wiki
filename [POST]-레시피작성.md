**URL**

api/recipe/postRecipe


**REQUEST**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
| recipe | **array** |||
| ingredients | **array** |||
| description | **array** |||
| titleImage | img |||
| descriptionImage | img |||
| descriptionImageChk | **array** |||

recipe


| key | type | description | remark |
| --- | ---  | ----------- | ------ |
| title | str |||
| summary | str |||
| cookingTime | str |||
| servings | str |||
| difficulty | str |||
| user_idx |**int**|||

ingredients


| key | type | description | remark |
| --- | ---  | ----------- | ------ |
| ingredients_idx | str |||
| name | str |||
| quantity | str |||
| ingredientCategory | str |||

description

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
| descriptionNbr | str ||
| description | str ||




**REQUEST BODY**

```
{
"recipe":[
          {
            "title":"계란후라이",
            "summary":"너무 쉬워요~",
            "cookingTime":"5분 이내",
            "servings":"1명",
            "difficulty":"누구나",
            "user_idx":1
          }],

"ingredients":[
              {
                  "ingredients_idx":"1",
                  "name":"계란",
                  "quantity":"1개",
                  "ingredientCategory":"주재료"
              },
              {
                  "ingredients_idx":"43",
                  "name":"식용유",
                  "quantity":"1/2T",
                  "ingredientCategory":"부재료"
              },
              {
                  "ingredients_idx":"4",
                  "name":"소금",
                  "quantity":"1꼬집",
                  "ingredientCategory":"주재료"
              }
              ],

"description":[
              {
                  "descriptionNbr":1,
                  "description":"후라이팬에 식용유를 두른다"
              },
              {
                  "descriptionNbr":2,
                  "description":"계란을 올리고 소금을 고루 뿌린다."
              },
              {
                  "descriptionNbr":3,
                  "description":"익힌다"
              }]
"titleImage":(이미지),
"descriptionImage":(이미지),
"descriptionImage":(이미지),
"descriptionImageChk":[0, 1, 1]
}
```


**RESPONSE BODY**

```
{
    "" : "",
}
```

