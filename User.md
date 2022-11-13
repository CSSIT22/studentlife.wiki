# Using for User's module.

***
this path goes under User's

# Edit Detail
#### URL ###
`Put /editDetail`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|user_id|String|user_id
|Bdate|int|User's birthday that wants to edit(DD-MM-YY)
|sex|String|User's sex that wants to edit
|address|String|User's address that wants to edit
|hobbies|String|User's hobbies that want to edit
|phone_num|String|User's phone number that wants to edit
|year|int|User's academic year that wants to edit
|email|String|User's email that wants to edit

EXAMPLE
```
{ user_id : "1",
  Bdate : “29-07-2002”,
  sex "Male",
  addres : "100/1001 บ้านนอกแดนไทย",
  hobbies: "นอนเล่น",
  phone_num : "0987654321",
  year : "64",
  email : "user@examples.com"}
```
#### success ####
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|:------|
|user_id|String|user_id
|Bdate|int|User's birthday that wants to edit(DD-MM-YY)
|sex|String|User's sex that wants to edit
|address|String|User's address that wants to edit
|hobbies|String|User's hobbies that want to edit
|phone_num|String|User's phone number that wants to edit
|year|int|User's academic year that wants to edit
|email|String|User's email that wants to edit

EXAMPLE
```
{ user_id : "1",
  Bdate : “29-07-2002”,
  sex "Male",
  addres : "100/1001 บ้านนอกแดนไทย",
  hobbies: "นอนเล่น",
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
  status: 'true'}
```
#### fail ####
`400` (Failed create review)
***
# Follow
#### URL ###
`Put /follow`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|user_id|String|user_id
|another_user_id|int|another user_id
|status|boolean|friend status with another_user_id
|date|date/time|date and time when user_id and another_user_id been in the friend list (DD-MM-YY / HH:MM:SS)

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
|date|date/time|date and time when user_id and another_user_id been in the friend list (DD-MM-YY  HH:MM:SS)

EXAMPLE
```
{ user_id : "1",
  another_user_id : "02"
  status: 'true'
  date : 01-01-2023 18:02:59}
```
#### fail ####
`400` (Failed create review)
***

# Report
#### URL ###
`Post /`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|user_id|String|user_id
|anoter_user_id|String|anoter_user_id
|limit|int|how much times you have left
|reason|String|justification for an action or event

EXAMPLE
```
{
 user_id : "1",
 anoter_user_id : "2",
 limit : "2",
 reason: "harassment"
}
```
#### success ####
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|:------|
|user_id|String|user_id
|anoter_user_id|String|anoter_user_id
|reason|String|justification for an action or event
|message|String|respons message
|date|DateTime|date and time when user_id and another_user_id been reported (DD-MM-YY / HH:MM:SS)

EXAMPLE
```
{ 
 user_id : "1",
 anoter_user_id : "2",
 reason: "harassment"
 message: "report has been sent!"
 date: "01-01-2023 18:02:59"
}
```
#### fail ####
`400` (Failed create review)

***

# EXPSystem
#### URL ###
`PUT /`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|user_id|String|user_id
|curentXP|Int|Curent EXP you have
|level|Int|how many levels do you have

EXAMPLE
```
{ 
 user_id : "1",
 currentXP: "100/500",
 level: "15",
}
```
#### success ####
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|:------|
|user_id|String|user_id
|curentXP|Int|Curent EXP you have
|level|Int|how many levels do you have
|actionType|String|action that user done
|actionXp|Int|convert action to EXP
|DateTime|date|Time that the action has been done

EXAMPLE
```
{ 
 user_id : "1",
 currentXP: "100/500",
 level: "15",
 actionType: "write a review",
 actionXp: "30"
 DateTime: "01-01-2023 18:02:59"
}
```
#### fail ####
`400` (Failed create review)

***
