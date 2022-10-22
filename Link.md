# Using for Link's module
**this path goes under /link/*****
### Savelink
user can add link that they  want to collect in Savelink
#### URL
`POST /type`
#### REQUEST BODY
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
SALink_Addtime| Datetime| link Addtime (YYYY-MM-DD HH:mm:ss)

<!--EndFragment-->
</body>
</html>