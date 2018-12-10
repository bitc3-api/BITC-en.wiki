### Order Record

1. Interface Description: Get real-time data of my delegate record

2. Request address: /api/w/markets/depth/{symbol}

3. Request Type: POST

4. Request parameters:

| Name | Type | Must lose | Description|
| :--- | :--- | :--- | :--- |
|${path}|String Type|Must | Currency Pair Name (ETH_BTC)|

5. Request example
```
# request
  POST https://api.bitc3.com/api/w/markets/depth/ETH_BTC
  Headers: version:01
```
6. Return value description:

| Name | Type | Description |
| :--- | :--- | :--- |
| success| Boolean | Request success or failure|
| ret| string | corresponding code|
| msg| string | prompt information|
|addTime|string|transaction time|
|buyOrderList|Array|Buy Buy|
|sellOrderList|Array|Sell sell|
|price|string|price|
|num|string|quantity|

7. Response Example:
```
# response
{
  "success": true,
  "ret": "200",
  "msg":"",
  "data":[
  "buyOrderList": [
      {
      "price": "0.521743",
      "num": "1.946",
      }
    ],
    "sellOrderList": [
      {
        "price": "1.539656",
        "num": "1.397",
      }
    ]
  ]
```