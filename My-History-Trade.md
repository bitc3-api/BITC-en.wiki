### My History Trade

1. Request Description: Get real-time data of my historical transactions

2. Request address: /api/w/orders/histories

3. Request Type: POST

4. Request parameters:

| Name | Type | Must lose | Description|
| :--- | :--- | :--- | :--- |
|start|Number|Non-transfer|Page load, default 0|
|limit|Number|Non-transfer|How many data per page, default 10|
|currencyName|string|must|currency name|

5. Request example
````
# request
  POST https://api.bitc3.com/api/w/orders/histories
  Header version:01
  Body   access_token=d1a77011-988b-4dd0-8443-dc0345713679&start=0&limit=10&currencyName=ETH_BTC
````
6. Return value description:

| Name | Type | Description |
| :--- | :--- | :--- |
|success|Boolean|Request success or not|
|ret|string|corresponding code|
|msg| string | prompt information|
|pageNumber|integer|current page count|
|pageSize|integer|number per page|
|startIndex|integer|start index|
|totalPage|Integer|Total Pages|
|totalCount|integer|total number of records|
|price|string|price|
|num|string|quantity|
|fee|string|handling fee|
|type|string|type buy (buy) sell (sell)|
|pairName|string|currency pair name|
|turnover|string|transaction amount|
|nowTime|13-bit timestamp|transaction time|

7. Response Example:

```
# response
{
"success": true,
"ret": "200",
"msg": "Query succeeded",
"data": {
      "pageNumber": 1,
      "pageSize": 10,
      "startIndex": 0,
      "totalPage": 1,
      "totalCount": 1,
      "data": [{
           "price": "0.0000084",
           "num": "0.9",
           "fee": "0.00000002",
           "type": "sell",
           "pairName": "ETH_BTC",
           "turnover": "0.00000756",
           "nowTime": 1533095757621
       }],
       "navigatePages": 1,
       "navigatepageNums": [1]
     }
}
```