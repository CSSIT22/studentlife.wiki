# Transaction_API

**this path goes under /transaction/*****

Sandbox URL : https://api-sandbox.partners.scb/partners/sandbox

## Create a CC token
Creates and returns a new Credit Card token.

### URL

`POST /CCtokens`

### REQUEST BODY
REQUEST BODY
| Parameter | Type | Required |   Description   |
|:----|:----:|:---|:---|
|CC_name|String| Required |Card owner name|
|CC_id|String|Required|Card number|
|exp_month | Char | Required | Card expiration month (MM)
|exp_year | Char | Required | Card expiration year (YYYY)
|country | String | Required | address country
|cvc | String | Required | Card security code

**Example**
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

|Parameter | Type |Description|
|:-- | :--: | :--|
|userId | String | Card owner name|
|CC_Token | String | Token of the credit card|
|expiresIn | Number | Amount of time until the current access token is expired (in seconds)|
|expiresAt | Timestamp | Timestamp (in seconds epoch) of the time the current access token will expire|
|refreshToken | String | Refresh token of the newly generated access tokenReturned <br>on: authorization_code grant type with authCode|
|refreshExpiresAt | Timestamp | Timestamp (in seconds epoch) of the time the current refresh <br>token will expireReturned on: authorization_code grant type with authCode|

**Example**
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

### Fail

`401` Credit Card not found

***