# Follow exemples for all operations in Order API

## Include new Order
```
POST
http://{{yourlocaldomain}}/api/ralethi/order
Content-Type: application/json

Body:
{
   "orderCode": 0001,
   "productCode": 0001,
   "cpf": "000.000.000-00",
   "amount": 3,
   "saleDate": "2019-09-07 11:59 PM",
   "value": 3000
}
```
***

## Search for Order by Id
```
GET
http://{{yourlocaldomain}}/api/ralethi/order/{{orderId}}
Content-Type: application/json
```

***

## List all created Orders
```
GET
http://{{yourlocaldomain}}/api/ralethi/orders
Content-Type: application/json
```

***
## Update an Order
```
PUT
http://{{yourlocaldomain}}/api/ralethi/order
Content-Type: application/json

Body: (order to update)
{
   "orderCode": 0001,
   "productCode": 0001,
   "cpf": "000.000.000-00",
   "amount": 3,
   "saleDate": "2019-09-07 11:59 PM",
   "value": 3000
}
```