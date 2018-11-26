### Current Trade Pair Assets

1. Request Description: Get real-time data of current assets

2. Request address: /api/w/assets/present/{symbol}

3. Request Type: POST

4. Request parameters:

| Name | Type | Must lose | Description|
| :--- | :--- | :--- | :--- |
|${path}|String Type|Must | Currency Pair Name (ETH_BTC)|

5. Request example
````
# request
  POST https://api.bitc3.com/api/w/assets/present/ETH_BTC
  Headers：  version=01
  Body：     access_token=d1a77011-988b-4dd0-8443-dc0345713679
````

6. Return value description:

| Name | Type | Description |
| :--- | :--- | :--- |
|success|Boolean|Request success or not|
|ret|string|corresponding code|
|msg| string | prompt information|
|AssetBalance|String|Quantity|
|AssetFrozon|String|Freeze Quantity|
|name|string|currency name|

7.  Response Example:

```
# response
{
  "success": true,
  "ret": "200",
  "msg": "Query succeeded",
  "data":[{
      "AssetBalance": "100",
      "AssetFrozon": "10",
      "name": "BTC"
  }, {
      "AssetBalance": "100",
      "AssetFrozon": "10",
      "name": "ETH"
  }
    ]
}
```