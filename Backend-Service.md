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
userId|string|`id` of user from database
studentId|string|st"dent id from university
fName|string|First name of student
lName|string|Last name of student
email|string|Email of student from university
image|bytes|Image of student profile
student_major|string|Major of student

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
Example


## Revoke Token

`GET /revoke`

`DELETE /rekoke/:id`

## Word Report

`POST /reportword`