# Shop Review Module #
### Add Review ###
Create new review
#### URL ####
`POST /review`

#### REQUEST BODY ####
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| Shop_ID | int | Shop_ID |
| Restaurant_ID | int | Restaurant_ID |
| User_ID | String | User_ID |
| Review_ID | int | Review_ID |
| ReviewDate | DateTime | Post time (YYYY-MM-DD HH:mm:ss) |
| ReviewText | String | Text of review |
| ReviewImage | Bytea | Image with review |
| Amount_Rate | int | Amout of rate |

EXAMPLE
```
{
Shop_ID : "1"
ResTaurant_ID = "null"
User_ID = "03"
Review_ID = "2"
ReviewDate = "2022-04-15 17:20:46"
ReviewText = "อร่อยมากๆเลยคร้าบบบ~~~"
ReviewImage = "03"
Amount_Rate = "5"
}
```
#### success ####
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| Shop_ID | int | Shop_ID |
| Restaurant_ID | int | Restaurant_ID |
| User_ID | String | User_ID |
| Review_ID | int | Review_ID |
| ReviewDate | DateTime | Post time (YYYY-MM-DD HH:mm:ss) |
| ReviewText | String | Text of review |
| ReviewImage | Bytea | Image with review |
| Amount_Rate | int | Amout of rate |
| AmountLike | int | Amount of like |

EXAMPLE
```
{
Shop_ID : "1"
ResTaurant_ID = "null"
User_ID = "03"
Review_ID = "2"
ReviewDate = "2022-04-15 17:20:46"
ReviewText = "อร่อยมากๆเลยคร้าบบบ~~~"
ReviewImage = "03"
Amount_Rate = "5"
AmountLike = "10"
}
```
#### fail ####
`400` (Failed create review)

***

### Edit Review ###
Edit the review
#### URL ###
`Put /review`

#### REQUEST BODY ####
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| Shop_ID | int | Shop_ID |
| Restaurant_ID | int | Restaurant_ID |
| User_ID | String | User_ID |
| Review_ID | int | Review_ID |
| ReviewDate | DateTime | Post time (YYYY-MM-DD HH:mm:ss) |
| ReviewText | String | Text of review |
| ReviewImage | Bytea | Image with review |
| Amount_Rate | int | Amout of rate |

