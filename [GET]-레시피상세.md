**URL**

/api/recipe/getRecipe?idx=1

**RESPONSE**

RECIPE

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|idx|**int**|||
|title|str|||
|titleImage|str|||
|summary|str|||
|cookingTime|str|||
|servings|str|몇인분||
|difficulty|str|난이도||
|user_idx|**int**|||
|regDatetime|datetime|등록일자||
|editDatetime|datetime|수정일자||

INGREDIENTS

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|ingredients_idx|**int**||클릭시 식재료로 넘어가게|
|name|str|||
|quantity|str|양||
|ingredientCategory|str|재료or양념?||

DESCRIPTION

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|descriptionNbr|**int**|||
|description|str|||
|image|str|||

**RESPONSE BODY**

```
{
    "res_State": "success_get_recipe",
    "res_Msg": "레시피 목록을 성공적으로 가져왔습니다.",
    "res_Data": {
        "recipe": [
            {
                "idx": 1,
                "title": "콩비지동그랑땡",
                "titleImage": "http://file.okdab.com/recipe/148299577268400131.jpg",
                "summary": "두부대신 콩비지를 넣어 만든 동그랑땡 맛도 좋아요!",
                "cookingTime": "30분이내",
                "servings": "3인분",
                "difficulty": "보통",
                "fk": "195453",
                "user_idx": 1,
                "regDatetime": "2020-07-26T15:00:00.000Z",
                "editDatetime": "2020-07-26T15:00:00.000Z"
            }
        ],
        "ingredients": [
            {
                "ingredients_idx": 1,
                "name": "계란",
                "quantity": "5개",
                "ingredientCategory": "주재료"
            },
            {
                "ingredients_idx": 2,
                "name": "전분",
                "quantity": "1/2T",
                "ingredientCategory": "주재료"
            },
            {
                "ingredients_idx": 3,
                "name": "부침가루",
                "quantity": "1/2T",
                "ingredientCategory": "주재료"
            },
            {
                "ingredients_idx": 4,
                "name": "소금",
                "quantity": "2t",
                "ingredientCategory": "주재료"
            },
            {
                "ingredients_idx": 5,
                "name": "후추",
                "quantity": "1/2t",
                "ingredientCategory": "주재료"
            },
            {
                "ingredients_idx": 6,
                "name": "참기름",
                "quantity": "1T",
                "ingredientCategory": "주재료"
            },
            {
                "ingredients_idx": 7,
                "name": "밀가루",
                "quantity": "2CUP",
                "ingredientCategory": "주재료"
            },
            {
                "ingredients_idx": 219,
                "name": "배추",
                "quantity": "2잎",
                "ingredientCategory": "주재료"
            },
            {
                "ingredients_idx": 8,
                "name": "호박",
                "quantity": "1/2개",
                "ingredientCategory": "주재료"
            },
            {
                "ingredients_idx": 156,
                "name": "대파",
                "quantity": "1대",
                "ingredientCategory": "주재료"
            },
            {
                "ingredients_idx": null,
                "name": "다짐육(돼지고기)",
                "quantity": "200g",
                "ingredientCategory": "주재료"
            },
            {
                "ingredients_idx": 9,
                "name": "콩비지",
                "quantity": "300g",
                "ingredientCategory": "주재료"
            },
            {
                "ingredients_idx": 10,
                "name": "다진마늘",
                "quantity": "1T",
                "ingredientCategory": "주재료"
            }
        ],
        "description": [
            {
                "descriptionNbr": 5,
                "description": "모양을 낸 반죽에 밀가루를 묻히고, 계란을 푼 계란물을 묻혀준다.",
                "image": "http://file.okdab.com/recipe/148299577271000135.jpg"
            },
            {
                "descriptionNbr": 4,
                "description": "동그랑땡 반죽을 동글납작하게 모양을 잡아준다.",
                "image": "http://file.okdab.com/recipe/148299577270600134.jpg"
            },
            {
                "descriptionNbr": 3,
                "description": "부침가루와 전분을 넣고 계란 1개를 넣어 반죽하듯 잘 섞어준다.",
                "image": "http://file.okdab.com/recipe/148299577270200133.jpg"
            },
            {
                "descriptionNbr": 2,
                "description": "볼에 콩비지와 고기, 다진 채소, 다진마늘, 후추, 소금, 참기름을 넣어준다.",
                "image": "http://file.okdab.com/recipe/148299577269600132.jpg"
            },
            {
                "descriptionNbr": 1,
                "description": "대파, 호박, 배추는 작게 다져준다.",
                "image": " "
            },
            {
                "descriptionNbr": 6,
                "description": "달궈진 팬에 기름을 두르고 옷을 계란물옷을 입힌 동그랑땡을 노릇하게 익혀준다.",
                "image": "http://file.okdab.com/recipe/148299577271500136.jpg"
            }
        ]
    }
}
```
