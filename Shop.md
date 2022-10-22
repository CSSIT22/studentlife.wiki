# Shop Module API
# Not Complete
**this path goes under /shop/*****

### Get products in cart
Get the product id of all the products in a user's cart

#### URL
`GET /prodCart`

#### Request Body 
| Parameter | Type | Description |
|----------|:-------------:|:------|
|cartId|int|Cart Id of user

Example
```
   {
      "cartId":"447"
   }
```
#### Success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|:------|
|products| 2d Array of Int| An array of product ids and corresponding quantities
* Returns Empty Array is no products found

Example
```
  {
    "products": "[[455, 3], [345, 2], [678, 6], [431, 1]]"
  }
```
#### Fail
`001` Cart Id not found
  
### Get cart of user
Get the cart id of a user

#### URL
`GET /userCart`

#### Request Body 
| Parameter | Type | Description |
|----------|:-------------:|:------|
|userId|String|User Id of user

Example
```
   {
      "userId":"s34e"
   }
```
#### Success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|:------|
|cartId| int| Id of user's cart

Example
```
   {
      "cartId":"445"
   }
```
#### Fail
`002` User Id not found

### Get total price of products
Get the total price including delivery fees of all the provided products and discount

#### URL
`GET /totalCart`

#### Request Body 
| Parameter | Type | Description |
|----------|:-------------:|:------|
|products|2d Array of int | a 2d array which contains products and their corresponding quantity
|couponCode| String| Code of the coupon applied (Optional)

Example
```
   {
      "products":"[445, 2], [345, 3], [210, 1]",
      "couponCode": "free50"
   }
```
#### Success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|:------|
|totalPrice| Decimal| The total price of all the products provided including price, delivery fees and coupon discount (if any)

Example
```
   {
      "totalPrice":"25578.00"
   }
```
#### Fail
`003` One or More Products do not exist
`004` Coupon Code is not valid
`005` No product provided

### Get subtotal price of products
Get the subtotal price  of all the provided products

#### URL
`GET /subTotalCart`

#### Request Body 
| Parameter | Type | Description |
|----------|:-------------:|:------|
|products|2d Array of int | a 2d array which contains products and their corresponding quantity

Example
```
   {
      "products":"[445, 2], [345, 3], [210, 1]"
   }
```
#### Success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|:------|
|subTotalPrice| Decimal| The sub-total price of all the products provided (includes only price of products)

Example
```
   {
      "subTotalPrice":"21047.00"
   }
```
#### Fail
`003` One or More Products do not exist
`005` No product provided

### Get order information
Get the details of an order by orderId

#### URL
`GET /orderDetails`

#### Request Body 
| Parameter | Type | Description |
|----------|:-------------:|:------|
|orderId|int| The order id of an order

Example
```
   {
      "orderId":"447"
   }
```
#### Success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|:------|
|orderId|int| The order id of an order
| userId | String | the id of the user who did this order
| couponCode | String | the code of the coupon used in this order (if any)
| totalPrice | Decimal | the total priceof the order
| totalDeliveryFees | Decimal | the total delivery fees of all products in the order
| orderPlaceOn | DateTime | When the order was placed
| orderStatus | String | the current status of the order
| shippingAddress| String | the address where the order is shipped
| tranasactionId | int | the id of the transaction (use to find payment info)  

Example
```
   {
      "orderId":"447",
      "userId": "d44ef",
      "couponCode":"off40",
      "totalPrice": "450.32",
      "totalDeliveryFees":"40.00",
      "orderPlaceOn": "04-08-2023 13:44",
      "orderStatus":"Out for Delivery",
      "shippingAddress": "43 Street Silom House 4553 Silom Bangkok Thailand",
      "transactionId": "5778",
   }
```
#### Fail
`006` Order Does not exist

### Get total delivery fees of products
Get the total delivery fees of all the provided products

#### URL
`GET /totalDeliveryCart`

#### Request Body 
| Parameter | Type | Description |
|----------|:-------------:|:------|
|products|2d Array of int | a 2d array which contains products and their corresponding quantity

Example
```
   {
      "products":"[445, 2], [345, 3], [210, 1]"
   }
```
#### Success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|:------|
|totalDeliveryFees| Decimal| The sub-total price of all the products provided (includes only price of products)

Example
```
   {
      "totalDeliveryFees":"1047.00"
   }
```
#### Fail
`003` One or More Products do not exist
`005` No product provided

Order
Get all the orders (returns a list of order id) under a user.
Get all the products in an order by using order id
Get the userId of an order by using order id
Get the coupon used in an order by using order id
Review
Get review information by using review id
Get all the reviews of a user id 
Get all the reviews of a product
Product
Get product information by using product id
Get contactId by using product id
Get categoryId by using product id
Get all the orders (returns a list of orderid) the product has been in
Get n number of products (return productId [])
Get all products

Get all the product names that have name similar to provided product name
Get all products that have similar product name (provided)
Get all products that have similar product name with provided filter
Coupon
Get coupon information by using coupon code
Get all coupon available to a user (returns a list of coupon id)
Get check if a coupon is valid

Other
Get contact information by using contactId

Get category name and image by using category id
Get n number of categoryIds
Get all categories
Get all the products in a category
Get n number of products in category based on filter
Get all products in category based on filter

Get n number of recommended products based on userId
Get all recommended products
Get n number of recommended products based on filter
Get all recommended products based on filter

Pages (Mobile + Desktop)
Get mainPage
Get contactUsPage
Get recommendedProducts Page
Get allCategories Page
Get selected categories Page (provide categoryId)
Get Product Details Page (provide productId)
Get WriteReview Page
Get Search Results Page
Get your coupons Page
Get Cart Page
Get Shipping Address Page
Get Order Summary Page
Get Order History Page
Get Order History Details Page

Get the userid of a cart



Write all the POST requests here
Post a singular product to a user’s cart.
Provide: Productid, CartId
Result: Adds Product, Quantity = 1 to CartProduct 

Post update the quantity of user cart. 
Provide: Quantity, CartId, ProductId
Result: Changes the quantity of CartProduct
Post delete from user’s cart
Provide: ProductId, CartId
Result: Remove CartId, ProductId, from cartProduct
Post delete multiple from user’s cart
Provide:[ProductId,  CartId]
Result: Remove CartId, ProductId, from cartProduct
Post order for a user 
Provide couponcode, totalprice, deliveryfees, shippingAddress, transactionId, productList
Result: Order added for user
Post update the order status
Provide: orderId, status
Result: Update order status
Post review with title, description, photo(optional), rating to a product review
Provide: Productid, Reviewid, Userid, ReviewTitle, Rating, ReviewDescription, Image(if any)
Result: Adds Review to Review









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
` 371` 

| Parameter | Type | Description |
|----------|:-------------:|:------|
|filename|String|Name of the file
|status|object| Status of request
|code|int| Http code of request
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
|code|int| Http code of request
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