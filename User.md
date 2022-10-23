# Using for User's module.

***
this path goes under /book/***

Please put API Doc here!

![image](https://user-images.githubusercontent.com/35110501/197342548-df24d179-3e00-4856-871e-ae367594d3f0.png)

# Edit Detail
#### URL ###
`Put /editDetail`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|user_id|String|user_id
|Bdate|int|User's birthday that want to edit(DD-MM-YY)
|sex|String|User's sex that want to edit
|address|String|User's address that want to edit
|hobbies|String|User's hobbies that want to edit
|phone_num|String|User's phone number that want to edit
|year|int|User's academic year that want to edit
|email|String|User's email that want to edit

EXAMPLE
```
{ user_id : "1",
  Bdate : “29-07-2002”,
  sex "Mail",
  addres : "100/1001 บ้านนอกแดนไทย",
  hobbies : "นอนเล่น",
  phone_num : "0987654321",
  year : "64",
  email : "user@examples.com"}
```
#### success ####
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|:------|
|user_id|String|user_id
|Bdate|int|User's birthday that want to edit(DD-MM-YY)
|sex|String|User's sex that want to edit
|address|String|User's address that want to edit
|hobbies|String|User's hobbies that want to edit
|phone_num|String|User's phone number that want to edit
|year|int|User's academic year that want to edit
|email|String|User's email that want to edit

EXAMPLE
```
{ user_id : "1",
  Bdate : “29-07-2002”,
  sex "Mail",
  addres : "100/1001 บ้านนอกแดนไทย",
  hobbies : "นอนเล่น",
  phone_num : "0987654321",
  year : "64",
  email : "user@examples.com"}
```
#### fail ####
`400` (Failed create review)

***

# Block
#### URL ###
`Put /block`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|user_id|String|user_id
|another_user_id|int|another user_id
|status|boolean|block status to anotherID

EXAMPLE
```
{ user_id : "1",
  another_user_id : "02"
  status : 'false'}
```
#### success ####
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|:------|
|user_id|String|user_id
|another_user_id|int|another user_id
|status|boolean|block status to another_user_id

```
EXAMPLE
{ user_id : "1",
  another_user_id : "02"
  status : 'true'}
```
#### fail ####
`400` (Failed create review)

# Follow
#### URL ###
`Put /follow`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|user_id|String|user_id
|another_user_id|int|another user_id
|status|boolean|friend status with another_user_id
|date|date/time|date and time when user_id and another_user_id been in friend list (DD-MM-YY / HH:MM:SS)

EXAMPLE
```
{ user_id : "1",
  another_user_id : "02"
  status : 'false'
  date : 01-01-2023 18:02:59 }
```
#### success ####
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|:------|
|user_id|String|user_id
|another_user_id|int|another user_id
|status|boolean|friend status with another_user_id
|date|date/time|date and time when user_id and another_user_id been in friend list (DD-MM-YY  HH:MM:SS)
EXAMPLE
```
EXAMPLE
{ user_id : "1",
  another_user_id : "02"
  status : 'true'
  date : 01-01-2023 18:02:59}
```
#### fail ####
`400` (Failed create review)