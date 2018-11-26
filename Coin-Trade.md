### Coin Trade

1. Interface description: ordering (successful or not needs to be queried by the value in data)

2. Request address: /api/w/orders/trade

3. Request Type: POST

4. Request parameters:

| Name | Type | Must lose | Description|
| :--- | :--- | :--- | :--- |
| price|string|must|transaction price, please refer to the order limit for details|
| num|string|must|transaction number, details refer to order limit|
| type|string|must|transaction type, buy (buy) sell (sell)|
| currencyName|String|Must | Currency Pair Name|

5. Request example
````
# request
POST https://api.bitc3.com/api/w/orders/trade
Header version:01
Body   access_token=d1a77011-988b-4dd0-8443-dc0345713679&currencyName=ETH_BTC&num=2&price=200&type=buy
````
6. Return value description:

| Name | Type | Description |
| :--- | :--- | :--- |
|success|Boolean|Request success or not|
|ret|string|corresponding code|
|msg| string | prompt information|
|data| string |Query condition as interface "order status"|

7. Response Example:

```
# response
{
  "success": true,
  "ret": "200",
  "msg": "Submit successfully",
  "data": "f3911234a0f294690f53263d"
}
```