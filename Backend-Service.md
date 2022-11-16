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
studentId|`String`|Student id from university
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

## Get Token

#### URL
`GET /tokens`
#### Success
Response
###### Status Code
`200` OK Request success
| Parameter | Type | Description |
|-----------|------|-------------|
token|`String`|token (session) of that user's device
studentId|`String`|Student id from university
loginId|`String`|loginId of that token (session)
loginDetail|`Object`|Detail of that login
loginDate|`Date`|Date of logging in
tokenEndDate|`Date`|Life time of that token
deviceInfo|`Object`|Detail of logged in device
IP|`String`|IP address of logged in device
deviceName|`String`|Name of the device
OS|`String`|Device's Operation System

Example
```json
[
  {
    "token": "7foVnXrr_hqdjhb2UjrOras@w4gs_23sdg2kllah",
    "studentId": "64130500271",
    "loginId": "12334",
    "loginDetail": {
      "loginDate": "2022-10-31 15:30:25",
      "tokenEndDate": "2022-10-31 19:10:25",
      "deviceInfo": {
        "IP": "134.45.223.22",
        "deviceName": "IPhone 14",
        "OS": "iOS"
      }
    }
  },
  {
    "token": "sOras@w4gs_23sdg2kldfsdfsdfsdfw3efiopjoislah",
    "studentId": "64130500272",
    "loginId": "23455",
    "loginDetail": {
      "loginDate": "2022-12-31 15:30:25",
      "tokenEndDate": "2022-12-31 19:10:25",
      "deviceInfo": {
        "IP": "154.45.123.12",
        "deviceName": "IPhone 10",
        "OS": "iOS"
      }
    }
  },
]
```

#### Fail
Response
###### Status Code
`400` Failed to `GET` data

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
#### URL
`DELETE /revokeTokens`

#### Success
Response
###### Status Code
`200` OK Revoke success
| Parameter | Type | Description |
|-----------|------|-------------|
token|`String`|Token that you want to revoke

Example
```json
{
  "token": "dgjklahoeghw9go2h3e809hdvoj2ef2ef2_weufh@w89f"
}
```

#### Fail
Response
###### Status Code
`400` Failed to revoke token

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

## Word Report
`POST /reportword`
#### Success
Response
###### Status Code
`200` OK Report success
| Parameter | Type | Description |
|-----------|------|-------------|
wordReportId|`String`|`id` of that report
word|`String`|The word that got report
userId|`String`|`id` of user who reported the word
reportDetail|`Object`|Detail of the report
roomId|`String`|The `id` of the room that report
wordReportReason|`String`|Description of reason why the word got reported
reportDate|`Date`|The date of reporting

Example
```json
{
  "wordReportId": "dgjklahoeghw9go2h3e809hdvoj2ef2ef2_weufh@w89f",
  "word": "ตู่",
  "userId": "sdjklgwoeighoivshjiogpjwei0psehgk@sdxcjgh_",
  "reportDetail": {
    "roomId": "sdguoh892hf08wdh28jsdfpsodf_123",
    "wordReportReason": "Rude",
    "reportDate": "2022-12-31 15:30:25"
  },
}
```

#### Fail
Response
###### Status Code
`400` Failed to report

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

## Logout
`GET /logout`
#### Success
Response
###### Status Code
`200` OK Report success
| Parameter | Type | Description |
|-----------|------|-------------|
boolean | boolean | return `true` if logout success

#### Fail
Response
###### Status Code
`400` Failed to report

`500` These is an error in logout

```