EXAMPLE
```
{
Shop_ID : "1"
ResTaurant_ID = "null"
User_ID = "03"
Review_ID = "2"
ReviewDate = "2022-04-15 17:20:46"
ReviewText = "อร่อยมากๆเลยคร้าบบบ~~~"
ReviewImage = "03"
Amount_Rate = "5"
}
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| Shop_ID | int | Shop_ID |
| Restaurant_ID | int | Restaurant_ID |
| User_ID | String | User_ID |
| Review_ID | int | Review_ID |
| ReviewDate | DateTime | Post time (YYYY-MM-DD HH:mm:ss) |
| ReviewText | String | Text of review |
| ReviewImage | Bytea | Image with review |
| Amount_Rate | int | Amout of rate |
| AmountLike | int | Amount of like |

EXAMPLE
```
{
Shop_ID : "1"
ResTaurant_ID = "null"
User_ID = "03"
Review_ID = "2"
ReviewDate = "2022-04-15 17:20:46"
ReviewText = "อร่อยมากๆเลยคร้าบบบ~~~"
ReviewImage = "03"
Amount_Rate = "5"
AmountLike = "10"
}
```
#### fail
`400` ( failed update review )

***

### Delete Review ###
delete the review
#### URL ####
`delete /review`

#### REQUEST BODY ####
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| Review_ID | int | Review_ID |

EXAMPLE
```
{
Review_ID = "1"
}
```
#### success ####
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| ?? | ?? | ?? |

EXAMPLE
```
{
}
```
#### fail
`400` (error to delete review)

***

### Add Comment ###
Write comment in the review
### URL ###
`post /comment`

#### REQUEST BODY ####
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_ID | String | User_ID |
| Review_ID | int | Review_ID |
| Comment_ID | String | Comment_ID |
| CommentText | String | Comment the review |
| CommentDate | DateTime | Comment time (YYYY-MM-DD HH:mm:ss) |

EXAMPLE
```
{
User_ID = "03"
Review_ID = "2"
Comment_ID = "1"
CommentText = "จริงคับๆ"
CommentDate = "2022-04-15 17:20:46"
}
```
#### success ####
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_ID | String | User_ID |
| Review_ID | int | Review_ID |
| Comment_ID | String | Comment_ID |
| CommentText | String | Comment the review |
| CommentDate | DateTime | Comment time (YYYY-MM-DD HH:mm:ss) |
| AmountLike | int | Amount of like |

EXAMPLE
```
{
User_ID = "03"
Review_ID = "2"
Comment_ID = "1"
CommentText = "จริงคับๆ"
CommentDate = "2022-04-15 17:20:46"
AmountLike = "10"
}
```
#### fail ####
`400` (error to create comment)

***

### Show My Review ###
See my review by use User_ID
#### URL ####
`get /myReview`

#### REQUEST BODY ####
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| User_ID | String | User_ID |

EXAMPLE
```
{
User_ID = "03"
}
```
#### success ####
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| Shop_ID | int | Shop_ID |
| Restaurant_ID | int | Restaurant_ID |
| User_ID | String | User_ID |
| Review_ID | int | Review_ID |
| ReviewDate | DateTime | Post time (YYYY-MM-DD HH:mm:ss) |
| ReviewText | String | Text of review |
| Amount_Rate | int | Amout of rate |
| AmountLike | int | Amount of like |

EXAMPLE
```
{
Shop_ID : "1"
ResTaurant_ID = "null"
User_ID = "03"
Review_ID = "2"
ReviewDate = "2022-04-15 17:20:46"
ReviewText = "อร่อยมากๆเลยคร้าบบบ~~~"
Amount_Rate = "5"
AmountLike = "10"
}
```
#### fail ####
`404` (Review not found)

***

### Get Restaurant Attribute ###
Detail like amount rate, amount review
#### URL ####
`get /ResAttribute`

#### REQUEST BODY ####
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| Restaurant_ID | int | Restaurant_ID |

EXAMPLE
```
{
Restaurant_ID = "3"
}
```
#### success ####
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| Restaurant_ID | int | Restaurant_ID |
| Average_Rate | double | Average_Rate |
| Amount_Review | int | Amount_Review |

EXAMPLE
```
{
Restaurant_ID = "3"
Average_Rate = "4.2"
Amount_Review = "15"
}
```
#### fail ####
`400' ( error to get restaurant attribute)

***
### Comment on the review   ###
write comments on the review.

####  URL #### 
`POST /type`

####  REQUEST BODY #### 
REQUEST BODY

| Parameter	    |      Type     | Description |
| ------------- | ------------- |-------------|
| Review_ID     | int       | review's id|
| Comment_ID    | int       | comment's id  |
| User_ID       | String        | user' id who write on review   |
| commentText   | String     | comment on reveiw |
| commentDate   | Datetime      | date comment|

EXAMPLE 
```

{
 review_ID : "d784129589"
 comment_ID: "c3d321d32s23"
 user_ID : "j312513d12" 
 commentText:"This is good reveiw, it's help me a lot"
 commentDate:"10-6-22"
}

```
#### success

RESPONSE

| Parameter	    |      Type     | Description |
| ------------- | ------------- |-------------|
| Review_ID     | int       | review's id|
| Comment_ID    | int       | comment's id  |
| User_ID       | String        | user' id write on review   |
| commentText   | String     | comment on reveiw |
| commentDate   | Datetime      | date comment|
| amountLike    | int           | number of user like comment|

EXAMPLE

```

{
 review_ID : "d784129589",
 comment_ID: "c3d321d32s23",
 user_ID : "j312513d12" ,
 commentText:"This is good reveiw, it's help me a lot",
 commentDate:"10-6-22",
 amountlike : "20"

}

```
 
#### fail 
`400 ` fail
***

### Delete comment on the review   ###
delete comment by comment_ID

#### URL ####

`DELETE /:id`

#### REQUEST BODY ####
REQUEST BODY


| Parameter	    |      Type     | Description |
| ------------- | ------------- |-------------| 
| comment_ID    | int           | comment's id|

EXAMPLE

```

{
 comment_ID: "c3d321d32s23",
}

```
#### success
`200 ` ok
#### fail
`200 ` bad request
***
