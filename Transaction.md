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
## Getting Order
Pay the order from the shop

### URL
`Get /payment/order`

### Request body
REQUEST BODY
|Parameter | Type | Description|
|-- | -- | --|
|OrderId | Int | Order of user from the shop|

Example
```
{ 
  “orderId”: “447”
}
```

### Success
RESPONSE
|Parameter | Type | Description|
|-- | -- | --|
|OrderId | Int | The id of an order|
|userId| String| The id of the user who made this order|
|totalPrice| Decimal | The total price of the order|

Example
```
{ 
  “orderId”: “447”,
  “userId”: “d44ef”,
  “totalPrice”: “450.32”
}
```
### fail

`006` (Order Does not exist)

***

## Getting User PayMethod
Retrieving user available paying method

### URL
`Get /method`

### Request body
REQUEST BODY
|Parameter | Type | Description|
|-- | -- | --|
|userId | String | The id of the user|

Example
```
{ 
  “userId”: “lnwza007”
}
```
### Success
RESPONSE
|Parameter | Type | Description|
|-- | -- | --|
|userId | String | The id of the user|
|payMethod_id| Enum| Show user selected the paying method|

Example
```
{ 
  “userId”: “lnwza007”,
  “payMethod_id”: “QR”
}
```
### fail

`400` (user not select the method)

***
## Create a CC token
Creates and returns a new Credit Card token.

### URL
`POST /Method/CCtokens/New`

### REQUEST BODY
REQUEST BODY

|Parameter | Type | Required | Description|
|-- | -- | -- | --|
|CC_name | String | Required | Card owner name.|
|CC_id | String | Required | Card number.|
|exp_month | Char | Required | Card expiration month (MM)|
|exp_year | Char | Required | Card expiration year (YYYY)|
|country | String | Required | address country|
|cvc | String | Required | Card security code|

Example
```
{ 
  “CC_name”:“Somchai Prasert”,
  “CC_id”:“4242424242424242”,
  “exp_month”:“10”,
  “exp_year”:“2023”,
  “country”:“Thailand”,
  “cvc_check”:“123”
}
```
### Success
RESPONSE

|Parameter | Type | Description|
|-- | -- | --|
|userId | String | Card owner name.|
|CC_Token | String | Token of the credit card|
|expiresIn | Number | Amount of time until the current access token is expired (in seconds)|
|expiresAt | Timestamp | Timestamp (in seconds epoch) of the time the current access token will expire|
|refreshToken | String | Refresh token of the newly generated access tokenReturned on: authorization_code grant type with authCode|
|refreshExpiresAt | Timestamp | Timestamp (in seconds epoch) of the time the current refresh token will expireReturned on: authorization_code grant type with authCode|

Example
```
{ 
  “userId”: “xxxxxxxxxx”,
  “CC_Token”: “aaaaa”,
  “expiresIn”: 1800,
  “expiresAt”: 1550133185,
  "refreshToken": "9e80be84-5eb7-4e8c-a885-a36ff3eb6684",
              "refreshExpiresAt": 1550134985
}
```

### fail

401 (Credit Card not found)

***

## Get user CC token
Get all user Credit Card token.

### URL
`GET /method/CCtokens`
### REQUEST BODY
REQUEST BODY
|Parameter | Type | Description|
|-- | -- | --|
|userId | String | The id of the user|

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
|userId | String | The id of the user|
|CC_Token| String | Token of the credit card|
       
Example
```
{ 
  “userId”: “xxxxxxxxxx”,
  “CC_Token”: “aaaaa”,
}
```

### fail

`400` (Credit Card Token not found)

***

## Generate a deeplink Banking url
generate a deeplink Banking url to retrieve a transaction made by customer account.

### URL
`POST https://api-sandbox.partners.scb/partners/sandbox/​v3/​deeplink/​transactions`

### Request header
REQUEST HEADER
|Parameter | Type | Required | Description|
|-- | -- | -- | --|
|content-type | String | Required | Content type of request payloadValue:- application/json|
|authorization | String | Required | OAuth token obtained after the user has provided consent and the authorized partner calls the /v1/oauth/token ||endpoint to retrieve this token|
|resourceOwnerId | String | Required | The hash value of the userid, or your application id value|
|requestUId | String | Required | A unique identifier the client can generate to track the current request call|
|channel | String | Required | Name of the partner channel to collect deeplink URL for transaction completionValue:<br>- scbeasy|

