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
User_ID| String | User_ID
Link_URL| String | link URL
SALink_URL| String | Save link URL
<!--EndFragment-->
</body>
</html>

Example
```
{
User_ID:"2"
Link_URL:"https://www.youtube.com/watch?v=A3GJkEKBhhQ"
SALink_URL:"null"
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
SALink_ID| int | Savelink_ID
User_ID| String | User_ID
SALink_URL| String | Save link URL
<!--EndFragment-->
</body>
</html>

Example
```
{
SALink_ID:"1"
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
