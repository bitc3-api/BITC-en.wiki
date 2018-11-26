### My Current Orders

1. Interface description: Get my current commissioned real-time data, that is, obtain the user's entrustment for pending orders and partial transactions.

2. Request address: /api/w/orders/entrust/presents

3. Request Type: POST

4. Request parameters:

| Name | Type | Must lose | Description|
| :--- | :--- | :--- | :--- |
|start|integer|not necessarily lose|page load, default 0|
|limit|Integer|Non-transfer|How many data per page, default 10|
|currencyName|String|yes|Currency pair name, for example: ETH_BTC|
|status|int|yes|order status，0-Pending order, 1-part transaction|

5.Request example
````
# request
  POST https://api.bitc3.com/api/w/orders/entrust/presents
  Header version:01
  #Body access_token=d1a77011-988b-4dd0-8443-dc0345713679&start=0&limit=10&currencyName=ETH_BTC&status=1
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
|closing|String|Bid rate|
|addTime|13 bit timestamp|delegation time|
|orderId|integer|order number|
|price|string|price|
|num|string|quantity|
|pairNames|String|Delegated currency pair name|
|type|string|delegation type (buy) |
|navigatePages|Integer|Navigation Page Numbers|
|navigatepageNums|Array|All Navigation Page Numbers|

7. Response Example:

```
# response
{
  "success": true,
  "ret": "200",
  "msg": "Querywassuccessful",
  "data":{
    "pageNumber": 1,
    "pageSize": 10,
    "startIndex": 0,
    "totalPage": 0,
    "totalCount": 0,
    "data":[
    {
        "closing": "0%",
        "addTime": 1532946374463,
        "orderId": 623550,
        "price": "0.8358252",
        "num": "0.3",
        "pairNames": "ETH_BTC",
        "type": "sell",
      }
      ],
    "navigatePages": 1,
    "navigatepageNums":[]
    }
  }
```