Example
```
{ 
  content-type: “application/json” ,
  authorization: “Bearer <Your Access Token>”,
  resourceOwnerId: “<Your API Key>” ,
  requestUId: “d7e992f3-c9f1-4071-8a4a-6c5839c8d317”,
  channel: “scbeasy”,
}
```

### Request body
REQUEST BODY

|Parameter | Type | Required | Description|
|-- | -- | -- | --|
|transactionType | Enum | Required | Type of the payment transaction is expected to be completed with value:• “PURCHASE”|
|transactionSubType | Array of Enum | Required | Subtype of the payment transaction is expected to be completed with possible values for the “PURCHASE” ||transaction:• “BP”: Bill Payment• “CCFA”: Credit Card Full AmountNote: Multiple values can be selected|
|billPayment | Object | Conditional | A JSON object containing details of the Bill Payment transactionRequired where: the transactionType is “PURCHASE” and the transactionSubType includes “BP”|
|billPayment.paymentAmount | Decimal(14,2) | Required | Amount to be paid per transaction|
|billPayment.accountTo | String(15) | Required | Account number or Biller IDNote: Partners can get the Biller ID on merchant profile of their application|
|billPayment.ref1 | String(20) | Required | Reference number required for the relevant payment methods|
|billPayment.ref2 | String(20) | Optional | Reference number required for the relevant payment methodsRequired if: Supporting Reference field under merchant profile of application is set to Two references|
|billPayment.ref3 | String(20) | Optional | Reference number required for the relevant payment methods to identify endpoint for receiving payment confirmation.Format: Reference 3 Prefix + (value), example: SCB1234Note: Partners can get the Reference 3 Prefix and set the Payment Confirmation Endpoint on merchant profile of their application|
|creditCardFullAmount | Object | Conditional | A JSON object containing details of the Credit Card Full Amount transactionRequired where: the transactionType is “PURCHASE” and the transactionSubType includes “CCFA”|
|creditCardFullAmount.merchantId | String(20) | Required | Merchant ID of the merchant for the full amount paymentNote: Partners can get the Merchant ID on merchant profile of their application|
|creditCardFullAmount.terminalId | String(20) | Optional | Terminal ID of the merchant for the full amount paymentNote: Partners can get the Terminal ID on merchant profile of their application|
|creditCardFullAmount.orderReference | String(20) | Required | Order reference from the merchantFormat: Only alphanumeric allowed|
|creditCardFullAmount.paymentAmount | Decimal(15,2) | Required | Amount to be paid per transaction|
|merchantMetaData | Object | Optional | A JSON object containing any metadata the merchant needs to log regarding the new transaction- paymentInfo: Display the additional transaction details section according to standardize layout for partner bill payment, fields sequence as same as the fields sequence in metadataNote: merchantMetaData.paymentInfo[] is a dimension array with length: 10|

Example
```
{
    "transactionType": "PURCHASE",
    "transactionSubType": ["BP", "CCFA"],
    "billPayment": {
        "paymentAmount": 10000.00,
        "accountTo": "123456789012345",
        "ref1": "ABCDEFGHIJ1234567890",
        "ref2": "ABCDEFGHIJ1234567890",
        "ref3": "ABC1234"
    },
    "creditCardFullAmount": {
        "merchantId": "016984315918975",
        "terminalId": "996697549296809",
        "orderReference": "AA100001",
        "paymentAmount": 10000.00
    },
    "merchantMetaData": {
        "callbackUrl": "http://my.server.com/bar",
        "merchantInfo": {
        "name": "SANDBOX MERCHANT NAME"
        }
    }
}
```

### Success
RESPONSE

|Parameter | Type | Description|
|-- | -- | --|
|userRefId | String | Hashed resourceOwnerId that our system will use to identify the user with|
|transactionId | String | ID of the newly created transaction|
|deeplinkUrl | String | Deeplink URL of the requested action associated with the transaction|

Example
```
{
"status": {
    "code": 1000,
    "description": "Deeplink successfully created"
    },
"data": {
    "transactionId": "cae09821-a23d-4034-a35a-50c44a41ef67",
    "deeplinkUrl":"scbeasysim://purchase/254ae415-352c-48b2-9527-2e0190269976",
    "userRefId": "7efe0db1-2af6-49b1-b9e3-71a83ed80227"
  }
}
```

### fail

`4101`	The feature is not supported

***

