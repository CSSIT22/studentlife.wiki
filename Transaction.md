# Transaction_API

**this path goes under /transaction/*****

Sandbox URL : https://api-sandbox.partners.scb/partners/sandbox

## Create User Transaction
Creates a new transaction.

### URL
`POST /payment`

### REQUEST Body
REQUEST BODY

|Parameter | Type | Required | Description|
|-- | -- | -- | --|
|userId | String | Required | The id of the user|
|payMethod_id | Enum | Required | selected the paying method|
|payment_type | Enum | Required | paying type the user have been selected|
|order | object | Conditional | Show order|
|orderId | String | Required | The id of an order|
|reciever | object | Conditional | Show receiver user|
|recieverId | String | Required | The id of the receiver user|
|point_use | Int | Required | Amount of point use by user|

Example
```
{ 
  “userId”:“xxxxxxxxxxxxx”,
  “payMethod_id”:“QR”,
  “payment_type_id”:“PURCHASE”,
  “Order”: {
    “orderId”:“casdasdxccsada”,
  },
  “Reciever”:{
    “recieverId”: “xxxxxxxx”
  },
  “point_use”:“10”
}
```

### Success
RESPONSE

|Parameter | Type | Description|
|-- | -- | --|
|TransId | Sting | The id of our transaction|
|userId | String | The id of the user|

Example
```
{ 
  “TransId”: “xxxxxxxxxx”,
  “userId”: “xxxxxxxxxx”,
}
```
### fail

`400` (user not found)
`401` (payment method not available)
`600` (transaction is unable to make)

***

## Get User Transaction
Get user transaction.
### URL
`GET /{TransID}`

### REQUEST Body
REQUEST BODY
|Parameter | Type | Required | Description|
|-- | -- | -- | --|
|userId | String | Required | The id of the user|

### REQUEST Parameter
REQUEST PARAMETER
|Parameter | Type | Required | Description|
|-- | -- | -- | --|
|TransId | String | Required | The id of our transaction|

Example
```
{ 
 	  “userId”: “xxxxxxxxxx”
}
```
### Success
RESPONSE
|Parameter | Type | Description|
|-- | -- | --|
|TransId | Sting | The id of our transaction|
|userId | String | The id of the user|
|payMethod_id | Enum | Show user selected the paying method|
|payment_type_id | Enum | Show paying type the user have been selected|
|SubTotalPrice | int | The price of the order|
|point_use | int | Number of point user use|
|totalPrice | int | The total price of the transaction after point discount|

Example
```
{ 
  “Trans_id”: “xxxxxxxxxx”,
  “userId”: “xxxxxxxxxx”, 
  “payMethod_id”: “QR”,
  “payment_type_id”: “PURCHASE”,
  “SubTotalPrice”: “200”,
  “point_use”: “10”,
  “totalPrice”: “199”,
}
```
### fail

`400` (Transaction not found)

***
## Put User Transaction in History
Record the transaction to the transaction history.

### URL
`Put /{TransId}`

### REQUEST Body
REQUEST BODY
|Parameter | Type | Required | Description|
|-- | -- | -- | --|
|userId | String | Required | The id of the user|

### Request Parameter
REQUEST PARAMETER
|Parameter | Type | Required | Description|
|-- | -- | -- | --|
|TransId | String | Required | The id of our transaction|

Example
```
{ 
 	  “userId”: “xxxxxxxxxx”
}
```
### Success
RESPONSE
|Parameter | Type | Description|
|-- | -- | --|
|TransId | Sting | The id of our transaction|
|TransHisId | String | The id of transaction history|
|userId | String | The id of the user|

Example
```
{ 
  “TransId”: “xc1saadf20”,
  “TransHisId”: “sda2w1d51”,
  “userId”: “xxxxxxxxxx”, 
}
```
### Fail

`500` (Transaction not found)
`501` (Transaction can’t put in history)

***
## Get User Transaction History
Retrieve the transaction from the transaction history.

### URL
`GET /payment/history`

### REQUEST Body
REQUEST BODY
|Parameter | Type | Required | Description|
|-- | -- | -- | --|
|userId | String | Required | The id of the user|

Example
```
{ 
 	  “userId”: “xxxxxxxxxx”
}
```
### Success
RESPONSE
|Parameter | Type | Description|
|-- | -- | --|
|TransHisId | {id:String}[] | The list of transaction history|
|data | String | Show the reference transaction id|
|userId | String | The id of the user|
|transTime | time | Show user selected the paying method|
|transDate | date | Show paying type the user have been selected|
|isSent | boolean | The price of the order|

Example
```
{ 
  “TransHisId”: “sda2w1d51”,
  “Data” {
     “TransId”: “xc1saadf20”
  }
  “userId”: “xxxxxxxxxx”, 
  “transTime”: “23:00:52”,
  “transDate”: “2022-10-24”,
  “isSent”: “True”
}
```

### fail

`500` (Transaction History not available)

***

## Getting Biller Img
Getting bill image 

### URL
`Get /bill/{TransId}`

### Request body
REQUEST BODY
|Parameter | Type | Description|
|-- | -- | --|
|userId | String | The id of the user|

**Query String Parameter**
|Parameter | Type | Description|
|-- | -- | --|
|TransId | String | Transaction ID|

Example
```
{ 
  “userId”: “xxxxxxxxx”
}
```
### Success
RESPONSE

|Parameter | Type | Description|
|-- | -- | --|
|TransId| time | The id of our transaction|
|userId | String | The id of the user|
|billRawData| String| Bill data|
|billImg| String| Bill Picture Path|

Example
```
{ 
  “orderId”: “447”,
  “userId”: “d44ef”,
  “billRawData”: “sadasdsxzcwqdqds”,
  “billRawData”: “xcawdasawfafefasdad.jpg”,
}
```

### fail

`406` (bill does not exist)
`500` (img couldn’t proceed)

***