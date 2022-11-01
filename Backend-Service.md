# Backend Service API

## Authentication
Authentication System by Microsoft Passport API

#### URL (Backend)
`GET /auth/microsoft/callback`

#### Success
Response
###### Status Code
`200` OK Authorized success
| Parameter | Type | Description |
|-----------|------|-------------|
userId|test|test
studentId|test|test
fName|test|test
lName|test|test
email|test|test
image|test|test
student_major|test|test

Example

#### Fail
Response
###### Status Code
`401` Authentication fail
Example


## Revoke Token

`GET /revoke`

`DELETE /rekoke/:id`

## Word Report

`POST /reportword`