## Retrieve Banking Transaction Details
retrieves the details of a specific transaction given a transaction ID

### URL
`GET https://api-sandbox.partners.scb/partners/sandbox/​v2/​transactions/​{transactionId}`

### Request Header
REQUEST HEADER

|Parameter | Type | Required | Description|
|-- | -- | --|
|authorization| String | Required | OAuth token obtained after the user has provided consent and the authorized partner calls the /v1/oauth/token endpoint to retrieve this token|
|requestUId| String | Required | A unique identifier the client can generate to track the current request call|
|resourceOwnerId| String | Required | The hash value of the userid, or your application id value|

### Request Parameter
REQUEST PARAMETER
|Parameter | Type | Description|
|-- | -- | --|
|transactionId | String | ID from the transaction which was created in v3/deeplink/transactions|

Example
```
{ 
  "authorization": “Bearer <Your Access Token>”,
  "requestUId": “646fdf72-5feb-48e8-baaa-54dafb8e6317”,
  "resourceOwnerId": “<Your API Key>”
}
```
### Success
RESPONSE
|Parameter | Type | Description|
|-- | -- | --|
|transactionId| String| A unique ID of the transaction, same as the request parameter|
|userRefId | String | Hashed resourceOwnerId that our system will use to identify the user with|
|transactionType | Enum | Type of payment the transaction was completed with value:
• “PURCHASE”|
|transactionSubType | Array of Enum | Subtype of payment the transaction was completed with possible values for the “PURCHASE” transaction:<br>
<br>• “BP”: Bill Payment<br>
<br>• “CCFA”: Credit Card Full Amount
<br>
<br>Note: Multiple values can be selected|
|transactionMethod | Enum | Type of payment method customer chose
Possible values:
<br>• “BP”: Bill Payment
<br>• “CCFA”: Credit Card Full Amount|
|... | ... | ...|

Example
```
{
        "transactionId": "a4220ec2-bd0b-441f-b333-7c32d7b6d7f9",
        "userRefId": "7b109a37-09ba-4a62-aa56-9ea7ea3e97ab",
        "transactionType": "PURCHASE",
        "transactionSubType": ["BP", "CCFA", "CCIPP"],
        "transactionMethod": "BP",
        "paidAmount": 3500.00,
        "billPayment": {
            "paymentAmount": 3500.00,
            "accountTo": "001230083",
            "ref1": "523863962",
            "ref2": "2626539343",
            "ref3": "ABC123",
            "accountFrom": "029470043",
        },
        "creditCardFullAmount": {
            "merchantId": "802913322065774",
            "terminalId": "777200043828345",
            "orderReference": "A091DPM9001",
            "paymentAmount": 3500.00,
            "approveCode": "300844",
            "traceNo": "072538",
            "accountFrom": null,
            "merchantName": "Merchant1234"
        },
        "partnerId": "66900789566433434",
        "partnerName": "Trusted Partner",
        "sessionValidityPeriod": 60000,
        "createdTimestamp": "2022-01-20T13:00:00+07:00",
        "updatedTimestamp": "2022-01-20T13:41:00+07:00",
        "fee": 10,
        "statusCode": 1
}
```

### fail

`500` (Can’t retrieve the detail)

***

## QR Code Generation
QR code generation of Thai QR Code standard Tag 30 (QR 30)

### URL
`Post https://api-sandbox.partners.scb/partners/sandbox/v1/payment/qrcode/create`

### Request header
REQUEST HEADER

|Parameter | Type | Required| Description|
|-- | -- | --|
|content-type | String | Required| Content type of request payload
Value:
<br>- application/json|
|authorization | String | Required | OAuth token obtained after the user has provided consent and the authorized partner calls the /v1/oauth/token endpoint to retrieve this token|
|requestUId | String | Required| A unique identifier the client can generate to track the current request call|
|resourceOwnerId | String | Required| The system identifier, use the value of apikey|

Example
```
{ 
  Content-Type: “application/json”
  authorization: “Bearer <Your Access Token>”
  requestUId: “1b01dff2-b3a3-4567-adde-cd9dd73c8b6d”
  resourceOwnerId: “<Your API Key>”
}
```
### Request body
REQUEST BODY

