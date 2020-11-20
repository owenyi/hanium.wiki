**URL**

**:5000**/api/crawling/getSSG?keyword=감자

**RESPONSE**

| key | type | description | remark |
| --- | ---  | ----------- | ------ |
|image|str|||
|link|str|||
|name|str|||
|price|str|||


**RESPONSE BODY**

```
[
    {
        "image": "http://item.ssgcdn.com/14/48/65/item/0000009654814_i1_232.jpg",
        "link": "http://www.ssg.com//item/itemView.ssg?itemId=0000009654814&siteNo=6001&salestrNo=2034&tlidSrchWd=감자&srchPgNo=1&src_area=ssglist",
        "name": "감자 100g",
        "price": "298"
    },
    {
        "image": "http://item.ssgcdn.com/67/10/70/item/1000031701067_i1_232.jpg",
        "link": "http://www.ssg.com//item/itemView.ssg?itemId=1000031701067&siteNo=6001&salestrNo=6005&tlidSrchWd=감자&srchPgNo=1&src_area=ssglist&advertBidId=1000507981&advertExtensTeryDivCd=10",
        "name": "2020년 햇 수미감자 3kg/ 5kg",
        "price": "6,900"
    },

    ...

    {
        "image": "http://item.ssgcdn.com/10/58/95/item/2097000955810_i1_232.jpg",
        "link": "http://www.ssg.com//item/itemView.ssg?itemId=2097000955810&siteNo=7009&salestrNo=2449&tlidSrchWd=감자&srchPgNo=1&src_area=ssglist",
        "name": "[푸릇] 무농약 친환경 햇감자 2kg(기획용)",
        "price": "7,180"
    }
]
```
