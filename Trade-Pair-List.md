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
| minTradeCap | String | Minimum order amount |
| latestPriceUSD| String | Latest Deal (USD)|
| latestPriceCNY| String | Latest Deal (RMB)|
| currencyNames| String | Currency Pair Name |
| high24Hour| String | 24H highest |
| minTradeNum|String |Minimum order quantity|
| volume24Hour| String | 24H Volume |
| minPrice | String | Minimum order price |
| sellFee| String | Selling Rate |
| minSellFee| int| Minimum Selling Fee |
| currencyDigitalNum| int| The next single largest decimal digit|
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
              "latestPrice": "1.0246",
              "change24Hour": "5023",
              "low24Hour": "0.02",
              "buyFee": 0.1,
              "minBuyFee": 0,
              "minTradeCap": "0.0001",
              "latestPriceUSD": "1.0265",
              "latestPriceCNY": "7.0183",
              "currencyNames": "BLZ_USDT",
              "high24Hour": "1.03",
              "minTradeNum": "2.999",
              "volume24Hour": "216288303.3726",
              "minPrice": "0",
              "minSellFee": 0,
              "currencyDigitalNum": 4,
              "sellFee": 0.1,
              "volumeCoin24Hour": "216288303.3726"
          }
        ],
        "pairList": [
          {
              "latestPrice": "1.0246",
              "change24Hour": "5023",
              "low24Hour": "0.02",
              "buyFee": 0.1,
              "minBuyFee": 0,
              "minTradeCap": "0.0001",
              "latestPriceUSD": "1.0265",
              "latestPriceCNY": "7.0183",
              "currencyNames": "FUN_USDT",
              "high24Hour": "1.03",
              "minTradeNum": "2.999",
              "volume24Hour": "216288303.3726",
              "minPrice": "0",
              "minSellFee": 0,
              "currencyDigitalNum": 4,
              "sellFee": 0.1,
              "volumeCoin24Hour": "216288303.3726"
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
| currencyDigitalNum| int| The next single largest decimal digit|
| minTradeNum|String |Minimum order quantity|
| minTradeCap | String | Minimum order amount |
| minPrice | String | Minimum order price |

7. Response Example:

```
# response
{
    "success": true,
    "ret": "200",
    "msg": "查询成功",
    "data": {
        "latestPrice": "1.0066",
        "change24Hour": "4933",
        "low24Hour": "0.02",
        "minTradeCap": "0.0001",
        "latestPriceUSD": "1.0085",
        "latestPriceCNY": "6.8957",
        "high24Hour": "1.03",
        "currencyNames": "BLZ_USDT",
        "minTradeNum": "2.999",
        "volume24Hour": "216288305.873",
        "minPrice": "0",
        "currencyDigitalNum": 4,
        "volumeCoin24Hour": "25999991.9111"
    }
}
```