|Parameter | Type | Required| Description|
|-- | -- |-- |--|
|qrType | String | Required| Type of QR Code to request for generate QR code.
<br>• “PP”: QR 30|
|amount| String | Required | Amount of transaction with the length up to 13 characters including "." e.g. 100, 100.00|
|ppType| String | Required| PromptPay Type for QR 30
<br>Value: BILLERID|
|ppId| String | Required| Biller ID
Note: Partners can get on merchant profile of their application.
Length: 15|
|ref1 | String | Required| Reference number required for the relevant payment methods.
Length: up to 20
Data Type: [AZ09] English capital letter and number only
|
|ref2 | String| Optional| Reference number required for the relevant payment methods.
Required if: Supporting Reference field under merchant profile of application is set to Two references.
Length: up to 20
Data Type: [AZ09] English capital letter and number only.
|
|ref3 | String | Optional| Reference number required for the relevant payment methods to identify endpoint for receiving payment confirmation.
Format: Reference 3 Prefix + (value), example: SCB1234

<br>Note: Partners can get the Reference 3 Prefix and set the Payment Confirmation Endpoint on merchant profile of their application.
Length: up to 20
Data Type: [AZ09] English capital letter and number only.|

Example
```
{
      "qrType": "PP",
      "ppType": "BILLERID",
      "ppId": "123456789012345",
      "amount": "1.00",
      "ref1": "REFERENCE1",
      "ref2": "REFERENCE2",
      "ref3": "SCB"
}
```
### Success
RESPONSE

|Parameter | Type | Description|
|-- | -- | --|
|qrRawData | String | QR Data|
|qrImage | String  | Base64 Image of QR|

Example
```
{
  "status": {
    "code": 1000,
    "description": "Success"
},
  "data": {
    "qrRawData":"00020101021230676A000000677010112011512345678901234502",
    "qrImage": "R0lGODdh9AH0AYAAAAAAAP///ywAAAAA9AH0AQAC/4yPq+UAADs="
  }
}
```

### fail

`400` (Create QR failed)

***

## QR Slip Verification
Checking the successful payment slip

### URL
`Post /qr/slip-Verification`

### Request Header
REQUEST HEADER
|Parameter | Type | Description|
|-- | -- | --|
|resourceOwnerId| String | The system identifier, use the value of apikey|
|requestUId| String  | A unique identifier the client can generate to track the current request call|
|authorization| String  | OAuth token obtained after the user has provided consent and the authorized partner calls the /v1/oauth/token endpoint to retrieve this token|

**Query String Parameter**
|Parameter | Type | Description|
|-- | -- | --|
|transRef| String | Transaction Slip ID|
|sendingBank| String  | Use 014 for SCB|

Example
```
curl -X GET \  'https://api-sandbox.partners.scb/partners/sandbox/v1/payment/billpayment/transactions/{transRef}?sendingBank=014' \
 -H 'authorization: Bearer <Your Access Token>' \
  -H 'requestUID: 46577477-d5cf-4f46-8cb4-7508415ad838' \
  -H 'resourceOwnerID: <Your API Key>'
```

### Success
RESPONSE
|Parameter | Type | Description|
|transRef| String | Transaction Slip ID|
|sendingBank | String | Sender Bank Code|
|receivingBank | String | Receiving Bank Code|
|transDate | String | Transaction Date|
|transTime | String | Transaction Time|
|sender | String | See Sender|
|receiver | String | See Receiver|
|amount | String | Transaction Amount|
|paidLocalAmount | String | Local Amount|
|paidLocalCurrency | String | Local Currency|
|countryCode | String | Country Code|
|ref1 | String | Reference 1|
|ref2 | String | Reference 2|
|ref3 | String | Reference 3|
**SENDER**
|Parameter | Type | Description|
|-- | -- | --|
|displayName | String | Display Name of payer|
|name | String | Name of payer|
|proxy | String | See Proxy|
|account | String | See Account|

**Receiver**
|Parameter | Type | Description|
|-- | -- | --|
|displayName | String | Display Name of payee|
|name | String | Name of payee|
|proxy | String | See Proxy|
|account | String | See Account|

**Proxy**
|Parameter | Type | Description|
|-- | -- | --|
|type | String | BILLERID|
|value | String | Biller ID|

**Account**
|Parameter | Type | Description|
|-- | -- | --|
|type | String | BANKAC|
|value | String | Account Number|

