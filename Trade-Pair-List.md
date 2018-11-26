### Trade Pair List (obtain market data)

1. Interface Description: Market currency pair and its quotation related information display

2. Request address: /api/w/markets/quotes

3. Request Type: POST

4. Request parameters:

| Name | Type | Must lose | Description|
| :--- | :--- | :--- | :--- |

5. Request example
````
# request
  POST https://api.bitc3.com/api/w/markets/quotes
  Headers: version=01
  Body:
````
6. Return value description:

| Name | Type | Description |
| :--- | :--- | :--- |
| success| Boolean | Request success or failure |
| ret| string | corresponding code |
| msg| string | prompt information |
| data| An array of string types | Get the data of the currency pairs in the market table |
| name| string | market name|
| latestPrice| string | latest transaction price|
| change24Hour| String | 24H increase |
| low24Hour| string | 24H minimum |
| buyFee| String | Buying Rate |
| minBuyFee| String | Minimum Buying Fee |
| latestPriceUSD| String | Latest Deal (USD)|
| latestPriceCNY| String | Latest Deal (RMB)|
| currencyNames| String | Currency Pair Name |
| high24Hour| string | 24H highest |
| volume24Hour| String | 24H Volume |
| sellFee| String | Selling Rate |
| minSellFee| String | Minimum Selling Fee |
| volumeCoin24Hour| String | 24H Turnover |

7.Response Example:
```
# response
{
  "success": true,
  "ret": "200",
  "msg": "Query succeeded",
  "data": {
    "marketList": [
      {
        "name": "USDT",
        "pair2List": [
          {
            "latestPrice": "0.0",
            "change24Hour": "0.0",
            "low24Hour": "0.0",
             "buyFee": "0.1",
             "minBuyFee": "0.0",
             "latestPriceUSD": "0.00",
             "latestPriceCNY": "0.00",
             "currencyNames": "ETH_USDT",
             "high24Hour": "0.0",
             "volume24Hour": "0.0",
             "minSellFee": "0.0",
             "sellFee": "0.1",
             "volumeCoin24Hour": "0.0"
          }
        ],
        "pairList": [
          {
            "latestPrice": "1",
            "change24Hour": "0",
            "low24Hour": "1",
            "buyFee": "0.2",
            "minBuyFee": "0.0",
            "latestPriceUSD": "0.00",
            "latestPriceCNY": "0.00",
            "currencyNames": "FUN_USDT",
            "high24Hour": "1",
            "volume24Hour": "0",
            "minSellFee": "0.0",
            "sellFee": "0.2",
            "volumeCoin24Hour": "0"
          }
        ]
      }
    ]
  }
}
```

### Trade Pair

1. Request Description: Get quote information for a certain currency pair in the market

2. Request Type: POST

3. Request address: /api/w/markets/quote

4. Request parameters:

| Name | Type | Must lose | Description|
| :--- | :--- | :--- | :--- |
| currencyName | String | Yes | Currency Pair Name |

5. Request example
````
# request
  POST https://api.bitc3.com/api/w/markets/quote
  Headers: version=01
  Body:currencyName=ETH_BTC
````

6. Return value description:

| Name | Type | Description |
| :--- | :--- | :--- |
| success| Boolean | Request success or failure |
| ret| string | corresponding code |
| msg| string | prompt information |
| data| An array of string types | Get the data of the currency pairs in the market table |
| latestPrice| string | latest transaction price|
| change24Hour| String | 24H increase |
| high24Hour| string | 24H highest |
| low24Hour| string | 24H minimum |
| volume24Hour| String | 24H Volume |
| volumeCoin24Hour| String | 24H Turnover |
| currencyNames| String | Currency Pair Name |
| latestPriceUSD| String | Latest Deal (USD)|
| latestPriceCNY| String | Latest Deal (RMB)|

7. Response Example:

```
# response
{
  "success": true,
  "ret": "200",
  "msg": "Query succeeded",
  "data": {
    "latestPrice": "0.510166",
    "change24Hour": "0.00",
    "high24Hour": "0.510166",
    "low24Hour": "0.510166",
    "volume24Hour": "2.618",
    "currencyNames": "ETH_BTC",
    "latestPriceUSD": "4200.98",
    "volumeCoin24Hour": "1.335615",
    "latestPriceCNY": "28508.45"
  }
}
```