### public parameter

1. Description: All API interfaces of BITC need to carry public request parameters. The interface in the market does not need access_token.

2. Type: POST

3. Request parameters:

| Name | Type | Requirements | Description |
| :--- | :--- | :--- | :--- |
| Accept-Language|String|Request Header|Language Selection, Initial Value en (English) or zh(Chinese)|
|version|String|Request header|Current API version number, 01|
|access_token|String|Common Parameters|The api to be logged in requires this field|