Example
```
{
    "status": {
        "code": 1000,
        "description": "Success"
    },
    "data": {
        "transRef": "2022102377ssnYcjW1dpcPD",
        "sendingBank": "014",
        "receivingBank": "014",
        "transDate": "20221023",
        "transTime": "23:10:38",
        "sender": {
            "displayName": "Suchanakarn Chareurnkhun",
            "name": "Suchanakarn Chareurnkhun",
            "proxy": {
                "type": "ACCOUNT",
                "value": "9485650001"
            },
            "account": {
                "type": "BANKAC",
                "value": "9485650001"
            }
        },
        "receiver": {
            "displayName": "TestBiller1666462002",
            "name": "TestBiller1666462002",
            "proxy": {
                "type": "BILLERID",
                "value": "283406349134801"
            },
            "account": {
                "type": "BANKAC",
                "value": "0987654321"
            }
        },
        "amount": "1",
        "paidLocalAmount": "1",
        "paidLocalCurrency": "764",
        "countryCode": "TH",
        "ref1": "ADSDA",
        "ref2": "ADSDWD1256",
        "ref3": "HCO"
    }
}
```
### fail

`600` (Create value failed)

***

## Create Chat Transaction
Creates a new transaction in chat between user and others user.

### URL
`POST /payment/chat/create`

### REQUEST Body
REQUEST BODY
|Parameter | Type | Required | Description|
|-- | -- | -- | --|
|userId | String | Required | The id of the user|
|amount | Int | Required | Amount of money user set|
|desc | String | Optional | The description from the user setting|
Example
```
{ 
 	  “userId”:“xxxxxxxxxxxxx”,
  “reciever_userId”:“xxxxxxxxxxx”,
  “payMethod_id”:“QR”,
  “Amount”:“1000”,
  “Desc”: “Netflix”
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

400 (user not found)
401 (payment method not available)
600 (transaction is unable to make)

***

## Get User KmuttPoint
Show user owning amount of kmutt point 

### URL
`GET /KP`

### REQUEST BODY
REQUEST BODY

| Parameter | Type | Required | Description| 
| -- | -- | -- | --| 
| userId | String | Required | The id of the user| 
| KP_id | String | Required | The id of user kmutt point wallet| 
Example
```
{ 
 	  “userId”:“sdaawda4154”,
  “KP_id”:“sdaw442x1c5a4”
}
```
### Success
RESPONSE
|Parameter | Type | Description|
|-- | -- | --|
|userId | String | Card owner name.|
|KP_id | String | Token of the credit card|
|Kpoint | decimal | Amount of point user have been own|

Example
```
{ 
  “userId”:“sdaawda4154”,
  “KP_id”:“sdaw442x1c5a4”,
  “Kpoint”: 20.5
}
```
### fail

`600` (kmutt point wallet can’t connect)

***
## Get User KmuttPoint History
List all the history kmutt point have been use with.

### URL
`PUT /KP/history`

### REQUEST BODY
REQUEST BODY

|Parameter | Type | Required | Description|
|-- | -- | -- | --|
|userId | String | Required | The id of the user|
|KP_id | String | Required | The id of user kmutt point wallet|
Example
```
{ 
  “userId”:“sdaawda4154”,
  “KP_id”:“sdaw442x1c5a4”
}
```
### Success
RESPONSE

|Parameter | Type | Description|
|-- | -- | --|
|userId | String | The id of the user|
|KP_id | String | The id of user kmutt point wallet|
|TransHis_id | {id:String}[] | List all id of the transaction history|
|point_get | Decimal | See getPoint|
|point_use | Int | See usePoint|


**GETPOINT**
|Parameter | Type | Description|
|-- | -- | --|
|PointAmount | Decimal | Amount of point which get update|
|PointGet_date | date | Getting point in date|
|PointGet_at | time | Getting point at time|

**USEPOINT**
|Parameter | Type | Description|
|-- | -- | --|
|PointAmount | Decimal | Amount of point which get update|
|PointUse_date | date | Using point in date|
|PointUse_at | time | Usting point at time|

Example
```
{ 
 	  “userId”: “sdaawda4154”,
  “KP_id”: “sdaw442x1c5a4”,
  “TransHis_id”: “[id:SDAKdlslc5},{id:jdajskjd5},...]”,
  “Point_get”:{
      “PointAmount”: “0.1”,
      “PointGet_date”: “23:00:52”,
      “PointGet_at”: “2022-10-24”
   },
  “Point_use”:{
      “PointAmount”: “10”,
      “PointUse_date”: “23:00:52”,
      “PointUse_at”: “2022-10-24”
   }
}
```
### fail

`600` (kmutt point wallet can’t connect to the history)

***