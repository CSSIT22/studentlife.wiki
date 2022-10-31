# Using for Dating & Finding Friend's module

## \*\*\*The fail status is not correct yet. We will fix them by today.

**this path goes under /dating/*****

### Navigates to the profile randomization page
Navigates to the profile randomization page
#### URL
`GET /`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| front_user_id | String | User id of the user in the front |
| back_user_id | String | User id of the user in the back |

EXAMPLE
```json
{
    "front_user_id":"1",
    "back_user_id":"3"
}

```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |
| front_user_id | String | User id of the user in the front |
| back_user_id | String | User id of the user in the back |
| front_Fname | String | Firstname of the user in the front |
| back_Fname | String | Firstname of the user in the back |
| front_Lname | String | Lastname of the user in the front |
| back_Lname | String | Lastname of the user in the back |
| front_age | Int | Age of the user in the front |
| back_age | Int | Age of the user in the back |
| front_gender | String | Gender of the user in the front |
| back_gender | String | Gender of the user in the back |
| front_faculty | String | Faculty of the user in the front |
| back_faculty | String | Faculty of the user in the back |
| front_interest | Object[] | Front interest object |
| front_interest_id | Int | Tags of interest ID of the user in the front |
| back_interest | Object[] | Back interest object |
| back_interest_id | Int | Tags of interest ID of the user in the back |
| front_interest_name | String | Tags of interest of the user in the front |
| back_interest_name | String | Tags of interest of the user in the back |

EXAMPLE 
```json
{
    "User_id":"2",
    "front_user_id":"1",
    "back_user_id":"3",
    "front_Fname":"Narongrit",
    "back_Fname":"Chonlatarn",
    "front_Lname":"Waraporn",
    "back_Lname":"Arpnam",
    "front_age":20,
    "back_age":20,
    "front_gender":"male",
    "back_gender":"male",
    "front_faculty":"School of Information Technology",
    "back_faculty":"School of Information Technology",
    "front_interest":[
        {
            "front_interest_id":2,
            "front_interest_name":"Animal"
        },
        {
            "front_interest_id":3,
            "front_interest_name":"Book"
        },
        {
            "front_interest_id":5,
            "front_interest_name":"Hot Pot"
        },
        {
            "front_interest_id":7,
            "front_interest_name":"Swim"
        },
        {
            "front_interest_id":11,
            "front_interest_name":"T-Pop"
        }
    ],
    "back_interest":[
        {
            "back_interest_id":1,
            "back_interest_name":"Computer"
        },
        {
            "back_interest_id":2,
            "back_interest_name":"Animal"
        },
        {
            "back_interest_id":3,
            "back_interest_name":"Book"
        },
        {
            "back_interest_id":4,
            "back_interest_name":"Food"
        },
        {
            "back_interest_id":5,
            "back_interest_name":"Hot Pot"
        }
    ]
}

`````
#### fail

`000` ( unknown )

***

### Swipe to the left / Press Skip in the profile randomization page
Swipe to the left / Press Skip in the profile randomization page
#### URL
`POST /`

#### REQUEST BODY
REQUEST BODY

| Parameter | Type | Description |
|----------|:-------------:|------:|
| give_to_user_id | String | The id of front queue user in the dating home page that user has skip|
| heart_create_at | DateTime | Time that user skipped other user |
| isSkipped | Boolean | Set the value to True |

EXAMPLE 
```json
{
    "give_to_user_id":"4",
    "heart_create_at":"2022-02-20T13:00:35.1232",
    "isSkipped":true
}
```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |
| front_user_id | String | User id of the user in the front |
| back_user_id | String | User id of the user in the back |
| front_Fname | String | Firstname of the user in the front |
| back_Fname | String | Firstname of the user in the back |
| front_Lname | String | Lastname of the user in the front |
| back_Lname | String | Lastname of the user in the back |
| front_age | Int | Age of the user in the front |
| back_age | Int | Age of the user in the back |
| front_gender | String | Gender of the user in the front |
| back_gender | String | Gender of the user in the back |
| front_faculty | String | Faculty of the user in the front |
| back_faculty | String | Faculty of the user in the back |
| front_interest | Object[] | Front interest object |
| front_interest_id | Int | Tags of interest ID of the user in the front |
| back_interest | Object[] | Back interest object |
| back_interest_id | Int | Tags of interest ID of the user in the back |
| front_interest_name | String | Tags of interest of the user in the front |
| back_interest_name | String | Tags of interest of the user in the back |

EXAMPLE 
```json
{
    "User_id":"2",
    "front_user_id":"1",
    "back_user_id":"3",
    "front_Fname":"Narongrit",
    "back_Fname":"Chonlatarn",
    "front_Lname":"Waraporn",
    "back_Lname":"Arpnam",
    "front_age":20,
    "back_age":20,
    "front_gender":"male",
    "back_gender":"male",
    "front_faculty":"School of Information Technology",
    "back_faculty":"School of Information Technology",
    "front_interest":[
        {
            "front_interest_id":2,
            "front_interest_name":"Animal"
        },
        {
            "front_interest_id":3,
            "front_interest_name":"Book"
        },
        {
            "front_interest_id":5,
            "front_interest_name":"Hot Pot"
        },
        {
            "front_interest_id":7,
            "front_interest_name":"Swim"
        },
        {
            "front_interest_id":11,
            "front_interest_name":"T-Pop"
        }
    ],
    "back_interest":[
        {
            "back_interest_id":1,
            "back_interest_name":"Computer"
        },
        {
            "back_interest_id":2,
            "back_interest_name":"Animal"
        },
        {
            "back_interest_id":3,
            "back_interest_name":"Book"
        },
        {
            "back_interest_id":4,
            "back_interest_name":"Food"
        },
        {
            "back_interest_id":5,
            "back_interest_name":"Hot Pot"
        }
    ]
}

`````

#### fail

`000` ( unknown )

***

### Swipe to the right / Press heart in the profile randomization page
Swipe to the right / Press heart in the profile randomization page
#### URL
`POST /`

#### REQUEST BODY
REQUEST BODY

RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| give_to_user_id | String | The id of front queue user in the dating home page that user has skip|
| heart_create_at | DateTime | Time that user skipped other user |
| isSkipped | Boolean | Set the value to False |

EXAMPLE 
```json
{
    "give_to_user_id":"4",
    "heart_create_at":"2022-02-20T13:00:35.1232",
    "isSkipped":false
}
```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |
| front_user_id | String | User id of the user in the front |
| back_user_id | String | User id of the user in the back |
| front_Fname | String | Firstname of the user in the front |
| back_Fname | String | Firstname of the user in the back |
| front_Lname | String | Lastname of the user in the front |
| back_Lname | String | Lastname of the user in the back |
| front_age | Int | Age of the user in the front |
| back_age | Int | Age of the user in the back |
| front_gender | String | Gender of the user in the front |
| back_gender | String | Gender of the user in the back |
| front_faculty | String | Faculty of the user in the front |
| back_faculty | String | Faculty of the user in the back |
| front_interest | Object[] | Front interest object |
| front_interest_id | Int | Tags of interest ID of the user in the front |
| back_interest | Object[] | Back interest object |
| back_interest_id | Int | Tags of interest ID of the user in the back |
| front_interest_name | String | Tags of interest of the user in the front |
| back_interest_name | String | Tags of interest of the user in the back |

EXAMPLE 
```json
{
    "User_id":"2",
    "front_user_id":"1",
    "back_user_id":"3",
    "front_Fname":"Narongrit",
    "back_Fname":"Chonlatarn",
    "front_Lname":"Waraporn",
    "back_Lname":"Arpnam",
    "front_age":20,
    "back_age":20,
    "front_gender":"male",
    "back_gender":"male",
    "front_faculty":"School of Information Technology",
    "back_faculty":"School of Information Technology",
    "front_interest":[
        {
            "front_interest_id":2,
            "front_interest_name":"Animal"
        },
        {
            "front_interest_id":3,
            "front_interest_name":"Book"
        },
        {
            "front_interest_id":5,
            "front_interest_name":"Hot Pot"
        },
        {
            "front_interest_id":7,
            "front_interest_name":"Swim"
        },
        {
            "front_interest_id":11,
            "front_interest_name":"T-Pop"
        }
    ],
    "back_interest":[
        {
            "back_interest_id":1,
            "back_interest_name":"Computer"
        },
        {
            "back_interest_id":2,
            "back_interest_name":"Animal"
        },
        {
            "back_interest_id":3,
            "back_interest_name":"Book"
        },
        {
            "back_interest_id":4,
            "back_interest_name":"Food"
        },
        {
            "back_interest_id":5,
            "back_interest_name":"Hot Pot"
        }
    ]
}
`````

#### fail

`000` ( unknown )

***


### Navigates to the people that liked you page
Navigates to the people that liked you page
#### URL
`GET /likedyou`

#### REQUEST BODY
REQUEST BODY

Only user_id is used in this case.

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| user_id | String | User id |
| liked_you | Object[] | Person who liked you object |
| liked_you_user_id | String | User id of the user that gives you the heart |
| Fname | String | Firstname of the user that gives you the heart |
| Lname | String | Lastname of the user that gives you the heart |
| age | Int | Age of the user that gives you the heart |
| gender | String | Gender of the user that gives you the heart |
| faculty | String | Faculty of the user that gives you the heart |
| interest | Object[] | Interest object |
| interest_id | Int | Tags of interest ID of the user that gives you the heart |
| interest_name | String | Tags of interest of the user that gives you the heart |
| heart_create_at | DateTime | Time that another user give you a heart |

EXAMPLE 
```json
{
    "User_id":"2",
    "liked_you":[
        {
            "liked_you_user_id":"1",
            "Fname":"Narongrit",
            "Lname":"Waraporn",
            "age":20,
            "gender":"male",
            "faculty":"School of Information Technology",
            "interest":[
                {
                    "interest_id":2,
                    "interest_name":"Animal"
                },
                {
                    "interest_id":3,
                    "interest_name":"Book"
                },
                {
                    "interest_id":5,
                    "interest_name":"Hot Pot"
                },
                {
                    "interest_id":7,
                    "interest_name":"Swim"
                },
                {
                    "interest_id":11,
                    "interest_name":"T-Pop"
                }
            ],
            "heart_created_at":"2022-02-20T13:00:35.1232"
        }
    ]
}
`````

#### fail

`000` ( unknown )

***

### Press Skip in the people that liked you page
Press Skip in the people that liked you page
#### URL
`POST /likedyou`

#### REQUEST BODY
REQUEST BODY

| Parameter | Type | Description |
|----------|:-------------:|------:|
| give_to_user_id | String | The id of front queue user in the dating home page that user has skip|
| heart_create_at | DateTime | Time that user skipped other user |
| isSkipped | Boolean | Set the value to True |

EXAMPLE 
```json
{
    "give_to_user_id":"4",
    "heart_create_at":"2022-02-20T13:00:35.1232",
    "isSkipped":true
}
```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| user_id | String | User id |
| liked_you | Object[] | Person who liked you object |
| liked_you_user_id | String | User id of the user that gives you the heart |
| Fname | String | Firstname of the user that gives you the heart |
| Lname | String | Lastname of the user that gives you the heart |
| age | Int | Age of the user that gives you the heart |
| gender | String | Gender of the user that gives you the heart |
| faculty | String | Faculty of the user that gives you the heart |
| interest | Object[] | Interest object |
| interest_id | Int | Tags of interest ID of the user that gives you the heart |
| interest_name | String | Tags of interest of the user that gives you the heart |
| heart_create_at | DateTime | Time that another user give you a heart |

EXAMPLE 
```json
{
    "User_id":"2",
    "liked_you":[
        {
            "liked_you_user_id":"1",
            "Fname":"Narongrit",
            "Lname":"Waraporn",
            "age":20,
            "gender":"male",
            "faculty":"School of Information Technology",
            "interest":[
                {
                    "interest_id":2,
                    "interest_name":"Animal"
                },
                {
                    "interest_id":3,
                    "interest_name":"Book"
                },
                {
                    "interest_id":5,
                    "interest_name":"Hot Pot"
                },
                {
                    "interest_id":7,
                    "interest_name":"Swim"
                },
                {
                    "interest_id":11,
                    "interest_name":"T-Pop"
                }
            ],
            "heart_created_at":"2022-02-20T13:00:35.1232"
        }
    ]
}
`````
#### fail

`000` ( unknown )

***

### Press heart in the people that liked you page
Press heart in the people that liked you page
#### URL
`POST /likedyou`

#### REQUEST BODY
REQUEST BODY

| Parameter | Type | Description |
|----------|:-------------:|------:|
| give_to_user_id | String | The id of front queue user in the dating home page that user has skip|
| heart_create_at | DateTime | Time that user skipped other user |
| isSkipped | Boolean | Set the value to False |

EXAMPLE 
```json
{
    "give_to_user_id":"4",
    "heart_create_at":"2022-02-20T13:00:35.1232",
    "isSkipped":false
}
```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| user_id | String | User id |
| liked_you | Object[] | Person who liked you object |
| liked_you_user_id | String | User id of the user that gives you the heart |
| Fname | String | Firstname of the user that gives you the heart |
| Lname | String | Lastname of the user that gives you the heart |
| age | Int | Age of the user that gives you the heart |
| gender | String | Gender of the user that gives you the heart |
| faculty | String | Faculty of the user that gives you the heart |
| interest | Object[] | Interest object |
| interest_id | Int | Tags of interest ID of the user that gives you the heart |
| interest_name | String | Tags of interest of the user that gives you the heart |
| heart_create_at | DateTime | Time that another user give you a heart |

EXAMPLE 
```json
{
    "User_id":"2",
    "liked_you":[
        {
            "liked_you_user_id":"1",
            "Fname":"Narongrit",
            "Lname":"Waraporn",
            "age":20,
            "gender":"male",
            "faculty":"School of Information Technology",
            "interest":[
                {
                    "interest_id":2,
                    "interest_name":"Animal"
                },
                {
                    "interest_id":3,
                    "interest_name":"Book"
                },
                {
                    "interest_id":5,
                    "interest_name":"Hot Pot"
                },
                {
                    "interest_id":7,
                    "interest_name":"Swim"
                },
                {
                    "interest_id":11,
                    "interest_name":"T-Pop"
                }
            ],
            "heart_created_at":"2022-02-20T13:00:35.1232"
        }
    ]
}
`````
#### fail

`000` ( unknown )

***

### Navigates to the people that you liked page
Navigates to the people that you liked page
#### URL
`GET /youliked`

#### REQUEST BODY
REQUEST BODY

Only user_id is used in this case.

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| user_id | String | User id |
| give_to | Object[] | Person who you like object
| give_to_user_id | String | User id of the user that you give a heart |
| Fname | String | Firstname of the user that you give the heart |
| Lname | String | Lastname of the user that you give the heart |
| age | Int | Age of the user that you give the heart |
| gender | String | Gender of the user that you give the heart |
| faculty | String | Faculty of the user that you give the heart |
| interest | Object[] | Interest object
| interest_id | Int[] | Tags of interest ID of the user that you give the heart |
| interest_name | String[] | Tags of interest of the user that you give the heart |
| heart_create_at | DateTime | Time that another user you give a heart |

EXAMPLE 
```json
{
    "User_id":"2",
    "liked_you":[
        {
            "liked_you_user_id":"1",
            "Fname":"Narongrit",
            "Lname":"Waraporn",
            "age":20,
            "gender":"male",
            "faculty":"School of Information Technology",
            "interest":[
                {
                    "interest_id":2,
                    "interest_name":"Animal"
                },
                {
                    "interest_id":3,
                    "interest_name":"Book"
                },
                {
                    "interest_id":5,
                    "interest_name":"Hot Pot"
                },
                {
                    "interest_id":7,
                    "interest_name":"Swim"
                },
                {
                    "interest_id":11,
                    "interest_name":"T-Pop"
                }
            ],
            "heart_created_at":"2022-02-20T13:00:35.1232"
        }
    ]
}
```

#### fail

`000` ( unknown )

***

### Navigates to the you are match with page
Navigates to the you are match with page
#### URL
`GET /match`

#### REQUEST BODY
REQUEST BODY

Only user_id is used in this case.

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| user_id | String | User id |
| match | Object[] | People you match with object |
| give_to_user_id | String | User id of the user that you give a heart |
| Fname | String | Firstname of the user that you give the heart |
| Lname | String | Lastname of the user that you give the heart |
| heart_create_at | DateTime | Time that another user you give a heart |

EXAMPLE 
```json
{
    "User_id":"2",
    "match":[
        {
            "give_to_user_id":"1",
            "Fname":"Narongrit",
            "Lname":"Waraporn",
            "heart_created_at":"2022-02-20T13:00:35.1232"
        }
    ]
}
```
#### fail

`000` ( unknown )

***

### Navigates to the dating option page
Navigates to the dating option page
#### URL
`GET /option`

#### REQUEST BODY
REQUEST BODY

Only user_id is used in this case.

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| user_id | String | User id |
| age_min | Int | Minimum age preference |
| age_max | Int | Maximum age preference |
| gender_pref | String | Gender preference |
| useAge | Boolean | Determine whether you want to use age preference |
| faculty_pref | String[] | Faculty preference |

EXAMPLE 
```json
{
    "User_id":"2",
    "age_min":19,
    "age_max":30,
    "gender_pref":"m",
    "useAge":true,
    "faculty_pref":[
        "School of Information Technology",
        "Faculty of Engineering"
    ]
}
```
#### fail

`000` ( unknown )

***

### Submit dating option
Submit dating option
#### URL
`POST /option`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| age_min | Int | Minimum age preference |
| age_max | Int | Maximum age preference |
| gender_pref | String | Gender preference |
| useAge | Boolean | Determine whether you want to use age preference |
| faculty_pref | String[] | Faculty preference |
| hasCompleteSetting | Boolean | User has completed the setting |

EXAMPLE
```json
{
    "age_min":19,
    "age_max":30,
    "gender_pref":"m",
    "useAge":true,
    "faculty_pref":[
        "School of Information Technology",
        "Faculty of Engineering"
    ],
    "hasCompleteSetting":true
}
```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |

EXAMPLE 
```json
{
    "User_id":"2",
    "Interest":[
        {
            "interest_id":1,
            "interest_name":"Computer"
        },
        {
            "interest_id":2,
            "interest_name":"Animal"
        }
    ]
}

```
#### fail

`000` ( unknown )

***

### Updates dating option page
Updates dating options in the dating option page
#### URL
`PUT /option`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| age_min | Int | Minimum age preference |
| age_max | Int | Maximum age preference |
| gender_pref | String | Gender preference |
| useAge | Boolean | Determine whether you want to use age preference |
| faculty_pref | String[] | Faculty preference |

EXAMPLE
```json
{
    "age_min":19,
    "age_max":30,
    "gender_pref":"m",
    "useAge":true,
    "faculty_pref":[
        "School of Information Technology",
        "Faculty of Engineering"
    ]
}
```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |
| front_user_id | String | User id of the user in the front |
| back_user_id | String | User id of the user in the back |
| front_Fname | String | Firstname of the user in the front |
| back_Fname | String | Firstname of the user in the back |
| front_Lname | String | Lastname of the user in the front |
| back_Lname | String | Lastname of the user in the back |
| front_age | Int | Age of the user in the front |
| back_age | Int | Age of the user in the back |
| front_gender | String | Gender of the user in the front |
| back_gender | String | Gender of the user in the back |
| front_faculty | String | Faculty of the user in the front |
| back_faculty | String | Faculty of the user in the back |
| front_interest | Object[] | Front interest object |
| front_interest_id | Int | Tags of interest ID of the user in the front |
| back_interest | Object[] | Back interest object |
| back_interest_id | Int | Tags of interest ID of the user in the back |
| front_interest_name | String | Tags of interest of the user in the front |
| back_interest_name | String | Tags of interest of the user in the back |

EXAMPLE 
```json
{
    "User_id":"2",
    "front_user_id":"1",
    "back_user_id":"3",
    "front_Fname":"Narongrit",
    "back_Fname":"Chonlatarn",
    "front_Lname":"Waraporn",
    "back_Lname":"Arpnam",
    "front_age":20,
    "back_age":20,
    "front_gender":"male",
    "back_gender":"male",
    "front_faculty":"School of Information Technology",
    "back_faculty":"School of Information Technology",
    "front_interest":[
        {
            "front_interest_id":2,
            "front_interest_name":"Animal"
        },
        {
            "front_interest_id":3,
            "front_interest_name":"Book"
        },
        {
            "front_interest_id":5,
            "front_interest_name":"Hot Pot"
        },
        {
            "front_interest_id":7,
            "front_interest_name":"Swim"
        },
        {
            "front_interest_id":11,
            "front_interest_name":"T-Pop"
        }
    ],
    "back_interest":[
        {
            "back_interest_id":1,
            "back_interest_name":"Computer"
        },
        {
            "back_interest_id":2,
            "back_interest_name":"Animal"
        },
        {
            "back_interest_id":3,
            "back_interest_name":"Book"
        },
        {
            "back_interest_id":4,
            "back_interest_name":"Food"
        },
        {
            "back_interest_id":5,
            "back_interest_name":"Hot Pot"
        }
    ]
}
`````

#### fail

`000` ( unknown )

***

### Navigate to the interest page
Get all tag of interest
#### URL
`GET /interest`

#### REQUEST BODY
REQUEST BODY

Only user_id is used in this case.

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |
| interest | Object[] | Interest object |
| interest_id | Int | All tags of interest id |
| interest_name | String | All tags of interest name |
| chosen_interest | Object[] | Chosen Interest object |
| chosen_interest_id | Int | Chosen tags of interest id |
| chosen_interest_name | String | Chosen tags of interest name |

EXAMPLE 
```json
{
    "User_id":"2",
    "Interest":[
        {
            "interest_id":1,
            "interest_name":"Computer"
        }
    ],
    "chosen_interest":[
        {
            "chosen_interest_id":2,
            "chosen_interest_name":"Animal"
        }
    ]
}
```

#### fail

`000` ( unknown )

***

### Sets tags of interest page for the first time
Sets tags of interest for the first time

#### URL
`POST /interest`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| interest_id | Int[] | The user chose 5 tags of interest |

EXAMPLE 
```json
{
    "interest_id":[
        1,
        2,
        3,
        4,
        5
    ]
}
```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |
| front_user_id | String | User id of the user in the front |
| back_user_id | String | User id of the user in the back |
| front_Fname | String | Firstname of the user in the front |
| back_Fname | String | Firstname of the user in the back |
| front_Lname | String | Lastname of the user in the front |
| back_Lname | String | Lastname of the user in the back |
| front_age | Int | Age of the user in the front |
| back_age | Int | Age of the user in the back |
| front_gender | String | Gender of the user in the front |
| back_gender | String | Gender of the user in the back |
| front_faculty | String | Faculty of the user in the front |
| back_faculty | String | Faculty of the user in the back |
| front_interest | Object[] | Front interest object |
| front_interest_id | Int | Tags of interest ID of the user in the front |
| back_interest | Object[] | Back interest object |
| back_interest_id | Int | Tags of interest ID of the user in the back |
| front_interest_name | String | Tags of interest of the user in the front |
| back_interest_name | String | Tags of interest of the user in the back |

EXAMPLE 
```json
{
   "User_id":"2",
   "front_user_id":"1",
   "back_user_id":"3",
   "front_Fname":"Narongrit",
   "back_Fname":"Chonlatarn",
   "front_Lname":"Waraporn",
   "back_Lname":"Arpnam",
   "front_age":20,
   "back_age":20,
   "front_gender":"male",
   "back_gender":"male",
   "front_faculty":"School of Information Technology",
   "back_faculty":"School of Information Technology",
   "front_interest":[
      {
         "front_interest_id":2,
         "front_interest_name":"Animal"
      },
      {
         "front_interest_id":3,
         "front_interest_name":"Book"
      },
      {
         "front_interest_id":5,
         "front_interest_name":"Hot Pot"
      },
      {
         "front_interest_id":7,
         "front_interest_name":"Swim"
      },
      {
         "front_interest_id":11,
         "front_interest_name":"T-Pop"
      }
   ],
   "back_interest":[
      {
         "back_interest_id":1,
         "back_interest_name":"Computer"
      },
      {
         "back_interest_id":2,
         "back_interest_name":"Animal"
      },
      {
         "back_interest_id":3,
         "back_interest_name":"Book"
      },
      {
         "back_interest_id":4,
         "back_interest_name":"Food"
      },
      {
         "back_interest_id":5,
         "back_interest_name":"Hot Pot"
      }
   ]
}
```

#### fail

`000` ( unknown )

***

### Updates tags of interest
Updates tags of interest

#### URL
`PUT /interest`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| interest_id | Int[] | The user chose 5 tags of interest |

EXAMPLE 
```json
{
    "interest_id":[
        1,
        2,
        3,
        4,
        5
    ]
}

```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |
| front_user_id | String | User id of the user in the front |
| back_user_id | String | User id of the user in the back |
| front_Fname | String | Firstname of the user in the front |
| back_Fname | String | Firstname of the user in the back |
| front_Lname | String | Lastname of the user in the front |
| back_Lname | String | Lastname of the user in the back |
| front_age | Int | Age of the user in the front |
| back_age | Int | Age of the user in the back |
| front_gender | String | Gender of the user in the front |
| back_gender | String | Gender of the user in the back |
| front_faculty | String | Faculty of the user in the front |
| back_faculty | String | Faculty of the user in the back |
| front_interest | Object[] | Front interest object |
| front_interest_id | Int | Tags of interest ID of the user in the front |
| back_interest | Object[] | Back interest object |
| back_interest_id | Int | Tags of interest ID of the user in the back |
| front_interest_name | String | Tags of interest of the user in the front |
| back_interest_name | String | Tags of interest of the user in the back |

EXAMPLE 
```json
{
    "User_id":"2",
    "front_user_id":"1",
    "back_user_id":"3",
    "front_Fname":"Narongrit",
    "back_Fname":"Chonlatarn",
    "front_Lname":"Waraporn",
    "back_Lname":"Arpnam",
    "front_age":20,
    "back_age":20,
    "front_gender":"male",
    "back_gender":"male",
    "front_faculty":"School of Information Technology",
    "back_faculty":"School of Information Technology",
    "front_interest":[
        {
            "front_interest_id":2,
            "front_interest_name":"Animal"
        },
        {
            "front_interest_id":3,
            "front_interest_name":"Book"
        },
        {
            "front_interest_id":5,
            "front_interest_name":"Hot Pot"
        },
        {
            "front_interest_id":7,
            "front_interest_name":"Swim"
        },
        {
            "front_interest_id":11,
            "front_interest_name":"T-Pop"
        }
    ],
    "back_interest":[
        {
            "back_interest_id":1,
            "back_interest_name":"Computer"
        },
        {
            "back_interest_id":2,
            "back_interest_name":"Animal"
        },
        {
            "back_interest_id":3,
            "back_interest_name":"Book"
        },
        {
            "back_interest_id":4,
            "back_interest_name":"Food"
        },
        {
            "back_interest_id":5,
            "back_interest_name":"Hot Pot"
        }
    ]
}
`````


#### fail

`000` ( unknown )

***

### Search for the interest tag
Search a word for the interest tag
#### URL
`GET /query`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| search_input | String | Search Input |

EXAMPLE 
```json
{
    "search_input":"com"
}
```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| interest | Object[] | Interest object
| interest_id | Int[] | tags of interest id |
| interest_name | String[] | tags of interest name |
| chosen_interest | Object[] | Chosen Interest object
| chosen_interest_id | Int[] | Chosen tags of interest id |
| chosen_interest_name | String[] | Chosen tags of interest name |

EXAMPLE 
```json
{
   "interest":[
       {
           "interest_id":1,
           "interest_name":"Computer"
       }
   ],
   "chosen_interest":[
       {
           "interest_id":9,
           "interest_name":"Computer Science"
       }
   ]
}

```

#### fail

`000` ( unknown )

***

### Navigates to tutorial page / Go back to the first tutorial page
Navigates to tutorial page / Go back to the first tutorial page
#### URL
`GET /tutorial/1`

#### REQUEST BODY
REQUEST BODY

This page does not require a request from the database.

#### success
RESPONSE

This page does not require a response from the database.

#### fail

`000` ( unknown )

***

### Gets the next tutorial page / Go back to the previous tutorial page (except the first page)
Gets the next tutorial page / Go back to the previous tutorial page (except the first page)
#### URL
`GET /tutorial/:id`

#### REQUEST BODY
REQUEST BODY

This page does not require a request from the database. Only the .gif image is required.

#### success
RESPONSE

This page does not require a response from the database. Only the .gif image is required.

#### fail

`000` ( unknown )

***

### Finishes the tutorial page
Finishes the tutorial page
#### URL
`POST /tutorial/:id`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| hasCompleteTutorial | Boolean | User has complete the tutorial |

EXAMPLE 
```json
{
    "hasCompleteTutorial":true
}
```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |
| front_user_id | String | User id of the user in the front |
| back_user_id | String | User id of the user in the back |
| front_Fname | String | Firstname of the user in the front |
| back_Fname | String | Firstname of the user in the back |
| front_Lname | String | Lastname of the user in the front |
| back_Lname | String | Lastname of the user in the back |
| front_age | Int | Age of the user in the front |
| back_age | Int | Age of the user in the back |
| front_gender | String | Gender of the user in the front |
| back_gender | String | Gender of the user in the back |
| front_faculty | String | Faculty of the user in the front |
| back_faculty | String | Faculty of the user in the back |
| front_interest | Object[] | Front interest object |
| front_interest_id | Int | Tags of interest ID of the user in the front |
| back_interest | Object[] | Back interest object |
| back_interest_id | Int | Tags of interest ID of the user in the back |
| front_interest_name | String | Tags of interest of the user in the front |
| back_interest_name | String | Tags of interest of the user in the back |

EXAMPLE 
```json
{
    "User_id":"2",
    "front_user_id":"1",
    "back_user_id":"3",
    "front_Fname":"Narongrit",
    "back_Fname":"Chonlatarn",
    "front_Lname":"Waraporn",
    "back_Lname":"Arpnam",
    "front_age":20,
    "back_age":20,
    "front_gender":"male",
    "back_gender":"male",
    "front_faculty":"School of Information Technology",
    "back_faculty":"School of Information Technology",
    "front_interest":[
        {
            "front_interest_id":2,
            "front_interest_name":"Animal"
        },
        {
            "front_interest_id":3,
            "front_interest_name":"Book"
        },
        {
            "front_interest_id":5,
            "front_interest_name":"Hot Pot"
        },
        {
            "front_interest_id":7,
            "front_interest_name":"Swim"
        },
        {
            "front_interest_id":11,
            "front_interest_name":"T-Pop"
        }
    ],
    "back_interest":[
        {
            "back_interest_id":1,
            "back_interest_name":"Computer"
        },
        {
            "back_interest_id":2,
            "back_interest_name":"Animal"
        },
        {
            "back_interest_id":3,
            "back_interest_name":"Book"
        },
        {
            "back_interest_id":4,
            "back_interest_name":"Food"
        },
        {
            "back_interest_id":5,
            "back_interest_name":"Hot Pot"
        }
    ]
}
```

#### fail

`000` ( unknown )

***

### Navigate to the all activity poll page
Navigate to the all activity poll page
#### URL
`GET /poll`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| interest_id | Int[] | Tags of interest ID of the user |


EXAMPLE 
```json
{
    "interest_id":[
        16,
        12
    ]
}
```


#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| poll | Object[] | Poll object |
| poll_id | Int | Poll id |
| poll_user_id | String | Id of user who creates the poll |
| Fname | String | first name of user who creates the poll |
| Lname | String | last name of user who creates the poll |
| poll_header | String | The header of the poll |
| poll_place | String | The place to meet |
| poll_appoint_at | DateTime | The date and time that we will meet |
| poll_text | String | The description of the poll |
| participant_min | Int | Minimum participant required to join the activity |
| participant_max | Int | Maximum participant required to join the activity
| isOpen | Boolean | Determine if the poll is opened or not |
| poll_create_at | DateTime | The date and time that this poll is created |
| activity_interest_id | Int[] | Tags of interest ID of the user |

EXAMPLE 
```json
{
    "poll":[
        {
            "poll_id":21312,
            "poll_user_id":"8",
            "Fname":"Somchai",
            "Lname":"Choncharleankun",
            "poll_header":"Let’s eat lunch together",
            "poll_place":"KFC in KMUTT",
            "poll_appoint_at":"2022-02-20T13:00:35.1232",
            "poll_text":"Let’s eat Pad Thai together. I’m very hungry now !",
            "participant_min":2,
            "participant_max":5,
            "isOpen":true,
            "poll_create_at":"2022-02-20T12:00:35.1232",
            "activity_interest_id":[
                16,
                12
            ]
        }
    ]
}
```

#### fail

`000` ( unknown )

***

### Navigate to the your activity poll page
Navigate to the your activity poll page
#### URL
`GET /poll/yourpoll`

#### REQUEST BODY
REQUEST BODY

Only user_id is used in this case.

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| poll | Object[] | Poll object
| poll_id | Int | Poll id |
| poll_user_id | String | Id of user who creates the poll |
| Fname | String | first name of user who creates the poll |
| Lname | String | last name of user who creates the poll |
| poll_header | String | The header of the poll |
| poll_place | String | The place to meet |
| poll_appoint_at | DateTime | The date and time that we will meet |
| poll_text | String | The description of the poll |
| participant_min | Int | Minimum participant required to join the activity |
| participant_max | Int | Maximum participant required to join the activity
| isOpen | Boolean | Determine if the poll is opened or not |
| poll_create_at | DateTime | The date and time that this poll is created |
| applicant | Object[] | Applicant Object
| applicant_user_id | String | Applicant user id |
| isAccepted | Boolean | Determine whether the user has been accepted to the activity or not |

EXAMPLE 
```json
{
    "poll":[
        {
            "poll_id":21312,
            "poll_user_id":"8",
            "Fname":"Somchai",
            "Lname":"Choncharleankun",
            "poll_header":"Let’s eat lunch together",
            "poll_place":"KFC in KMUTT",
            "poll_appoint_at":"2022-02-20T13:00:35.1232",
            "poll_text":"Let’s eat Pad Thai together. I’m very hungry now !",
            "participant_min":2,
            "participant_max":5,
            "isOpen":true,
            "poll_create_at":"2022-02-20T12:00:35.1232",
            "applicant":[
                {
                    "applicant_user_id":"6",
                    "isAccepted":false
                }
            ]
        }
    ]
}
```

#### fail

`000` ( unknown )

***


### Navigate to the applied activity poll page
Navigate to the applied activity poll page
#### URL
`GET /poll/appliedpoll`

#### REQUEST BODY
REQUEST BODY

Only user_id is used in this case.


#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| poll | Object[] | Poll object |
| poll_id | Int | Poll id |
| poll_user_id | String | Id of user who creates the poll |
| Fname | String | first name of user who creates the poll |
| Lname | String | last name of user who creates the poll |
| poll_header | String | The header of the poll |
| poll_place | String | The place to meet |
| poll_appoint_at | DateTime | The date and time that we will meet |
| poll_text | String | The description of the poll |
| participant_min | Int | Minimum participant required to join the activity |
| participant_max | Int | Maximum participant required to join the activity |
| isOpen | Boolean | Determine if the poll is opened or not |
| poll_create_at | DateTime | The date and time that this poll is created |
| applicant | Object[] | Applicant Object |
| applicant_user_id | String | user id of applicant
| isAccepted | Boolean | Determine whether the user has been accepted to the activity or not |
| applicant_register_at | DateTime | The date and time an applicant has applied for the poll

EXAMPLE 
```json
{
    "poll":[
        {
            "poll_id":21312,
            "poll_user_id":"8",
            "Fname":"Somchai",
            "Lname":"Choncharleankun",
            "poll_header":"Let’s eat lunch together",
            "poll_place":"KFC in KMUTT",
            "poll_appoint_at":"2022-02-20T13:00:35.1232",
            "poll_text":"Let’s eat Pad Thai together. I’m very hungry now !",
            "participant_min":2,
            "participant_max":5,
            "isOpen":true,
            "poll_create_at":"2022-02-20T12:00:35.1232",
            "applicant":[
                {
                    "applicant_user_id":"9",
                    "isAccepted":true,
                    "applicant_register_at":"2022-02-20T12:30:35.1232"
                }
            ]
        }
    ]
}
```

#### fail

`000` ( unknown )

***



### Navigate to the create a poll page
Navigate to the create a poll page
#### URL
`GET /poll/create`

#### REQUEST BODY
REQUEST BODY

Only user_id is used in this case.


#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| Interest | Object[] | Interest object
| interest_id | Int | Tags of interest ID to be used for the poll’s topic |
| interest_name | String | Tags of interest of the user to be used for the poll’s topic |
| favorite_res | Object[] | Favorite restaurant object |
| favorite_res_id | String | The restaurant id |
| name | String | The name of the restaurant |

EXAMPLE 
```json
{
    "interest":[
        {
            "interest_id":16,
            "interest_name":"Restaurant"
        }
    ],
    "favorite_res":[
        {
            "favorite_res_id":"asd123h6l",
            "name":"Pollerlos"
        },
        {
            "favorite_res_id":"asd123zsd",
            "name":"KFC"
        }
    ]
}
```

#### fail

`000` ( unknown )

***

### Navigate to your poll
Navigate to your poll (only 1)
#### URL
`GET /poll/yourpoll/:id`

#### REQUEST BODY
REQUEST BODY

Only user_id is used in this case.

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| poll_id | Int | Poll id |
| poll_user_id | String | Id of user who creates the poll |
| Fname | String | first name of user who creates the poll |
| Lname | String | last name of user who creates the poll |
| poll_header | String | The header of the poll |
| poll_place | String | The place to meet |
| poll_appoint_at | DateTime | The date and time that we will meet |
| poll_text | String | The description of the poll |
| participant_min | Int | Minimum participant required to join the activity |
| participant_max | Int | Maximum participant required to join the activity
| isOpen | Boolean | Determine if the poll is opened or not |
| poll_create_at | DateTime | The date and time that this poll is created |
| applicant | Object[] | Applicant object
| applicant_user_id | String[] | user id of applicant
| isAccepted | Boolean[] | Determine whether the user has been accepted to the activity or not |
| applicant_register_at | DateTime[] | The date and time an applicant has applied for the poll

EXAMPLE 
```json
{
    "poll_id":21312,
    "poll_user_id":"8",
    "Fname":"Somchai",
    "Lname":"Choncharleankun",
    "poll_header":"Let’s eat lunch together",
    "poll_place":"KFC in KMUTT",
    "poll_appoint_at":"2022-02-20T13:00:35.1232",
    "poll_text":"Let’s eat Pad Thai together. I’m very hungry now !",
    "participant_min":2,
    "participant_max":5,
    "isOpen":true,
    "poll_create_at":"2022-02-20T12:00:35.1232",
    "applicant":[
        {
            "applicant_user_id":"9",
            "isAccepted":true,
            "applicant_register_at":"2022-02-20T12:30:35.1232"
        }
    ]
}
```


#### fail

`000` ( unknown )

***

### Accept the applicant
Accept the applicant
#### URL
`PUT /poll/yourpoll/:id`

#### REQUEST BODY
REQUEST BODY

| Parameter | Type | Description |
|----------|:-------------:|------:|
| poll_id | Int | Poll id |
| applicant_user_id | String[] | Applicant User Id
| isAccepted | Boolean | Determine whether the applicant has been accepted to the activity or not |

EXAMPLE 
```json
{
    "poll_id":123,
    "applicant_user_id":"9",
    "isAccepted":true
}
```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| poll_id | Int | Poll id |
| poll_user_id | String | Id of user who creates the poll |
| Fname | String | first name of user who creates the poll |
| Lname | String | last name of user who creates the poll |
| poll_header | String | The header of the poll |
| poll_place | String | The place to meet |
| poll_appoint_at | DateTime | The date and time that we will meet |
| poll_text | String | The description of the poll |
| participant_min | Int | Minimum participant required to join the activity |
| participant_max | Int | Maximum participant required to join the activity
| isOpen | Boolean | Determine if the poll is opened or not |
| poll_create_at | DateTime | The date and time that this poll is created |
| applicant | Object[] | Applicant object
| applicant_user_id | String[] | user id of applicant
| isAccepted | Boolean[] | Determine whether the user has been accepted to the activity or not |
| applicant_register_at | DateTime[] | The date and time an applicant has applied for the poll

EXAMPLE 
```json
{
    "poll_id":21312,
    "poll_user_id":"8",
    "Fname":"Somchai",
    "Lname":"Choncharleankun",
    "poll_header":"Let’s eat lunch together",
    "poll_place":"KFC in KMUTT",
    "poll_appoint_at":"2022-02-20T13:00:35.1232",
    "poll_text":"Let’s eat Pad Thai together. I’m very hungry now !",
    "participant_min":2,
    "participant_max":5,
    "isOpen":true,
    "poll_create_at":"2022-02-20T12:00:35.1232",
    "applicant":[
        {
            "applicant_user_id":"9",
            "isAccepted":true,
            "applicant_register_at":"2022-02-20T12:30:35.1232"
        }
    ]
}
```

#### fail

`000` ( unknown )

### Close the poll
Close the poll
#### URL
`PUT /poll/yourpoll/:id`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| poll_id | Int | your poll id |
| isOpen | Boolean | Determine if the poll is currently opened |


EXAMPLE 
```json
{
    "poll_id":3463454,
    "isOpen":false
}
```


#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| poll | Object[] | Poll object
| poll_id | Int | Poll id |
| poll_user_id | String | Id of user who creates the poll |
| Fname | String | first name of user who creates the poll |
| Lname | String | last name of user who creates the poll |
| poll_header | String | The header of the poll |
| poll_place | String | The place to meet |
| poll_appoint_at | DateTime | The date and time that we will meet |
| poll_text | String | The description of the poll |
| participant_min | Int | Minimum participant required to join the activity |
| participant_max | Int | Maximum participant required to join the activity
| isOpen | Boolean | Determine if the poll is opened or not |
| poll_create_at | DateTime | The date and time that this poll is created |
| applicant | Object[] | Applicant Object
| applicant_user_id | String | Applicant user id |
| isAccepted | Boolean | Determine whether the user has been accepted to the activity or not |

EXAMPLE 
```json
{
    "poll":[
        {
            "poll_id":21312,
            "poll_user_id":"8",
            "Fname":"Somchai",
            "Lname":"Choncharleankun",
            "poll_header":"Let’s eat lunch together",
            "poll_place":"KFC in KMUTT",
            "poll_appoint_at":"2022-02-20T13:00:35.1232",
            "poll_text":"Let’s eat Pad Thai together. I’m very hungry now !",
            "participant_min":2,
            "participant_max":5,
            "isOpen":true,
            "poll_create_at":"2022-02-20T12:00:35.1232",
            "applicant":[
                {
                    "applicant_user_id":"6",
                    "isAccepted":false
                }
            ]
        }
    ]
}
```

#### fail

`000` ( unknown )

***

### Close and accept all applicants
Close the poll and accept all applicants
#### URL
`PUT /poll/yourpoll/:id`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| poll_id | Int | your poll id |
| isOpen | Boolean | Determine if the poll is currently opened |
| applicant | Object[] | Applicant object
| applicant_user_id | String[] | Applicant User Id
| isAccepted | Boolean[] | Determine whether the applicant has been accepted to the activity or not |


EXAMPLE 
```json
{
    "poll_id":3463454,
    "isOpen":false,
    "applicant":[
        {
            "applicant_user_id":"9",
            "isAccepted":true
        },
        {
            "applicant_user_id":"10",
            "isAccepted":true
        }
    ]
}
```


#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| poll | Object[] | Poll object
| poll_id | Int | Poll id |
| poll_user_id | String | Id of user who creates the poll |
| Fname | String | first name of user who creates the poll |
| Lname | String | last name of user who creates the poll |
| poll_header | String | The header of the poll |
| poll_place | String | The place to meet |
| poll_appoint_at | DateTime | The date and time that we will meet |
| poll_text | String | The description of the poll |
| participant_min | Int | Minimum participant required to join the activity |
| participant_max | Int | Maximum participant required to join the activity
| isOpen | Boolean | Determine if the poll is opened or not |
| poll_create_at | DateTime | The date and time that this poll is created |
| applicant | Object[] | Applicant Object
| applicant_user_id | String | Applicant user id |
| isAccepted | Boolean | Determine whether the user has been accepted to the activity or not |

EXAMPLE 
```json
{
    "poll":[
        {
            "poll_id":21312,
            "poll_user_id":"8",
            "Fname":"Somchai",
            "Lname":"Choncharleankun",
            "poll_header":"Let’s eat lunch together",
            "poll_place":"KFC in KMUTT",
            "poll_appoint_at":"2022-02-20T13:00:35.1232",
            "poll_text":"Let’s eat Pad Thai together. I’m very hungry now !",
            "participant_min":2,
            "participant_max":5,
            "isOpen":true,
            "poll_create_at":"2022-02-20T12:00:35.1232",
            "applicant":[
                {
                    "applicant_user_id":"6",
                    "isAccepted":false
                }
            ]
        }
    ]
}
```

#### fail

`000` ( unknown )

***

### Delete the poll
Delete the poll
#### URL
`DELETE /poll/yourpoll/:id`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| poll_id | Int | your poll id |


EXAMPLE 
```json
{
    "poll_id":3463454
}
```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| poll | Object[] | Poll object
| poll_id | Int | Poll id |
| poll_user_id | String | Id of user who creates the poll |
| Fname | String | first name of user who creates the poll |
| Lname | String | last name of user who creates the poll |
| poll_header | String | The header of the poll |
| poll_place | String | The place to meet |
| poll_appoint_at | DateTime | The date and time that we will meet |
| poll_text | String | The description of the poll |
| participant_min | Int | Minimum participant required to join the activity |
| participant_max | Int | Maximum participant required to join the activity
| isOpen | Boolean | Determine if the poll is opened or not |
| poll_create_at | DateTime | The date and time that this poll is created |
| applicant | Object[] | Applicant Object
| applicant_user_id | String | Applicant user id |
| isAccepted | Boolean | Determine whether the user has been accepted to the activity or not |

EXAMPLE 
```json
{
    "poll":[
        {
            "poll_id":21312,
            "poll_user_id":"8",
            "Fname":"Somchai",
            "Lname":"Choncharleankun",
            "poll_header":"Let’s eat lunch together",
            "poll_place":"KFC in KMUTT",
            "poll_appoint_at":"2022-02-20T13:00:35.1232",
            "poll_text":"Let’s eat Pad Thai together. I’m very hungry now !",
            "participant_min":2,
            "participant_max":5,
            "isOpen":true,
            "poll_create_at":"2022-02-20T12:00:35.1232",
            "applicant":[
                {
                    "applicant_user_id":"6",
                    "isAccepted":false
                }
            ]
        }
    ]
}
```

#### fail

`000` ( unknown )

***

### Create the poll
Create the poll
#### URL
`POST /poll/create`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| poll_header | String | The header of the poll |
| poll_place | String | The place to meet |
| poll_appoint_at | DateTime | The date and time that we will meet |
| poll_text | String | The description of the poll |
| participant_min | Int | Minimum participant required to join the activity |
| participant_max | Int | Maximum participant required to join the activity
| isOpen | Boolean | Determine if the poll is opened or not |
| poll_create_at | DateTime | The date and time that this poll is created |

EXAMPLE 
```json
{
    "poll_header":"Let’s eat lunch together",
    "poll_place":"KFC in KMUTT",
    "poll_appoint_at":"2022-02-20T13:00:35.1232",
    "poll_text":"Let’s eat Pad Thai together. I’m very hungry now !",
    "participant_min":2,
    "participant_max":5,
    "isOpen":true,
    "poll_create_at":"2022-02-20T12:00:35.1232"
}
```


#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| poll | Object[] | Poll object |
| poll_id | Int | Poll id |
| poll_user_id | String | Id of user who creates the poll |
| Fname | String | first name of user who creates the poll |
| Lname | String | last name of user who creates the poll |
| poll_header | String | The header of the poll |
| poll_place | String | The place to meet |
| poll_appoint_at | DateTime | The date and time that we will meet |
| poll_text | String | The description of the poll |
| participant_min | Int | Minimum participant required to join the activity |
| participant_max | Int | Maximum participant required to join the activity
| isOpen | Boolean | Determine if the poll is opened or not |
| poll_create_at | DateTime | The date and time that this poll is created |
| activity_interest_id | Int[] | Tags of interest ID of the user |

EXAMPLE 
```json
{
    "poll":[
        {
            "poll_id":21312,
            "poll_user_id":"8",
            "Fname":"Somchai",
            "Lname":"Choncharleankun",
            "poll_header":"Let’s eat lunch together",
            "poll_place":"KFC in KMUTT",
            "poll_appoint_at":"2022-02-20T13:00:35.1232",
            "poll_text":"Let’s eat Pad Thai together. I’m very hungry now !",
            "participant_min":2,
            "participant_max":5,
            "isOpen":true,
            "poll_create_at":"2022-02-20T12:00:35.1232",
            "activity_interest_id":[
                16,
                12
            ]
        }
    ]
}
```

#### fail

`000` ( unknown )

***

### Apply for an activity
Apply for an activity
#### URL
`PUT /poll`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| poll_id | Int | Poll id
| isAccepted | Boolean | Determine whether the applicant has been accepted to the activity or not |
| applicant_register_at | DateTime | The date and time the applicant has register the activity |

EXAMPLE 
```json
{
    "poll_id":123,
    "isAccepted":false,
    "applicant_register_at":"2022-02-20T12:30:35.1232"
}
```


#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| poll | Object[] | Poll object |
| poll_id | Int | Poll id |
| poll_user_id | String | Id of user who creates the poll |
| Fname | String | first name of user who creates the poll |
| Lname | String | last name of user who creates the poll |
| poll_header | String | The header of the poll |
| poll_place | String | The place to meet |
| poll_appoint_at | DateTime | The date and time that we will meet |
| poll_text | String | The description of the poll |
| participant_min | Int | Minimum participant required to join the activity |
| participant_max | Int | Maximum participant required to join the activity
| isOpen | Boolean | Determine if the poll is opened or not |
| poll_create_at | DateTime | The date and time that this poll is created |
| activity_interest_id | Int[] | Tags of interest ID of the user |

EXAMPLE 
```json
{
    "poll":[
        {
            "poll_id":21312,
            "poll_user_id":"8",
            "Fname":"Somchai",
            "Lname":"Choncharleankun",
            "poll_header":"Let’s eat lunch together",
            "poll_place":"KFC in KMUTT",
            "poll_appoint_at":"2022-02-20T13:00:35.1232",
            "poll_text":"Let’s eat Pad Thai together. I’m very hungry now !",
            "participant_min":2,
            "participant_max":5,
            "isOpen":true,
            "poll_create_at":"2022-02-20T12:00:35.1232",
            "activity_interest_id":[
                16,
                12
            ]
        }
    ]
}
```


#### fail

`000` ( unknown )

***

### Navigates to the rating page
Get all the user you are friended with
#### URL
`GET /rating`

#### REQUEST BODY
REQUEST BODY

Only user_id is used in this case.

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |
| another_user | Object[] | Another user object
| Another_user_id | String | Your friend’s user id |
| Status | Boolean | Status between you and your friend |
| Fname | String | Your friend first name |
| Lname | String | Your friend last name |
| Rate_score | Int | The rate score that you give to your friend |

EXAMPLE 
```json
{
    "another_user":[
        {
            "User_id":"2",
            "another_user_id":"1",
            "status":true,
            "Fname":"Narongrit",
            "Lname":"Waraporn",
            "rate_score":10
        }
    ]
}
```

#### fail

`000` ( unknown )

***

### Gives the rating
Give that user the rating when the score is currently not been given
#### URL
`POST /rating`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| rate_for_user_id | String | The user you will rate for’s user id |
| rate_score | Int | The rate score that you give to your friend |

EXAMPLE 
```json
{
    "rate_for_user_id":"1",
    "rate_score":10
}
```


#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |
| another_user | Object[] | Another user object
| Another_user_id | String | Your friend’s user id |
| Status | Boolean | Status between you and your friend |
| Fname | String | Your friend first name |
| Lname | String | Your friend last name |
| Rate_score | Int | The rate score that you give to your friend |

EXAMPLE 
```json
{
    "another_user":[
        {
            "User_id":"2",
            "another_user_id":"1",
            "status":true,
            "Fname":"Narongrit",
            "Lname":"Waraporn",
            "rate_score":10
        }
    ]
}
```

#### fail

`000` ( unknown )

***

### Changes the rating
Change the rating of another user 
#### URL
`PUT /rating`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| rate_for_user_id | String | The user you will rate for’s user id |
| rate_score | Int | The rate score that you give to your friend |

EXAMPLE 
```json
{
    "rate_for_user_id":"1",
    "rate_score":10
}
```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |
| another_user | Object[] | Another user object
| Another_user_id | String | Your friend’s user id |
| Status | Boolean | Status between you and your friend |
| Fname | String | Your friend first name |
| Lname | String | Your friend last name |
| Rate_score | Int | The rate score that you give to your friend |

EXAMPLE 
```json
{
    "another_user":[
        {
            "User_id":"2",
            "another_user_id":"1",
            "status":true,
            "Fname":"Narongrit",
            "Lname":"Waraporn",
            "rate_score":10
        }
    ]
}
```

#### fail

`000` ( unknown )

***

### Deletes the rating
Delete the rating of another user 
#### URL
`DELETE /rating`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| rate_for_user_id | String | The user you will rate for’s user id |
| rate_score | Int | The rate score that you give to your friend |

EXAMPLE 
```json
{
    "rate_for_user_id":"1",
    "rate_score":10
}
```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |
| another_user | Object[] | Another user object
| Another_user_id | String | Your friend’s user id |
| Status | Boolean | Status between you and your friend |
| Fname | String | Your friend first name |
| Lname | String | Your friend last name |
| Rate_score | Int | The rate score that you give to your friend |

EXAMPLE 
```json
{
    "another_user":[
        {
            "User_id":"2",
            "another_user_id":"1",
            "status":true,
            "Fname":"Narongrit",
            "Lname":"Waraporn",
            "rate_score":10
        }
    ]
}
```

#### fail

`000` ( unknown )

***

### Use search function to get the name
Get all the user according to the name you search
#### URL
`GET /rating/query`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| search_input | String | Search Input |

EXAMPLE 
```json
{
    "search_input":"Narongrit Wa"
}
```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |
| another_user | Object[] | Another user object
| Another_user_id | String | Your friend’s user id |
| Status | Boolean | Status between you and your friend |
| Fname | String | Your friend first name |
| Lname | String | Your friend last name |
| Rate_score | Int | The rate score that you give to your friend |

EXAMPLE 
```json
{
    "another_user":[
        {
            "User_id":"2",
            "another_user_id":"1",
            "status":true,
            "Fname":"Narongrit",
            "Lname":"Waraporn",
            "rate_score":10
        }
    ]
}
```

#### fail

`000` ( unknown )

***


