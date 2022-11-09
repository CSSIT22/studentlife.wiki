# Using for Link's module

*** this path goes under/link/*****

### Shortlink
users can shorten the link by use this features.

`POST /shortlink`
#### Request 
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
SHLink_URL| String | Shortlink URL
<!--EndFragment-->
</body>
</html>

Example
```
{
SHLink_URL:"https://www.youtube.com/watch?v=A3GJkEKBhhQ"
}
```
#### Success
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
SHLink_ID| int | Shortlink_ID
User_ID| String | User_ID
ShortenLink| String | Already shorten link
<!--EndFragment-->
</body>
</html>
 
Example
```
{
SHLink_ID:"1"
User_ID:"2"
SALink_URL:"https://watchJ-pan50"
}
```
#### fail
`400` Create Shortlink Fail

### Shortlink Password
Shortlink with Password

`Post /password`
### Request
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
SHLink_ID| int | Shortlink_ID
Password| String| Password that user create
<!--EndFragment-->
</body>
</html>

Example
```
{
SHLink_ID:"1"
Password:"1234"
}
```
#### Success
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
SHLink_ID| int | Shortlink_ID
ShortenLink| String | Already shorten link
Lock| boolean | lock shortlink (need password to access the link) 
<!--EndFragment-->
</body>
</html>

Example
```
{
SHLink_ID:"1"
ShortenLink:""https://watchJ-pan50""
Lock:"true"
}
```

`400` Create Shortlink Fail

### Shortlink Unblock
Shortlink that can unblock sites

`Post /unblock`
### Request
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
SHLink_ID| int | Shortlink_ID
<!--EndFragment-->
</body>
</html>

Example
```
{
SHLink_ID:"2"
}
```
#### Success
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
SHLink_ID| int | Shortlink_ID
ShortenLink| String | Already shorten link
Unblock| boolean | unblock the site 
<!--EndFragment-->
</body>
</html>

Example
```
{
SHLink_ID:"2"
ShortenLink:""https://watchJ-pan50""
Unblock:true
}
```

`400` Create Shortlink Fail

### Shortlink Permission
Shortlink that need permission to access

`Post /password`
### Request
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
User_ID | int | User_ID (create)
SHLink_ID| int | Shortlink_ID
Permission_ID| int| Permission_ID
<!--EndFragment-->
</body>
</html>

Example
```
{
SHLink_ID:"3"
Permission_ID:"1"
}
```
#### Success
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
SHLink_ID| int | Shortlink_ID
ShortenLink| String | Already shorten link
Major| String | Major
Faculty| String | Faculty
Year | int | Year
User | Object[] | Userinfo (access)
User_ID|int| User_ID(access)
Name|String| UserName(access)
LastName|String| UserLastName(access)

<!--EndFragment-->
</body>
</html>

Example(Shortlink Access)
```
{
SHLink_ID:"3"
ShortenLink:"https://watchJ-pan50"
Major:"null"
Faculty:"CS"
Year:"null"
User:"null"
}
```
Example(User Access)
```
{
SHLink_ID:"3"
ShortenLink:"https://watchJ-pan50"
Major:"null"
Faculty:"null"
Year:"null"
User:[

{
  User_ID:"5"
  Name: Kitibhum 
  LastName: Funkaow
},
{
  User_ID:"6"
  Name: Ratchanon
  LastName: Lorngow
},
{
  User_ID:"7"
   Name: Passapol
   LastName: Tumma
  }
 ]
}
```


`400` Create Shortlink Fail

### Get Shortlink History
View the Shortlink history that users create by using user_id

`GET /shortlink`
#### Request 
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
User_ID| String | User_ID
<!--EndFragment-->
</body>
</html>

Example
```
{
User_ID:"2"
}
```
#### Success
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
SHLink_ID| int | Shortlink_ID
User_ID| String | User_ID
ShortenLink| String | Already shorten link
ExpiredDate| Datetime| Expire date (MM/DD/YY)
<!--EndFragment-->
</body>
</html>
 
Example
```
{
SHLink_ID:"1"
User_ID:"2"
SALink_URL:"https://watchJ-pan50"
}
```
#### fail
`400` Create Shortlink Fail



### Delete link from Shortlink

`Delete /shortlink`
#### Request 
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
SHLink_ID| int | Shortlink_ID
<!--EndFragment-->
</body>
</html>

Example
```
{
SHLink_ID: "1"
}
```
#### Success
RESPONSE `204` Successfully deleted
#### fail
`400` Delete Failed

### Savelink
users can add links that they want to collect in Savelink 
#### URL
`POST /savelink`
#### Request 
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
User_ID| String | User_ID
SALink_URL| String | Save link URL
<!--EndFragment-->
</body>
</html>

Example
```
{
User_ID:"2"
SALink_URL:"https://www.youtube.com/watch?v=A3GJkEKBhhQ"
}
```
#### Success
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
SALink_ID| int | Savelink_ID
User_ID| String | User_ID
SALink_Title| String | Save link Title
SALink_URL| String | Save link URL
SALink_image | Bytes | Save link image
SALink_Addtime| Datetime| link Addtime (YYYY-MM-DD)
History_ID| String| User's History link
<!--EndFragment-->
</body>
</html>
 
Example
```
{
SALink_ID:"1"
User_ID:"2"
SALink_Title:"แชมเปี้ยนขนมปัง สูตรดังเขย่าโลก - ตอนที่ 57 [ซับไทย]"
SALink_URL:"https://www.youtube.com/watch?v=A3GJkEKBhhQ"
SALink_image:"l2djdfojgfpvko235d.jpg"
SALink_Addtime:"2022-10-18"
History_ID:"3"
}
```
#### fail
`400`  Savelink Fail


### Delete link from Savelink

`Delete /savelink`
#### Request 
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
SALink_ID| int | Savelink_ID
<!--EndFragment-->
</body>
</html>

Example
```
{
SALink_ID: "1"
}
```
#### Success
RESPONSE `204` Successfully deleted
#### fail
`400` Delete Failed

### Delete link from Shortlink

`Delete /shortlink`
#### Request 
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
SHLink_ID| int | Shortlink_ID
<!--EndFragment-->
</body>
</html>

Example
```
{
SHLink_ID: "1"
}
```
#### Success
RESPONSE `204` Successfully deleted
#### fail
`400` Delete Failed

### Savelink
users can add links that they want to collect in Savelink 
#### URL
`POST /savelink`
#### Request 
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
User_ID| String | User_ID
SALink_URL| String | Save link URL
<!--EndFragment-->
</body>
</html>

Example
```
{
User_ID:"2"
SALink_URL:"https://www.youtube.com/watch?v=A3GJkEKBhhQ"
}
```
#### Success
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
User_ID| String | User_ID
Savelink|Object[]|Savelinklist
SALink_ID| int | Savelink_ID
SALink_Title| String | Save link Title
SALink_URL| String | Save link URL
SALink_image | Bytes | Save link image
SALink_Addtime| Datetime| link Addtime (YYYY-MM-DD)
History_ID| String| User's History link
<!--EndFragment-->
</body>
</html>
 
Example
```
{
SALink_ID:"1"
User_ID:"2"
SALink_Title:"แชมเปี้ยนขนมปัง สูตรดังเขย่าโลก - ตอนที่ 57 [ซับไทย]"
SALink_URL:"https://www.youtube.com/watch?v=A3GJkEKBhhQ"
SALink_image:"l2djdfojgfpvko235d.jpg"
SALink_Addtime:"2022-10-18"
History_ID:"3"
}
```
#### fail
`400`  Savelink Fail


### View Delete link 

`get /delete`
#### Request 
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
User_ID| int | User_ID
<!--EndFragment-->
</body>
</html>

Example
```
{
User_ID: "1"
}
```
#### Success
<html>
<body>
<!--StartFragment-->

Parameter | Type | Description
-- | -- | --
DeleteLink|Object[]|Deletelinklist
DLink_ID|int|delete link id
SALink_URL|String| SaveLink_URL
ShortenLink|String|Already shortlink

<!--EndFragment-->
</body>
</html>

Example
```
{
Deletelink:[
{   
  DLink_ID:"1"
  SALink_URL:"https://www.youtube.com/watch?v=A3GJkEKBhhQ"
  ShortenLink:"null"
},
{
  DLink_ID:"2"
  SALink_URL:"null"
  ShortenLink:"https://watchJ-pan50"
  }
 ]
}
```

#### fail
`400` Can't view delete link 