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
userId|`String`|`id` of user from database
studentId|`String`|st"dent id from university
fName|`String`|First name of student
lName|`String`|Last name of student
email|`String`|Email of student from university
image|`Bytes`|Image of student profile
student_major|`String`|Major of student

Example
```json
{
  "userId": "7foVnXrr_hqdjhb2UjrOr",
  "studentId": "64130500271",
  "fName": "SORRAWIT",
  "lName": "KWANJA",
  "email": "sorrawit.kwan@kmutt.ac.th",
  "image": null,
  "student_major": "Computer Science"
}
```

#### Fail
Response
###### Status Code
`401` Authentication fail
| Parameter | Type | Description |
|-----------|------|-------------|
Error|`Object`|Detail of Error
code|`Int`|HTTP code
message|`String`|Error message

Example
```json
{
  "Error": {
    "code": 401,
    "message": "Authorization failed"
  }
}
```

## Revoke Token

`GET /revoke`

`DELETE /rekoke/:id`

## Word Report

`POST /reportword`