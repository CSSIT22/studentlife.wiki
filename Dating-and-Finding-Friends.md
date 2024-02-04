# Dating & Finding Friends Module API
**this path goes under /dating/**

## All Activity Poll Page
### Get user ID
Retrieve the user ID

#### URL
`GET allpoll/getAllPollUserId`

#### Success

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| reqUserId | string | User ID 


Example
```json
{
    "reqUserId": "044958d2-853f-45fc-b86d-a6a059d16f45"
}
```

#### Fail
Response

###### Status Code
`404`  Your Id not found

### Get all polls
Retrieve all polls from database

#### URL
`GET allpoll/getAllPoll`

#### Success
Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| PollDetail | Object[] | Poll detail

Example
```json
[
    {
        "isOpen": true
        "interests": [
            {
                "interest": {
                    "interestName": "Football"
                }
            },
        ]
        "pollId": "e0bdcdcc-8365-4e2d-8d42-f1633d312f87"
        "pollName": "Let's eat food"
        "pollPlace": "KMUTT"
        "pollAppointAt": "2024-01-23 13:00:00"
        "pollText": "I want to eat food"
        "participantMin": 1
        "participantMax": 5
        "pollCreator": {
            "userId": "6069a9ea-171f-4f31-a866-d31d99dfdf22",
            "fName": "Pawin",
            "lName": "Nakvisai",
            "image": {
                "type": "JPEG",
                "data": "789654123"
            }
          }
        "participants": [
            {
                    "isAccepted": false
                    "user": {
                      "userId": "a7af26df-6816-4fb7-959d-fb2c5d017150"
                      "fName": "Sommai"
                      "lName": "Jongjalenkun"
                      "image": {
                        "type": "JPEG"
                        "data": "779254126"
                      }
                }
            }
        ]
    }
]

```

#### Fail
Response

###### Status Code
`404`  Activity poll not found

### Apply Poll
Update poll applicants apply status

#### URL
`POST allpoll/applyPoll`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|pollCreaterId|string|Poll Creator ID
|pollId|string|Poll ID
|pollName|string|Poll name
|isAccepted|boolean|Accept status
|registerTime|Date| Register Time

EXAMPLE
```json
{
    "pollCreaterId" : "cabf3203-793d-464a-9bfb-b3ac7f2abf03",
    "pollId" : "d707e661-c108-4d42-9246-b9c2a0cf95fd"
    "pollName": "Let's eat KFC."
    "isAccepted": true,
    "registerTime": "2024-01-23 13:00:00"
}
```

#### Success
Response

OK

#### Fail
Response

###### Status Code
`404` Activity poll went wrong

## Applied Activity Poll Page

### Get applied polls
Retrieve polls that the user applied to 

#### URL
`GET appliedpoll/getAppliedPolls`

#### Success
Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| PollDetail | Object[] | Poll detail

Example
```json
[
    {
        "pollId": 456,
        "pollTitle": "Example Poll",
        "pollCreator": {
            "userId": "6069a9ea-171f-4f31-a866-d31d99dfdf22",
            "fName": "Pawin",
            "lName": "Nakvisai",
            "image": {
                "type": "JPEG",
                "data": "789654123"
            }
        },
        "participants": [
            {
                "isAccepted": false,
                "user": {
                    "userId": "a7af26df-6816-4fb7-959d-fb2c5d017150",
                    "fName": "Sommai",
                    "lName": "Jongjalenkun",
                    "image": {
                        "type": "JPEG",
                        "data": "779254126"
                    }
                }
            }
        ],
        "interests": [
            {
                "interest": {
                    "interestId": 333,
                    "interestName": "Technology"
                }
            },
            {
                "interest": {
                    "interestId": 444,
                    "interestName": "Science"
                }
            }
        ]
    }
]
```

#### Fail
Response

###### Status Code
`500`  Applied poll not found

## Create a Poll Page

### Get all topic
Retrieve all topics

#### URL
`GET create/getAllTopic`

#### Success

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| AllTopics | Object[] | Topics object array containing interest ID and interest name 


Example
```json
[
    {
        "interestId": 1
        "interestName": "Football"
    },
    {
        "interestId": 2
        "interestName": "Thai food"
    },
    {
        "interestId": 3
        "interestName": "Cryptocurrency"
    },
]

```

#### Fail
Response

###### Status Code
`404`  Interests not found


### Get favorite restaurants
Retrieve favorite restaurants from restaurant module.

#### URL
`GET create/getFavRestaurants`

#### Success
Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| RestaurantName | string[] | List of restaurant name

Example
```json
{
    ["KFC", "Bonchon"]
}
```

#### Fail
Response

###### Status Code
`404` Favorite restaurant not found

### Set Poll
Create a poll

#### URL
`POST create/setPoll`

#### query params
PARAMS
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| roomName     | string       | Room name |

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|pollName|string|Poll name
|pollPlace|string| Activity location
|pollAppointAt|Date| Activity time
|pollText|string| Poll description
|participantMin|number|Minimum participants
|participantMax|number|Maximum participants
|isOpen|boolean|Open status

EXAMPLE
```json
{
    "pollName" : "Eat noodle",
    "pollPlace" : "KMUTT",
    "pollAppointAt" : "2003-01-25 13:00:00",
    "pollText" : "Let's eat noodle at KMUTT",
    "participantMin" : 1,
    "participantMax" : 5,
    "isOpen" : true,
}
```

#### Success
Response

Success!

#### Fail
Response

###### Status Code
`400`  Cannot set Option

## Discovery Page

### Get All Interests
Retrieve all of the interests from the database

#### URL
`GET discovery/getAllInterest`

#### Success

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| AllInterests | Object[] | Interest object array containing interest ID and interest name 


Example
```json
[
    {
        "interestId": 1
        "interestName": "Football"
    },
    {
        "interestId": 2
        "interestName": "Thai food"
    },
    {
        "interestId": 3
        "interestName": "Cryptocurrency"
    },
]

```

#### Fail
Response

###### Status Code
`404`  Interest not found

### Get cards
Retrieve up to 50 cards based on user preferences.

#### URL
`GET discovery/getCards`

#### Success
Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| UserCardDetail | Object[] | User's card detail

Example
```json
[
    {
        "userId": "6069a9ea-171f-4f31-a866-d31d99dfdf22",
        "fName": "Pawin",
        "lName": "Nakvisai",
        "image": {
            "type": "JPEG",
            "data": "789654123"
        },
        "details": {
            "birth": "2003-01-25 13:00:00",
            "sex": "Male"
        },
        "studentMajor": {
            "majorFaculty": {
                "facultyId": "5b1f1f1c-fb90-43d8-9c33-69fc0f945f0f",
                "facultyName": "School of Information Technology"
            }
        },
        "interests": [
            { 
                "interestId": 1
            },
            { 
                "interestId": 2
            },
            { 
                "interestId": 3
            }
        ]
    }
]

```

#### Fail
Response

###### Status Code
`404`  User profiles not found

### Set Heart History
Like or Skip the person in the front queue

#### URL
`POST discovery/setHeartHistory`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|anotherUserId|string|User ID who was swiped
|isSkipped|boolean|Like or Skip Status

EXAMPLE
```json
{
    "anotherUserId" : "cabf3203-793d-464a-9bfb-b3ac7f2abf03",
    "isSkipped" : true
}
```

#### Success
Response

Success!

#### Fail
Response

###### Status Code
`404`  Cannot set

### Set Queue
Update the front and back queue

#### URL
`PUT discovery/setQueue`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|frontUserId|string|User ID of the front card
|backUserId|string|User ID of the back card

EXAMPLE
```json
{
    "frontUserId" : "cabf3203-793d-464a-9bfb-b3ac7f2abf03",
    "backUserId" : "5bec93b1-9469-452b-b729-da8c7b1d4fce"
}
```

#### Success
Response

Success!

#### Fail
Response

###### Status Code
`400`  Cannot update

### Delete Queue
Delete the front and back queue

#### URL
`DELETE discovery/deleteQueue`

#### Success
Response

Success!

#### Fail
Response

###### Status Code
`400`  Cannot update

### Update Queue
Update the front queue

#### URL
`PUT discovery/updateFrontQueue`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|frontUserId|string|User ID of the front card

EXAMPLE
```json
{
    "frontUserId" : "cabf3203-793d-464a-9bfb-b3ac7f2abf03"
}
```

#### Success
Response

Success!

#### Fail
Response

###### Status Code
`400`  Cannot update

## Interest Page
### Get All Interests

Retrieve all of the interests from the database

#### URL
`GET interests/getAllInterests`

#### Success

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| AllInterests | Object[] | Interest object array containing interest ID and interest name 


Example
```json
[
    {
        "interestId": 1
        "interestName": "Football"
    },
    {
        "interestId": 2
        "interestName": "Thai food"
    },
    {
        "interestId": 3
        "interestName": "Cryptocurrency"
    },
]

```

#### Fail
Response

###### Status Code
`404`  Interest not found

### Get user's interests
Get user's interests

#### URL
`GET interests/getUserInterests`

#### Success
Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| UserInterests | Object[] | User Interest object array containing interest ID and interest name 


Example
```json
[
    {
        "interestId": 1
        "interestName": "Football"
    },
    {
        "interestId": 2
        "interestName": "Thai food"
    },
    {
        "interestId": 3
        "interestName": "Cryptocurrency"
    },
]

```

#### Fail
Response

###### Status Code
`404`  User interests not found

### Set user's interests
Set user's interests

#### URL
`POST interests/setUserInterests`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
| interestId |number[]|Array of interest id

EXAMPLE
```json
{
    "interestId": [1, 2, 3, 4, 5]
}
```

#### Success
Response

Success!

#### Fail
Response

###### Status Code
`400`  Cannot set interests

### Update user's interests
Update user's interests

#### URL
`PUT interests/updateUserInterests`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
| interestId |number[]|Array of interest id

EXAMPLE
```json
{
    "interestId": [1, 2, 3, 4, 5]
}
```

#### Success
Response

Success!

#### Fail
Response

###### Status Code
`400`  Cannot update interests

### Delete user's interests
Delete user's interests

#### URL
`DELETE interests/deleteUserInterests`

#### Success
Response

Success!

#### Fail
Response

###### Status Code
`400`  Cannot delete interests

## People That Liked You Page
### Get All Interests
Retrieve all of the interests from the database

#### URL
`GET likedyou/getAllInterest`

#### Success

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| AllInterests | Object[] | Interest object array containing interest ID and interest name 


Example
```json
[
    {
        "interestId": 1
        "interestName": "Football"
    },
    {
        "interestId": 2
        "interestName": "Thai food"
    },
    {
        "interestId": 3
        "interestName": "Cryptocurrency"
    },
]

```

#### Fail
Response

###### Status Code
`404`  Interest not found

### Get Heart History

Get the people that liked you history

#### URL
`GET likedyou/getHeartHistory`

#### Success

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| UserDetail | Object[] | User's detail

Example
```json
[
    {
        "userId": "6069a9ea-171f-4f31-a866-d31d99dfdf22",
        "fName": "Pawin",
        "lName": "Nakvisai",
        "image": {
            "type": "JPEG",
            "data": "789654123"
        },
        "details": {
            "birth": "2003-01-25 13:00:00",
            "sex": "Male"
        },
        "studentMajor": {
            "majorFaculty": {
                "facultyId": "5b1f1f1c-fb90-43d8-9c33-69fc0f945f0f",
                "facultyName": "School of Information Technology"
            }
        },
        "interests": [
            { 
                "interestId": 1
            },
            { 
                "interestId": 2
            },
            { 
                "interestId": 3
            }
        ]
    }
]

```

#### Fail
Response

###### Status Code
`404`  Heart history not found

### Set Heart History
Like or Skip the person

#### URL
`POST likedyou/setHeartHistory`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|anotherUserId|string|User ID who was swiped
|isSkipped|boolean|Like or Skip Status

EXAMPLE
```json
{
    "anotherUserId" : "cabf3203-793d-464a-9bfb-b3ac7f2abf03",
    "isSkipped" : true
}
```

#### Success
Response

Success!

#### Fail
Response

###### Status Code
`400`  Cannot set

## People That You Liked Page
### Get All Interests
Retrieve all of the interests from the database

#### URL
`GET youliked/getAllInterest`

#### Success

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| AllInterests | Object[] | Interest object array containing interest ID and interest name 


Example
```json
[
    {
        "interestId": 1
        "interestName": "Football"
    },
    {
        "interestId": 2
        "interestName": "Thai food"
    },
    {
        "interestId": 3
        "interestName": "Cryptocurrency"
    },
]

```

#### Fail
Response

###### Status Code
`404`  Interest not found

### Get Heart History

Get the people that liked you history

#### URL
`GET youliked/getHeartHistory`

#### Success

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| UserDetail | Object[] | User's detail

Example
```json
[
    {
        "userId": "6069a9ea-171f-4f31-a866-d31d99dfdf22",
        "fName": "Pawin",
        "lName": "Nakvisai",
        "image": {
            "type": "JPEG",
            "data": "789654123"
        },
        "details": {
            "birth": "2003-01-25 13:00:00",
            "sex": "Male"
        },
        "studentMajor": {
            "majorFaculty": {
                "facultyId": "5b1f1f1c-fb90-43d8-9c33-69fc0f945f0f",
                "facultyName": "School of Information Technology"
            }
        },
        "interests": [
            { 
                "interestId": 1
            },
            { 
                "interestId": 2
            },
            { 
                "interestId": 3
            }
        ]
    }
]

```

#### Fail
Response

###### Status Code
`404`  Heart history not found

## Matches Page

### Get matches
Retrieve matches list

#### URL
`GET matches/getMatches`

#### Success

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| UserDetail | Object[] | User's detail 


Example
```json
[
    {
        "userId": "6069a9ea-171f-4f31-a866-d31d99dfdf22",
        "fName": "Pawin",
        "lName": "Nakvisai",
        "image": {
            "type": "JPEG",
            "data": "789654123"
        },
        "details": {
            "birth": "2003-01-25 13:00:00",
            "sex": "Male"
        },
    }
]
```
**Note:** The object contains more properties.

#### Fail
Response

###### Status Code
`404`  Match not found

## Option Page

### Get Faculty
Retrieve all faculties

#### URL
`GET option/getFaculty`

#### Success

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| Faculty | Object[] | Faculty's detail 


Example
```json
[
    {
        "facultyId": "5b1f1f1c-fb90-43d8-9c33-69fc0f945f0f",
        "facultyName": "School of Information Technology"
    }
]
```
**Note:** The object contains more properties.

#### Fail
Response

###### Status Code
`404`  Faculty no found

### Get option
Get user's previous option

#### URL
`GET option/getOption`

#### Success

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| userId | string | User ID
| ageMin | number | Minimum Age 
| ageMax | number | Maximum Age
| genderPref | string | Gender Preference
| useAge | boolean | Status whether user want to use age as a criteria or not 
| faculties | Object[] | Faculty's detail

Example
```json
{
    "userId": "5b1f1f1c-fb90-43d8-9c33-69fc0f945f0f",
    "ageMin": 19,
    "ageMax": 21,
    "genderPref": "Male",
    "useAge": true
    "faculties": [
        {
            "facultyPref": "School of Information Technology"   
        }
    ]
}
```

#### Fail
Response

###### Status Code
`404` User Option not found

### Set option
Set option

#### URL
`POST option/setOption`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
| ageMin |number|Minimum Age
| ageMax |number|Maximum Age
| genderPref |string|Gender Preference
| useAge |boolean|Status whether user want to use age as a criteria or not
| facultyPrefs | Object[] | Faculty preferences

EXAMPLE
```json
{
    "ageMin": 19,
    "ageMax": 23,
    "genderPref": "Male",
    "useAge": true,
    "facultyPrefs": [
        "31148f33-0240-4917-b587-71b0f5c517d0", 
        "aa099324-3a10-4a4b-8279-b81fba36030b"
    ]
}
```

#### Success
Response

Success!

#### Fail
Response

###### Status Code
`400`  Cannot update Option

## Poll Management Page

### Get your poll (with Poll ID)

#### URL
`GET yourpoll/getYourPoll/:pollId`

#### query params
PARAMS
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| pollId     | string       | Poll ID |

#### Success
Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| isOpen | boolean | Status whether poll is opened or not
| interests | Object[] | List of poll topics
| pollId | string | Poll ID
| pollName | string | Poll Name
| pollPlace | string | Poll Place
| pollAppointedAt | Date | Activity Time
| pollText | string | Poll Description
| participantMin | number | Minimum Participants
| participantMax | number | Maximum Participants
| pollCreator | Object | Poll creator's detail
| participants | Object[] | Participants' detail

Example
```json
{
    "isOpen": true
    "interests": [
        {
            "interest": {
                "interestName": "Football"
            }
        },
    ]
    "pollId": "e0bdcdcc-8365-4e2d-8d42-f1633d312f87"
    "pollName": "Let's eat food"
    "pollPlace": "KMUTT"
    "pollAppointAt": "2024-01-23 13:00:00"
    "pollText": "I want to eat food"
    "participantMin": 1
    "participantMax": 5
    "pollCreator": {
        "userId": "6069a9ea-171f-4f31-a866-d31d99dfdf22",
        "fName": "Pawin",
        "lName": "Nakvisai",
        "image": {
            "type": "JPEG",
            "data": "789654123"
        }
      }
    "participants": [
        {
                "isAccepted": false
                "user": {
                  "userId": "a7af26df-6816-4fb7-959d-fb2c5d017150"
                  "fName": "Sommai"
                  "lName": "Jongjalenkun"
                  "image": {
                    "type": "JPEG"
                    "data": "779254126"
                  }
            }
        }
    ]
}
```

#### Fail
Response

###### Status Code
`404`  Activity poll not found

### Update Poll Applicants
Update poll applicants

#### URL
`PUT yourpoll/updatePollApplicants`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|userId|string|User ID who was accepted
|pollId|number|Poll ID

EXAMPLE
```json
{
    "userId" : "cabf3203-793d-464a-9bfb-b3ac7f2abf03",
    "pollId" : "29465a6f-f35f-4a45-957d-75959f16df5c"
}
```

#### Success
Response

Success!

#### Fail
Response

###### Status Code
`400`  Cannot update activity poll

### Close Your Poll
Close the poll

#### URL
`PUT yourpoll/closeYourPoll`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|pollId|number|Poll ID

EXAMPLE
```json
{
    "pollId" : "29465a6f-f35f-4a45-957d-75959f16df5c"
}
```

#### Success
Response

Success!

#### Fail
Response

###### Status Code
`400`  Cannot close your poll

### Close and Accept all
Close the poll and accept all applicants

#### URL
`PUT yourpoll/closeAndAcceptAllYourPoll`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|pollId|number|Poll ID

EXAMPLE
```json
{
    "pollId" : "29465a6f-f35f-4a45-957d-75959f16df5c"
}
```

#### Success
Response

Success!

#### Fail
Response

###### Status Code
`400`  Cannot close your poll and accept all

### Delete your poll
Delete the poll

#### URL
`PUT yourpoll/deleteYourPoll`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|pollId|number|Poll ID

EXAMPLE
```json
{
    "pollId" : "29465a6f-f35f-4a45-957d-75959f16df5c"
}
```

#### Success
Response

Success!

#### Fail
Response

###### Status Code
`400` Cannot delete your poll

## Rating Page
### Get Rating
Get user's rating

#### URL
`GET rating/getRating`

#### Success

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| UserDetail | Object[] | User's detail object

Example
```json
[
    {
        "anotherUserId": "5b1f1f1c-fb90-43d8-9c33-69fc0f945f0f",
        "score": 10
        "userId": "c305e004-24c5-4bea-bd5d-4192b495ed1b"
        "scoreReceiver": {
            "userId": "5b1f1f1c-fb90-43d8-9c33-69fc0f945f0f",
            "fName": "Pawin",
            "lName": "Nakvisai",
            "image": {
                "type": "JPEG",
                "data": "789654123"
            },
        }
    }
]
```

#### Fail
Response

###### Status Code
`404` User Option not found

### Get User Profile
Get user profile

#### URL
`GET rating/getUserProfile`

#### Success

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| UserDetail | Object[] | User's detail object

Example
```json
[
    {
        "userId": "5b1f1f1c-fb90-43d8-9c33-69fc0f945f0f",
        "fName": "Pawin",
        "lName": "Nakvisai",
        "image": {
            "type": "JPEG",
            "data": "789654123"
        },
    }
]
```

#### Fail
Response

###### Status Code
`404` User Rating not found

### Set Rating
Set rating

#### URL
`POST rating/setRating`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|anotherUserId|string|User ID who was rated
|score|number|Rate score

EXAMPLE
```json
{
    "anotherUserId" : "cabf3203-793d-464a-9bfb-b3ac7f2abf03",
    "score" : 10
}
```

#### Success
Response

OK

#### Fail
Response

###### Status Code
`400`  Cannot set Rating

### Update Rating
Update rating

#### URL
`PUT rating/updateRating`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|anotherUserId|string|User ID who was rated
|score|number|Rate score

EXAMPLE
```json
{
    "anotherUserId" : "cabf3203-793d-464a-9bfb-b3ac7f2abf03",
    "score" : 10
}
```

#### Success
Response

OK

#### Fail
Response

###### Status Code
`400`  Cannot update Rating

### Delete Rating
Delete rating

#### URL
`PUT rating/deleteRating`

#### REQUEST BODY ####
| Parameter | Type | Description |
|----------|:-------------:|:------|
|anotherUserId|string|User ID who was rated

EXAMPLE
```json
{
    "anotherUserId" : "cabf3203-793d-464a-9bfb-b3ac7f2abf03",
}
```

#### Success
Response

OK

#### Fail
Response

###### Status Code
`400`  Cannot delete Rating

### Get User Profile
Get user profile

#### URL
`GET tutorial/getUserProfile`

#### Success

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| fName | string | First name
| lName | string | Last name

Example
```json
{
    "fName": "Pawin",
    "lName": "Nakvisai",
}
```

#### Fail
Response

###### Status Code
`404` User profiles not found

### Set Dating Enroll
Set dating enroll

#### URL
`POST tutorial/setDatingEnroll`

#### Success
Response

Success!

#### Fail
Response

###### Status Code
`404`  User not found

## Verify Enroll API

### Get Detail
Get user's birthdate and sex

#### URL
`GET verifyEnroll/getDetail`

#### Success

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| birth | Date | Birthdate
| sex | string | Sex

Example
```json
{
    "birth": "2003-01-25 13:00:00",
    "sex": "Male",
}
```

#### Fail
Response

###### Status Code
`404` Detail not found

### Get Dating Enroll
Get Dating Enroll history

#### URL
`GET verifyEnroll/getDatingEnroll`

#### Success

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| hasCompleteTutorial | boolean | Status whether user has complete tutorial or not
| hasCompleteSetting | boolean | Status whether user has complete setting everything or not

Example
```json
{
    "hasCompleteTutorial": true,
    "hasCompleteSetting": false,
}
```

#### Fail
Response

###### Status Code
`404` Dating enroll not found

### Get Dating Options
Get Dating Options

#### URL
`GET verifyEnroll/getDatingOptions`

#### Success

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| userId | boolean | User ID

Example
```json
{
    "userId": "cabf3203-793d-464a-9bfb-b3ac7f2abf03",
}
```

#### Fail
Response

###### Status Code
`404` Dating enroll not found

## Your Activity Poll Page

### Get your polls
Retrieve poll that the requested user created

#### URL
`GET youractivitypoll/getYourPolls`

#### query params
PARAMS
| Parameter     | Type | Description |
| ----------- | ----------- |----------- |
| pollId     | string       | Poll ID |

#### Success
Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
| PollDetail | Object[] | Poll detail

Example
```json
[
    {
        "isOpen": true
        "interests": [
            {
                "interest": {
                    "interestName": "Football"
                }
            },
        ]
        "pollId": "e0bdcdcc-8365-4e2d-8d42-f1633d312f87"
        "pollName": "Let's eat food"
        "pollPlace": "KMUTT"
        "pollAppointAt": "2024-01-23 13:00:00"
        "pollText": "I want to eat food"
        "participantMin": 1
        "participantMax": 5
        "pollCreator": {
            "userId": "6069a9ea-171f-4f31-a866-d31d99dfdf22",
            "fName": "Pawin",
            "lName": "Nakvisai",
            "image": {
                "type": "JPEG",
                "data": "789654123"
            }
          }
        "participants": [
            {
                    "isAccepted": false
                    "user": {
                      "userId": "a7af26df-6816-4fb7-959d-fb2c5d017150"
                      "fName": "Sommai"
                      "lName": "Jongjalenkun"
                      "image": {
                        "type": "JPEG"
                        "data": "779254126"
                      }
                }
            }
        ]
    }
]

```

#### Fail
Response

###### Status Code
`404`  Activity poll not found