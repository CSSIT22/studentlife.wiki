# Using for Dating & Finding Friend's module (Only for Rating page)
## \*\*\*The array and fail status are not correct yet. We will fix them by Monday, October 31, 2022.
**this path goes under /rating/*****

### Navigates to the rating page
Get all the user you are friended with
#### URL
`GET /`

#### REQUEST BODY
REQUEST BODY

| Parameter | Type | Description |
|----------|:-------------:|------:|
| Another_user_id | String | Your friend’s user id |
| Status | Boolean | Status between you and your friend |

EXAMPLE
```
{ another_user_id: “1”,
  status: True }
```


#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |
| Another_user_id | String | Your friend’s user id |
| Status | Boolean | Status between you and your friend |
| Fname | String | Your friend first name |
| Lname | String | Your friend last name |
| Rate_score | Int | The rate score that you give to your friend |

EXAMPLE 
```
{ User_id: “2”,
  another_user_id: “1”,
  status: True,
  Fname: “Narongrit”,
  Lname: “Waraporn”,
  rate_score: 10 }
```

#### fail

`000` ( unknown )

***

### Gives the rating
Give that user the rating when the score is currently not been given
#### URL
`POST /`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| rate_for_user_id | String | The user you will rate for’s user id |
| rate_score | Int | The rate score that you give to your friend |

EXAMPLE 
```
{  rate_for_user_id: “1”,
   rate_score : 10 }
```


#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |
| Another_user_id | String | Your friend’s user id |
| Status | Boolean | Status between you and your friend |
| Fname | String | Your friend first name |
| Lname | String | Your friend last name |
| Rate_score | Int | The rate score that you give to your friend |

EXAMPLE 
```
{ User_id: “2”,
  another_user_id: “1”,
  status: True,
  Fname: “Narongrit”,
  Lname:  “Waraporn”,
  rate_score: 10 }
```

#### fail

`000` ( unknown )

***

### Changes the rating
Change the rating of another user 
#### URL
`PUT /`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| rate_for_user_id | String | The user you will rate for’s user id |
| rate_score | Int | The rate score that you give to your friend |

EXAMPLE 
```
{  rate_for_user_id: “1”,
   rate_score : 10 }
```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |
| Another_user_id | String | Your friend’s user id |
| Status | Boolean | Status between you and your friend |
| Fname | String | Your friend first name |
| Lname | String | Your friend last name |
| Rate_score | Int | The rate score that you give to your friend |

EXAMPLE 
```
{ User_id: “2”,
  another_user_id: “1”,
  status: True,
  Fname: “Narongrit”,
  Lname:  “Waraporn”,
  rate_score: 10 }
```

#### fail

`000` ( unknown )

***

### Deletes the rating
Delete the rating of another user 
#### URL
`DELETE /`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| rate_for_user_id | String | The user you will rate for’s user id |
| rate_score | Int | The rate score that you give to your friend |

EXAMPLE 
```
{  rate_for_user_id: “1”,
   rate_score : 10 }
```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |
| Another_user_id | String | Your friend’s user id |
| Status | Boolean | Status between you and your friend |
| Fname | String | Your friend first name |
| Lname | String | Your friend last name |
| Rate_score | Int | The rate score that you give to your friend |

EXAMPLE 
```
{ User_id: “2”,
  another_user_id: “1”,
  status: True,
  Fname: “Narongrit”,
  Lname: “Waraporn”,
  rate_score: 10 }
```

#### fail

`000` ( unknown )

***

### Use search function to get the name
Get all the user according to the name you search
#### URL
`GET /query`

#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| Another_user_id | String | Your friend’s user id |
| Status | Boolean | Status between you and your friend |

EXAMPLE 
```
{ another_user_id: “1”,
  status: True }
```

#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_id | String | User id |
| Another_user_id | String | Your friend’s user id |
| Status | Boolean | Status between you and your friend |
| Fname | String | Your friend first name |
| Lname | String | Your friend last name |
| Rate_score | Int | The rate score that you give to your friend |

EXAMPLE 
```
{ User_id: “2”,
  another_user_id: “1”,
  status: True,
  Fname: “Narongrit”,
  Lname: “Waraporn”,
  rate_score: 10 }
```

#### fail

`000` ( unknown )

***