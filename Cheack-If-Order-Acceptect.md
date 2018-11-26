### Cheack If Order Acceptect

1. Interface description: According to the information (order id) returned when the order is placed, the user corresponding order information is obtained. If there is data in the data, the query is successful.

2. Request address: /api/w/orders/state

3. Request Type: POST

4. Request parameters:

| Name | Type | Must lose | Description|
| :--- | :--- | :--- | :--- |
|id|string|must|order id, can be returned through the order interface|

5. Request example
````
# request
  POST https://api.bitc3.com/api/w/orders/state
  Headers version:01
  Body access_token=d1a77011-988b-4dd0-8443-dc0345713679&id=f3911234a0f294690f53263d
````

6. Return value description:

| Name | Type | Description |
| :--- | :--- | :--- |
|success|Boolean|Request success or not|
|ret|string|corresponding code|
|msg| string | prompt information, prompt order status, status: revoked, not filled, part of the deal, has been completely sold |
|data| |Data|
|orderId| Integer|Order id|
|pairNames|String|Delegated currency pair name|
|type|string|delegation type (buy) |
|price|string|price|
|num|string|quantity|
|tradeNum|String|Number of transactions|
|closing|string|currency rate|
|addTime|13 bit timestamp|delegation time|

7. Response  Example:
````
#response
{
    "success": true,
    "ret": "200",
    "msg": "completely closed",
    "data": {
        "closing": "100%",
        "addTime": 1536323721051,
        "orderId": 123,
        "price": "0.0002",
        "num": "1",
        "tradeNum": "1",
        "pairNames": "ETH_BTC",
        "type": "buy",
    }
}
````