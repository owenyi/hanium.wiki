**URL**

/api/IOT/getRefrigeratorImage?user_idx=1

**RESPONSE**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|images|str|||


**RESPONSE BODY**

```
{
    "res_State": "success_get_refrigerator_image",
    "res_Msg": "냉장고 내부를 성공적으로 가져왔습니다.",
    "res_Data": [
        {
            "images": "s3.ap-northeast-2.amazonaws.com/foot-bucket/refrigerator/2020-10-17_21:38:16jpg"
        }
    ]
}
```
