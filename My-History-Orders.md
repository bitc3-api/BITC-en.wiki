### My History Orders

1. Request Description: Get real-time data from my history, that is, get the delegate that the user has revoked or completed.

2. Request address: /api/w/orders/entrust/histories

3. Request Type: POST

4. Request parameters:

| Name | Type | Must lose | Description|
| :--- | :--- | :--- | :--- |
|start|Number|Non-transfer|Page load, default is 0|
|limit|Number|Non-transfer|How many data per page, the default is 10|
|currencyName|string|not necessarily lose|default query all currency pairs|
|status|string|must|order status, revocation: -1, full transaction 2|

5. Request example
````
#request
  POST https://api.bitc3.com/api/w/orders/entrust/histories
  Headers: version=01
  Body:access_token=d1a77011-988b-4dd0-8443-dc0345713679&start=0&limit=10&currencyName=ETH_BTC&status=2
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
|closing|string|currency rate|
|addTime|13 bit timestamp|delegation time|
|price|string|price|
|num|string|quantity|
|tradeNum|String|Number of transactions|
|pairNames|String|Delegated currency pair name|
|type|string|delegation type (buy buy sellsell)|
|navigatePages|Integer|Navigation Page Numbers|
|navigatepageNums|Array|All Navigation Page Numbers|

7. Response Example:

```
#response
{
  "success": true,
  "ret": "200",
  "msg": "Querywassuccessful",
  "data":{
    "pageNumber": 1,
    "pageSize": 10,
    "startIndex": 0,
    "totalPage": 1,
    "totalCount": 1,
    "data":[
        {
          "closing": "100%",
          "addTime": 1537314757499,
          "price": "0.0002",
          "num": "1",
          "tradeNum": "1",
          "pairNames": "ETH_BTC",
          "type": "buy",
          }
      ],
    "navigatePages": 1,
    "navigatepageNums":[1]
    }
  }
```