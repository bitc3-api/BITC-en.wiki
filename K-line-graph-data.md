### K line graph data

1. Interface description: Get K line graph data

2. Request address: /api/w/markets/kLine

3. Request Type: POST

4. Request parameters:

| Name | Type | Must lose | Description|
| :--- | :--- | :--- | :--- |
|symbol|string|must|currency pair name|
|resolution|integer|must|factors in minutes (5-5 minutes, 15-15 minutes, 30-30 minutes, 60-1 hours, 1440-1 days)|
|from |10-bit timestamp|must enter|start time|
|to |10-bit timestamp|must enter|end time|

5. Request example
````
# request
POST https://api.bitc3.com/api/w/markets/kLine
Header version:01
Body symbol=ETH_BTC&resolution=1440&from=1531238400&to=1532102400
````

6. Return value description:

| Name | Type | Description |
| :--- | :--- | :--- |
|s|string|expected value ok,error,no_data|
|errmsg|String|Error Message Appears only when s=‘error’ |
|seg|Array|Index 0 start time, index 1 is the end time, query is the K-line graph data of this time period|
|t|Array|10-bit timestamp|
|o|Array|Opening price|
|c|Array|Closed price|
|h|array|highest price|
|l|Array|Low price|
|v|array|volume|
|nextTime|String|Time of the next K-line column If there is no data during the request, the status code is no_data|

7. Response Example:

```
# response
{
  "s": "ok",
  "seg":["2018-07-11 00:00:00","2018-07-21 00:00:00"],
  "t": [1531324800, 1531411200],
  "o": [0.0692500000, 0.0697720000],
  "c": [0.0687730000, 0.0709660000],
  "h": [0.0699440000,0.0856000000],
  "l": [0.0680340000, 0.0683060000],
  "v": [158.6020000000, 181.6840000000],
  "nextTime": null
}
```