**URL**

/api/IOT/getTempHumi?user_idx=1

**RESPONSE**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|temperature|**float**|||
|humidity|**float**|||


**RESPONSE BODY**

```
{
    "res_State": "success_get_temp_humi",
    "res_Msg": "온습도를 성공적으로 가져왔습니다.",
    "res_Data": [
        {
            "temperature": 22.1,
            "humidity": 46.5
        }
    ]
}
```
