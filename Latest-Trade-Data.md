### Latest Trade Data

1. Interface Description: Get my latest transaction real-time data

2. Request address: /api/01/w/markets/deals/{symbol}

3. Request Type: POST

4. Request parameters:

| Name | Type | Must lose | Description|
| :--- | :--- | :--- | :--- |
| ${path}| String | Must be Transmitted | Currency Pair Name (Example: ETH_BTC) |

5. Request example
````
# request
   POST https://api.bitc3.com/api/w/markets/deals/ETH_BTC
   Header version:01
````
6. Return value description:

| Name | Type | Description |
| :--- | :--- | :--- |
| success | Boolean | Request success or failure |
| ret | string | response code |
| msg | String | Tips |
|addTime|string|transaction time|
|money|string|amount|
|price|string|price|
|num|string|quantity|
|type|string|type buy (buy) sell (sell)|

7. Response Example:
```
# response
{
   "success": true,
   "ret": "200",
   "msg":"",
   "data":[
     {
      "addTime": "18:08:35",
      "money": "0.536317",
      "price": "1.536725",
      "num": "0.349",
      "type": "buy"
     }
   ]
｝
```