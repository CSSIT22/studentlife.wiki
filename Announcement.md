# Using for Announcement's module.
__this path goes under /announcement/***__

### get target group 
get userId that we have to send this announcement post to (target group of this post)

#### URL
`GET /:post-id-to-find-target`

#### query params
PARAMS
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postId     | int       | post id     |

#### success
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| filterType  | string       | filter type of this post    |
| filterValue  | string       | filter value of this post    |
|targetUser| object[] | target user object
| userId  | string       | user id of target group from user profile module   |

EXAMPLE 
```
{
  "filterType": "year",
  "filterValue": "1",
  "targetUser": [
    {
      "userId": "14342"
    },
    {
      "userId": "32413"
    },
    {
      "userId": "12341"
    },
    {
      "userId": "12141"
    },
    {
      "userId": "12941"
    },
    {
      "userId": "13341"
    },
    {
      "userId": "12351"
    }
  ]
}

```
#### fail
`000` (unknow) 

***

### get approval userId 
get userId of approval

#### URL
`GET /approval/:role_name&:origanization_name`


#### query params
PARAMS
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| role_name    | string       | role of user in organization     |
| origanization_name    | string      | organization    |


#### success
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| approval | object[] | approval object|
| userId  | string      | user id of approval from user profile module   |

EXAMPLE 
``` 
{
  "approval": [
    {
      "userId": "14342"
    },
    {
      "userId": "32413"
    },
    {
      "userId": "12341"
    },
    {
      "userId": "12141"
    },
    {
      "userId": "12941"
    },
    {
      "userId": "13341"
    },
    {
      "userId": "12351"
    }
  ]
}
```
#### fail
`000` (unknow) 

***


### get detail of announcement post 
get information of announcement using post id

#### URL
`GET /:post-id`

#### query params
PARAMS
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postId     | int       | post id     |


#### success
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| userId     | string       | user id of creator    |
| topic  | string        | topic of this post      |
| detail  | string        | detail of this post      |
| club   | string       | club from role table from user profile module    |
| filterType  | string       | filter type of this post    |
| filterValue  | string       | filter value of this post    |

EXAMPLE 
``` 
{
  "userId": "1",
  "topic": "Welcome to HELLO WORLD activity",
  "detail": "the HELLO WORLD activity is the activity for Year 1 who want to challenge yourself",
  "club": "SAMO-SIT",
  "filterType": "year",
  "filterValue": "1"
}
```
#### fail
`000` (unknow) 

***

### get announcement posts on page 
get all announcement that user receive using page user id

#### URL
`GET /:page-user-id`

#### query params
PARAMS
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| page_user_id    | string       | user id of owner of this page   |
| isApprove     | boolean       | get only isApprove is true    |

#### success
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postOnPage | object[] | post on page object|
| postId     | int       | post id    |
| topic  | string        | topic of this post      |
| userId     | string      | user id of creator   |
| club   | string       | club from role table from user profile module    |
| pin_status  | boolean       | status of this pin (T=pin/F=unpin)     |

EXAMPLE 
``` 
{
  "postOnPage": [
    {
      "postId": 12134,
      "topic": "Welcome to HELLO WORLD activity",
      "userId": "1",
      "club": "SAMO-SIT",
      "pin": true
    },
    {
      "postId": 12144,
      "topic": "KMUTT GAME on 31 Oct - 18 Nov 2022",
      "userId": "3",
      "club": "KMUTT student union",
      "pin": false
    },
    {
      "postId": 12154,
      "topic": "KMUTT cover dance",
      "userId": "6",
      "club": "KMUTT student union",
      "pin": false
    },
    {
      "postId": 12235,
      "topic": "KMUTT FIET festival",
      "userId": "7",
      "club": "KMUTT student union",
      "pin": false
    }
  ]
}
```
#### fail
`000` (unknow)

***

### get announcement history posts 
get all announcement that user created using user id

#### URL
`GET /history/:user-id-of-creator`

#### query params
PARAMS
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| userId    | string       | user id of creator   |

#### success
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| creatorPage | object[] | post on creator page object|
| postId     | int       | post id    |
| topic  | string        | topic of this post      |
| userId     | string       | user id of creator   |
| club   | string       | club from role table from user profile module    |
| status_post  | string      | status of this post ex.waiting for approve     |

EXAMPLE 
``` 
{
  "creatorPage": [
    {
      "postId": 12134,
      "topic": "Welcome to HELLO WORLD activity",
      "userId": "1",
      "club": "SAMO-SIT",
      "status_post": "approve"
    },
    {
      "postId": 12244,
      "topic": "SIT Valentine",
      "userId": "1",
      "club": "SAMO-SIT",
      "status_post": "waiting for approve"
    },
    {
      "postId": 12554,
      "topic": "SIT loykratong",
      "userId": "1",
      "club": "SAMO-SIT",
      "status_post": "disapprove"
    },
    {
      "postId": 12635,
      "topi": "SIT E-sport",
      "userId": "1",
      "club": "SAMO-SIT",
      "status_post": "waiting for approve"
    }
  ]
}
```
#### fail
`000` (unknow)

***
### get approve request in approval page (status post = waiting for approve) 
get post that have status post = waiting for approve

#### URL
`GET /approval/:post-id&:status-post`

#### query params
PARAMS
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postId     | int       | post id     |
| status_post  | string      | status post = waiting for approve  |

#### success
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| approvalPage | object[] | post on approval page object|
| postId  | int      | post id    |
| topic   | string       | topic of this post    |
| detail  | string   | detail of post  | 
| userId     | string      | user id of creator   |
| club   | string       | club from role table from user profile module    |
| status_post  | string  | status of post  |

EXAMPLE 
``` 
{
  "approvalPage": [
    {
      "postId": "45678",
      "topic": "Welcome to HELLO WORLD activity",
      "detail": "the HELLO WORLD activity is the activity for Year 1 who want to challenge yourself",
      "userId": "15",
      "club": "SAMO-SIT",
      "status_post": "waiting for approve"
    },
    {
      "postId": 12154,
      "topic": "KMUTT cover dance",
      "detail": "Welcome to KMUTT cover dance",
      "userId": "65",
      "club": "KMUTT Student Union",
      "status_post": "waiting for approve"
    }
  ]
}
```
#### fail
`000` (unknow) 



***

### get announcement on recycle bin (status post = delete)
get announcement on recycle bin using user id

#### URL
`GET /recyclebin/:user-id&:status-post`

#### query params
PARAMS
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| userId     | string       | user id     |
| status_post | string  | status post = delete |

#### success
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| recyclePage | object[] | post in recycle bin page object|
| postId  | int      | post id    |
| topic   | string       | topic of this post    |
| status_post  | string  | status of post  |

EXAMPLE 
``` 
{
  "recyclePage": [
    {
      "postId": 45678,
      "topic": "Welcome to HELLO WORLD activity",
      "status_post": "delete”"
    },
    {
      "postId": 12154,
      "topic": "KMUTT cover dance",
      "status_post": "delete"
    }
  ]
}
```
#### fail
`000` (unknow)

***


### get seen 
get number of seen post using post id

#### URL
`GET /:post-id`

#### query params
PARAMS
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postId     | int       | post id     |

#### success
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| seenPost | object[] | number of seen post object | 
| postId    | int      | post id     |
| userId    | string      | user id who already seen this post     |
| seenAt    | datetime      | what time user seen this post     |

EXAMPLE 
``` 
{
  "seenPost": [
    {
        "postId":12134,
        "userId":"9",
        "seenAt":"2022-09-12 16:12:21"
        },
        {
        "postId":12134,
        "userId":"13",
        "seenAt":"2022-09-18 14:10:11"
        },
        {
        "postId":12134,
        "userId":"55",
        "seenAt":"2022-09-19 12:17:01"
        }
  ]
}
``` 
#### fail
`000` (unknow)

***

### create new announcement
create new announcement

#### URL
`POST /create`

#### REQUEST BODY
REQUEST BODY
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| languageId   | int       |  languageId of this post      |
| topic      | string       | topic of announcement post     |
| detail   | string       | detail of announcement      |
| filterType   | string       | filter type of announcement      |
| filterValue  | string       | filter value of announcement      |
| expiredDate   | date      | expired date of announcement      |
| post_at   | int       | add more language       | 
| addLanguage   | object[]       | more language object    | 
| status_post | string | status post is waiting for approve |




EXAMPLE
```
{
  "languageId": 1,
  "topic": "Welcome to HELLO WORLD activity",
  "detail": "the HELLO WORLD activity is the activity for Year 1 who want to challenge yourself",
  "filterType": "year",
  "filterValue": "1",
  "expiredDate": "2023-08-30",
  "post_at": "2022-04-13 12:23:12",
  "status_post": "waiting for approve",
  "addLanguage": [
    {
      "languageId": 2,
      "topic": "ยินดีตอนรับสู่กิจกรรม  HELLO WORLD",
      "detail": "กิจกรรม HELLO WORLD เป็นกิจกรรมสำหรับน้องปีหนึ่งที่ต้องการท้าทายตัวเอง"
    }
  ]
}

```

#### success 
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postId   | int       |  languageId of this post      |
| userId   | int       |  languageId of this post      |
| languageId   | int       |  languageId of this post      |
| topic      | string       | topic of announcement post     |
| detail   | string       | detail of announcement       |
| filterType   | string       | filter type of announcement      |
| filterValue  | string       | filter value of announcement      |
| expiredDate   | date      | expired date of announcement      |
| post_at   | int       | add more language       | 
| addLanguage   | object[]       | more language object     | 
| status_post | string | status post is waiting for approve |


EXAMPLE
```
{
  "languageId": 1,
  "topic": "Welcome to HELLO WORLD activity",
  "detail": "the HELLO WORLD activity is the activity for Year 1 who want to challenge yourself",
  "filterType": "year",
  "filterValue": "1",
  "expiredDate": "2023-08-30",
  "post_at": "2022-04-13 12:23:12",
  "status_post": "waiting for approve",
  "addLanguage": [
    {
      "languageId": 2,
      "topic": "ยินดีตอนรับสู่กิจกรรม  HELLO WORLD",
      "detail": "กิจกรรม HELLO WORLD เป็นกิจกรรมสำหรับน้องปีหนึ่งที่ต้องการท้าทายตัวเอง"
    }
  ]
}

```

#### fail
`000` (unknow)

***
### record click delete on announcement page (remain in DB) put post's info in DeleteAt table 
record announcement post that have been delete in DeleteAt 

### URL 
`POST/delete-post`

#### REQUEST BODY
REQUEST BODY
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postId     | int      | post id     |
| status_post      | string     | status_post    |
| delete_time      | datetime      | datetime when the user delete this post     |


EXAMPLE
```
{
  "postId": 41237413,
  "status_post": "delete",
  "delete_time": "2022-10-27 06:44:22"
}
```

#### success 
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postId      | int      | post id     |
| status_post      | string     | status_post = delete     |
| delete_time      | datetime      | datetime when the user delete this post     |


EXAMPLE
```
{
  "postId": 41237413,
  "status_post": "delete",
  "delete_time": "2022-10-27 06:44:22"
}
```


#### fail
`000` (unknow)



***
### record info in seen_post  
when user click to read detail(first time) it will record info in seen_post

#### URL
`POST /record-seen`

#### REQUEST BODY
REQUEST BODY
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postId      | int      | post id     |
| seen_at      | datetime      | datetime when the user see this post     |


EXAMPLE
```
{
  "postId": 41237413,
  "seen_at": "2022-10-27 06:44:22"
}
```

#### success 
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postId      | int      | post id     |
| seen_at      | datetime      | datetime when the user see this post     |


EXAMPLE
```
{
  "postId": 41237413,
  "seen_at": "2022-10-27 06:44:22"
}
```


#### fail
`000` (unknow)



***
### record approve post in approval_post
when approval approved the post it will collect info in approval_post

#### URL
`POST /approval/approvalDetail`

#### REQUEST BODY
REQUEST BODY
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postId      | int      | post id     |
| approve_time      | datetime      | datetime when the approval approved this post   |


EXAMPLE
```
{
  "postId": 41237413,
  "approve_time": "2022-10-27 09:40:22"
}
```

#### success 
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postId      | int      | post id     |
| userId      | string      | user id of approval     |
| approve_time       | datetime      | datetime when the approval approved this post     |


EXAMPLE
```
{
  "postId": 41237413,
  "userId": "65",
  "approve_time": "2022-10-27 09:40:22"
}
```


#### fail
`000` (unknow)



***

### update pin announcement
user update pin status 

#### URL
`PUT /pin`

#### REQUEST BODY
REQUEST BODY
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postId      | int      | post id     |
| status   | boolean       | status of announcement post(T=pin/F=unpin)     |



EXAMPLE
```
{
  "postId": 12345,
  "status": true
}
```

#### success 
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| page_userId   | string       | user id of owner this announcement page      |
| postID      | int      | post id     |
| topic  | string       | topic of announcement post      |
| creator_userId   | string       | user id of creator    |
| club   | string       | club from role table from user profile module    |
| status   | boolean       | status of announcement post(T=pin/F=unpin)     |

EXAMPLE
```
{
  "page_userId": "38",
  "postId": 12345,
  "topic": "Welcome to KMUTT",
  "creator_userId": "88",
  "club": "KMUTT Student Union",
  "status": true
}
```

#### fail
`000` (unknow)

***
### update to edit announcement post
when user edit the announcement post

#### URL
`PUT /history/edit`

#### REQUEST BODY
REQUEST BODY
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postID      | int      | post id     |
| languageId   | int       |  languageId of this post      |
| topic      | string       | topic of announcement post     |
| detail   | string       | detail of announcement      |
| filterType   | string       | filter type of announcement      |
| filterValue  | string       | filter value of announcement      |
| expiredDate   | date      | expired date of announcement      |
| post_at   | int       | add more language       | 
| addLanguage   | object[]       | more language object      | 



EXAMPLE
```
{
  "postId": 41237413,
  "languageId": 1,
  "topic": "Welcome to SIT-Esport activity",
  "detail": "the SIT-Esport activity is the activity for Year 1 who want to challenge yourself",
  "filterType": "year",
  "filterValue": "1",
  "expiredDate": "2023-08-30",
  "post_a": "2022-04-13 12:23:12",
  "addLanguage": [
    {
      "languageId": 2,
      "topic": "ยินดีตอนรับสู่กิจกรรม  SIT-Esport",
      "detail": "กิจกรรม SIT-Esport เป็นกิจกรรมสำหรับน้องปีหนึ่งที่ต้องการท้าทายตัวเอง"
    }
  ]
}
```

#### success 
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postID      | int      | post id     |
| languageId   | int       |  languageId of this post      |
| topic      | string       | topic of announcement post     |
| detail   | string       | detail of announcement       |
| filterType   | string       | filter type of announcement      |
| filterValue  | string       | filter value of announcement      |
| expiredDate   | date      | expired date of announcement      |
| post_at   | int       | add more language       | 
| addLanguage   | object[]       | more language object     | 


EXAMPLE
```
{
  "postId": 41237413,
  "languageId": 1,
  "topic": "Welcome to SIT-Esport activity",
  "detail": "the SIT-Esport activity is the activity for Year 1 who want to challenge yourself",
  "filterType": "year",
  "filterValue": "1",
  "expiredDate": "2023-08-30",
  "post_a": "2022-04-13 12:23:12",
  "addLanguage": [
    {
      "languageId": 2,
      "topic": "ยินดีตอนรับสู่กิจกรรม  SIT-Esport",
      "detail": "กิจกรรม SIT-Esport เป็นกิจกรรมสำหรับน้องปีหนึ่งที่ต้องการท้าทายตัวเอง"
    }
  ]
}
```

#### fail
`000` (unknow)


***
### update status post by creator click delete post  (remain in DB) 
when user delete announcement post(status:approve) on history page, it will store in DB 3 days(on recyclbin page)

#### URL
`PUT /history/status-post-by-creator`

#### REQUEST BODY
REQUEST BODY
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postId | | int | post id
| status_post      | string      | status of post change from waiting for approve to whether approve or disapprove    |

EXAMPLE
```
{
  "postId": 41237413,
  "status_post": "delete"
}
```

#### success 
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postId      | int      | post id     |
| status_post   | string      | status of post change from waiting for approve to whether approve or disapprove    | 

EXAMPLE
```
{
  "postId": 41237413,
  "status_post": "delete"
}
```

#### fail
`000` (unknow)
***

### update status post by approve make decision 
when user make decision that they want to approve or disapprove

#### URL
`PUT /approval/status-post-by-creator`

#### REQUEST BODY
REQUEST BODY
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postId | | int | post id
| status_post      | string      | status of post change from waiting for approve to whether approve or disapprove    |

EXAMPLE
```
{
  "postId": 41237413,
  "status_post": "approve"
}
```

#### success 
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postId      | int      | post id     |
| status_post   | string      | status of post change from waiting for approve to whether approve or disapprove    | 

EXAMPLE
```
{
  "postId": 41237413,
  "status_post": "approve"
}
```

#### fail
`000` (unknow)
***

### delete announcement post 
delete announcement post that creator delete after it remains 3 days in DB

#### URL
`DELETE /recyclebin/post`

#### REQUEST BODY
REQUEST BODY
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postId | | int | post id

EXAMPLE
```
{
  "postId": 12345
}
```

#### success 
RESPONSE
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| postId      | int      | post id     |

EXAMPLE
```
{
  "postId": 12345
}
```

#### fail
`000` (unknow)
***



