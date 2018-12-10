### public parameter

1. Description: All API interfaces of BITC need to carry common request parameters and access_token parameters when user privileges are required. Details are shown in the specific example.

2. Type: POST

3. Request parameters:

| Name | Type | Requirements | Description |
| :--- | :--- | :--- | :--- |
| Accept-Language|String|Request Header|Language Selection, Initial Value en (English) or zh(Chinese)|
|version|String|Request header|Current API version number, 01|
|access_token|String|Common Parameters|The api to be logged in requires this field|

### Prompt code description
| Prompt Code | type | Description|
| :--- | :--- | :--- |
| 200 | String | Success |
| -1 | String | Error |
| 100 | String | token is invalid, please login again |
| 101 | String | Request frequent try again and try again |
|103| String | Missing key parameters |
| 405 | String | Parameter Input Error |
|407 | String | Order does not exist or has been revoked |
|1004 | String | Currency Pair does not exist |
|1005 | String | Completed order irrevocable |
|10007| String | The delegate has been revoked |