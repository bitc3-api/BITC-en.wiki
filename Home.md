# BITC Trading API Introduction
### _[Chinese](https://github.com/bitc3-api/BITC/wiki)_    
### _[English](https://github.com/bitc3-api/BITC-en/wiki)_

BITC provides users with a simple and powerful development tool to help users quickly and efficiently integrate BITC-related functions into their own applications. The purpose of this document is to help users quickly understand and get started with the API provided by BITC. 

### API Description
* [API Call Description (must read)](API-call-description-(must-read))<br>
* [Public Statement](Public-statement)<br>
* Interface list

  | 接口| 说明|
  | :--- | :--- |
  | [POST /api/w/markets/quotes](Trade-Pair-List)|Search for market-related information|  
  | [POST /api/w/markets/quote](Trade-Pair-List)|Search for information about a currency in the market|  
  | [POST /api/w/markets/depth/{symbol}](Order-Record)|Query market depth|
  | [POST /api/01/w/markets/deals/{symbol}](Latest-Trade-Data)|Search for the latest transactions in the market|
  | [POST /api/w/markets/kLine](K-line-graph-data)|Query K-line data|
  | [POST /api/w/assets/coin](All-Coin-Assets)|Search for all assets in a Coin Wallet|
  | [POST /api/w/assets/present/{symbol}](Current-Trade-Pair-Assets)|Inquire about the assets of the currently traded currency pair in the Coin Wallet|
  | [POST /api/w/orders/entrust/presents](My-current-Orders)|Query for orders in pending order and partial transaction status in current user currency transaction|
  | [POST /api/w/orders/entrust/histories](My-History-Orders)|Query for orders that are withdrawn and fully traded in the current user currency transaction|
  | [POST /api/w/orders/histories](My-History-Trade)|Query the historical transaction records of current user currency transactions|
  | [POST /api/w/orders/trade](Coin-Trade)|Money trading order (success or failure, please judge according to order information)|
  | [POST /api/w/orders/cancel](Cancel-Current-order)|Withdrawal of currency transactions|
  | [POST /api/w/orders/state](Cheack-If-Order-Acceptect)|Query the status of currency trading orders|
***

If you have any problems using the API, please contact us at https://www.bitc3.com.