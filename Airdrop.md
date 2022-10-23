# Using for Airdrop's module

**this path goes under /airdrop/**

### Drop File
User send the file to receiver

#### URL
`POST file/upload`

 
#### Request Body 
Reference from multer libary [Link](https://github.com/expressjs/multer#api)
| Parameter | Type | Description |
|----------|:-------------:|:------|
|fieldname|String|Field name specified in the form
|originalname|String|Name of the file on the user's computer
|encoding|String|Encoding type of the file
|mimetype|String|Mime type of the file
|size|Int| Size of the file in bytes	
|destination|String|The folder to which the file has been saved	DiskStorage
|filename|String|The name of the file within the destination	DiskStorage
|path|String|The full path to the uploaded file	DiskStorage
|buffer|String|A Buffer of the entire file	MemoryStorage
|sendtype|String| Type of target that user send to
|sendto|Object [ ]| ID object array of receiver in any type
|targetid|String| Target ID of receiver in any type
|description|String| Description of the file
|uploadAt|DateTime| Upload time (YYYY-MM-DD HH:mm:ss)
|expireDateTime|DateTime| The expired time of the file (YYYY-MM-DD HH:mm:ss)

Example
```
[
   {
      "fieldname":"fileupload",
      "originalname":"pic.jpg",
      "encoding":"7bit",
      "mimetype":"image/jpeg",
      "destination":"public/uploads",
      "filename":"pic.jpg",
      "path":"public\\uploads\\pic.jpg",
      "size":48777,
      "sendtype":"friend",
      "sendto":[
         {
            "targetid":"234"
         },
         {
            "targetid":"112"
         }
      ],
      "description":"myfile",
      "uploadAt":"2022-10-31 15:30:25",
      "expireDateTime":"2022-10-31 19:10:25"
   }
]


```


#### Success
Response

###### Status Code
` 201`  Upload success

| Parameter | Type | Description |
|----------|:-------------:|:------|
|filename|String|Name of the file
|status|object| Status of request
|code|Int| Http code of request
|message|String| Response message

Example
```
{
   "filename":"pic.jpg",
   "status":{
      "code":201,
      "message":"upload success"
   }
}

```
#### Fail
Response

###### Status Code

` 400`  Upload fail
| Parameter | Type | Description |
|----------|:-------------:|:------|
|status|object| Status of request
|code|Int| Http code of request
|message|String| Response message

Example
```
{
   "status":{
      "code":400,
      "message":"failed to upload"
   }
}

```
### Get the user file
get all the file that user can access

#### URL
`GET file/getfile`

 
#### Request Body 
No Request Body


#### Success

###### Status Code
` 200`  get file success

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
|fileid|String| ID of the requested file
|filename|String| Name of the file
|destfolder|String| Destination folder of the file
|sendtype|String| Type of file sending
|filedescription|String| Description of the file
|created_at|String| The time that the file uploaded
|expired_datetime|String| Expire time of the file
|sender|object| Information of sender object
|senderid|String| Sender's ID
|sendername|String| Sender's Name
|senderpic|String| Sender's profile picture
|comment|Object [ ]| Array of comments on the file
|commentid|String| ID of the comment 
|commentowner|String| The owner of comment
|commentdetail|String| The detail of comment
|commentat|String| The time that comment's owner comment
|status|Object|  Status of request
|code|int| Http code of request
|message|String| Response message

Example
```
{
   "fileid":"1231523",
   "filename":"pic1.jpg",
   "destfolder":"/64130500999",
   "sendtype":"everyone",
   "filedescription":"picture of my pets",
   "created_at":"2022-10-31 15:30:25",
   "expired_datetime":"2022-10-31 19:10:25",
   "sender":{
      "senderid":"64130500999",
      "sendername":"pppp",
      "senderpic":"/profile/64130500999"
   },
   "comment":[
      {
         "commentid":"1",
         "commentowner":"papa",
         "commentdetail":"Great!!",
         "commentAt":"2022-10-31 20:30:25"
      }
   ],
   "status":{
      "code":200,
      "message":"success"
   }
}

```

#### Fail
Response

###### Status Code
` 400`  Fail to get user file

` 401`  Fail to authorize user

| Parameter | Type | Description |
|----------|:-------------:|:------|
|status|Object| Status of request
|code|Int| Http code of request
|message|String| Response message

Example
```
{
   "status":{
      "code":400,
      "message":"failed to get user file"
   }
}

```

### Download the file
User request to download the file

#### URL
`GET file/download/:fileid`

#### Parameter
| Parameter | Type | Description |
|----------|:-------------:|:------|
|fileid|String| ID of the request download file

#### Request Body 
No Request Body


#### Success

###### Status Code
` 200`  download sucess

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
|status|Object|  Status of request
|code|Int| Http code of request
|message|String| Response message

Example
```
{
   "status":{
      "code":200,
      "message":"success"
   }
}

```

#### Fail
Response

###### Status Code
` 400`  Fail to download file

` 404`  File not found

| Parameter | Type | Description |
|----------|:-------------:|:------|
|status|Object| Status of request
|code|Int| Http code of request
|message|String| Response message

Example
```
{
   "status":{
      "code":400,
      "message":"Fail to download file"
   }
}

```

### Decline the file
User decline the dropped file
#### URL
`DELETE file/decline/:fileid`

#### Parameter
| Parameter | Type | Description |
|----------|:-------------:|:------|
|fileid|String| File id that user need to decline

#### Request Body 
No Request Body


#### Success

###### Status Code
` 200`  decline sucess

Response

| Parameter | Type | Description |
|----------|:-------------:|:------|
|status|Object|  Status of request
|code|Int| Http code of request
|message|String| Response message

Example
```
{
   "status":{
      "code":200,
      "message":"success"
   }
}

```

#### Fail
Response

###### Status Code
` 400`  Fail to decline file

` 404`  File not found

| Parameter | Type | Description |
|----------|:-------------:|:------|
|status|Object| Status of request
|code|Int| Http code of request
|message|String| Response message

Example
```
{
   "status":{
      "code":400,
      "message":"Fail to decline file"
   }
}

```

### Get the user friend
get friendlist of user

#### URL
`GET user/getfriend`

 
#### Request Body 
No Request Body


#### Success
Response

###### Status Code
` 200`  Get user friend success

| Parameter | Type | Description |
|----------|:-------------:|:------|
|friendlist|Object [ ] | Array of user's friend
|friendid|String |  User's friend ID
|friendname|String |  User's friend name
|status|Object| Status of request
|code|int| Http code of request
|message|String| Response message

Example
```
{
   "friendlist":[
      {
         "friendid":"64130500999",
         "friendname":"somchai"
      },
      {
         "friendid":"64130500998",
         "friendname":"somying"
      }
   ],
   "status":{
      "code":200,
      "message":"Get friend list success"
   }
}

```

#### Fail
Response

###### Status Code
` 400`  Failed to get user friend

` 401`  Failed to authorize user

` 404`  Friend not Found

| Parameter | Type | Description |
|----------|:-------------:|:------|
|status|Object| Status of request
|code|int| Http code of request
|message|String| Response message

Example
```
{
   "status":{
      "code":400,
      "message":"failed to get user friend"
   }
}

```

### Get the user community
get a list of user's community

#### URL
`GET user/getcommunity`

 
#### Request Body 
No Request Body


#### Success
Response

###### Status Code
` 200`  Get user community success

| Parameter | Type | Description |
|----------|:-------------:|:------|
|comunitylist|object[ ] |  Array of user's community
|comunityid|String | Community ID
|comunityname|String |  Community name
|status|Object| Status of request
|code|int| Http code of request
|message|String| Response message

Example
```
{
   "comunitylist":[
      {
         "comunityid":"45123",
         "comunityname":"Pets lover"
      },
      {
         "comunityid":"2321",
         "comunityname":"Camping Aholic"
      }
   ],
   "status":{
      "code":200,
      "message":"Get community success"
   }
}

```

#### Fail
Response

###### Status Code
` 400`  Failed to get user’s community

` 401`  Failed to authorize user

` 404`  Community not Found

| Parameter | Type | Description |
|----------|:-------------:|:------|
|status|Object| Status of request
|code|int| Http code of request
|message|String| Response message

Example
```
{
   "status":{
      "code":400,
      "message":"failed to get user community"
   }
}

```

### Comment on file
post a comment on a dropped file

#### URL
`POST file/addcomment`

 
#### Request Body 
| Parameter | Type | Description |
|----------|:-------------:|:------|
|fileid|String| ID of target file
|comment|String| Comment detail
|created_at|String| Comment time (YYYY-MM-DD HH:mm:ss)

Example
```
{
   "fileid":"12123",
   "comment":"Great!!",
   "created_at":"2022-10-31 15:30:25"
}

```
#### Success
Response

###### Status Code
` 201`  Comment Success

| Parameter | Type | Description |
|----------|:-------------:|:------|
|status|Object| Status of request
|code|int| Http code of request
|message|String| Response message

Example
```
{
   "status":{
      "code":201,
      "message":"comment success"
   }
}

```
#### Fail
Response

###### Status Code
` 400`  Failed to comment

` 401`  Failed to authorize user

| Parameter | Type | Description |
|----------|:-------------:|:------|
|status|Object| Status of request
|code|int| Http code of request
|message|String| Response message

Example
```
{
   "status":{
      "code":400,
      "message":"failed to comment"
   }
}

```

### File history
get the file history that user uploaded or downloaded

#### URL
`GET file/history`

 
#### Request Body 
No Request Body
#### Success
Response

###### Status Code
` 200`  Get History success

| Parameter | Type | Description |
|----------|:-------------:|:------|
|historytype|String| Type of history (Upload or Download)
|fileid|String| ID of the file
|filename|String| Name of the file
|filetype|String| File sending type
|size|String| Size of the file
|sender|String| The file sender
|createAt|String| The file upload/download time
|description|String| Description of the file
|status|Object| Status of request
|code|int| Http code of request
|message|String| Response message

Example
```
{
   "historytype":"download",
   "fileid":"5411",
   "filename":"pic1",
   "filetype":"jpg",
   "size":"2MB",
   "sender":"papa",
   "createAt":"10/10/2022 6:45:50",
   "description":"Work101",
   "status":{
      "code":200,
      "message":"Get history success"
   }
   
}

```
#### Fail
Response

###### Status Code
` 400`  Failed to get history

` 401`  Failed to authorize user


| Parameter | Type | Description |
|----------|:-------------:|:------|
|status|Object| Status of request
|code|int| Http code of request
|message|String| Response message

Example
```
{
   "status":{
      "code":400,
      "message":"failed to get the history"
   }
}

```
