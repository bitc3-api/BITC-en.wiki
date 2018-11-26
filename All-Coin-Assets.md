### All Coin Assets

1. Interface Description: Get real-time data on coin wallet assets

2. Request address: /api/w/assets/coin

3. Request Type: POST

4. Request parameters:

| Name | Type | Requirements | Description |
| :--- | :--- | :--- | :--- |

5. Request example
````
# request
  POST https://api.bitc3.com/api/w/assets/coin
  Headers version=01
  Body access_token=d1a77011-988b-4dd0-8443-dc0345713679
````
6. Return value description:

| Name | Type | Description |
| :--- | :--- | :--- |
|success|Boolean|Request success or not|
|ret|string|corresponding code|
|msg| string | prompt information|
|data| string |data|
|assetName| String | Currency Name|
|num|string|available quantity|
|frozenNum|string|freeze quantity|
|caculateTotalAsset|string|wallet asset total collection|
|num|string|wallet total assets|
|USD|String|The total assets of the wallet are converted into US dollars|
|CNY|String|The total assets of the wallet are converted into US dollars|

7. Response Example:

```
# response
{
    "success": true,
    "ret": "200",
    "msg": "Query succeeded",
    "data": {
        "data": [
            {
                "num": "77.98",
                "assetName": "BTC",
                "rrozenNum": "22.008"
            }
        ],
        "caculateTotalAsset": {
            "USD": "220195.36836783",
            "num": "34.78273409",
            "CNY": "1533682.76021974"
        }
    }
}
```