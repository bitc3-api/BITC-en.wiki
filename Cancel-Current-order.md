### Cancel Current order

1. Interface Description: Cancel the order for currency transactions

2. Request address: /api/w/orders/cancel

3. Request Type: POST

4. Request parameters:

| Name | Type | Must lose | Description|
| :--- | :--- | :--- | :--- |
|orderId|Integer|Must enter|Order number of order to be revoked|

5. Request example
````
# request
POST https://api.bitc3.com/api/w/orders/cancel
Header version:01
Body access_token=d1a77011-988b-4dd0-8443-dc0345713679&orderId=1
````
6. Return value description:

| Name | Type | Description |
| :--- | :--- | :--- |
|success|Boolean|Request success or not|
|ret|string|corresponding code|
|msg| string | prompt information|

7. Response Example:

```
# response
{
   "success": true,
   "ret": "200",
   "msg": "Undo successfully",
   "data": {}
}
```