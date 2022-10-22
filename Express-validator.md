# express-validator
[![npm version](https://img.shields.io/npm/v/express-validator.svg)](https://www.npmjs.com/package/express-validator) [![Made With Love](https://img.shields.io/badge/Made%20With-Love-orange.svg)](https://github.com/chetanraj/awesome-github-badges)
<br>

express-validator is a set of express.js middlewares that wraps validator.js validator and sanitizer functions.
## Table of Content
- [Installation](#installation)
- [Getting Started](#getting-started)
- [Document](#document)
  - [Validation Middleware](#validation-middleware)
  - [Validation Chain API](#validation-chain-api)
  - [matchedData()](#matcheddata)
  - [validationResult()](#validationresult)
## Installation
```
npm i -D express-validator
```
## Getting Started
express-validator แบบคราวๆ
### อะไรคือ express-validator
express-validator คือ เซ็ทของ middleware ที่ใช้ validate ข้อมูลที่ได้รับมา (ภายใน request)
เช่น การเช็คว่ามี username ส่งเข้ามาหรือไม่ ความยาวของ username ถูกต้องหรือปล่าว 

<br>

ตัวอย่างการนำไปใช้
#### รูปแบบข้อมูลที่ส่งเข้ามา
```js
{
  username: "user",
  age: 20,
  email: "user@mail.com"
}
```
##### แบบเดิม ไม่มีการตรวจเช็คข้อมูลที่ส่งเข้ามา
```js
app.post("/register", (req: Request, res: Response) => {
  // do something with data from request
  // in this case response with the data in json
  res.json({
    username: req.body.username,
    age: req.body.age,
    email: req.body.email
  })
})
```
##### ตรวจเช็คข้อมูลด้วย express-validator
```js
import { body, validationResult } from "express-validator";

app.post("/register", 
  body("username").notEmpty(),
  body("age").notEmpty().isNumeric(),
  body("email").notEmpty().isEmail
  (req: Request, res: Response) => {
    const errors = validationResult(req)
})
```
##### หรือนำ validation middleware มาเก็บรวมกันในอาเรย์
```js
import { body, validationResult } from "express-validator";

const registerValidation = [
  body("username").notEmpty(),
  body("age").notEmpty().isNumeric(),
  body("email").notEmpty().isEmail
]

app.post("/register", registerValidation, (req: Request, res: Response) => {
})
```
#### อธิบายการทำงาน
ใช้ `body()` เพื่อหาชื่อ input ที่เราต้องการตรวจเช็คข้อมูลภายใน `req.body`
```js
body("username") // จะหา username ใน req.body
body("age") // จะหา age ใน req.body
body("email") // จะหา email ใน req.body
```
เราสามารถใส่ function ต่อท้าย `body()` ได้เพื่อตรวจสอบข้อมูลตามเกณฑ์ที่เราต้องการ
__NOTE: ใส่เท่าไหร่ก็ได้ เรียกว่า Validation Chain__
```js
body("username").notEmpty() // req.body.username ต้องไม่ empty ไม่งั้น จะ error
body("age").isNumeric() // req.body.age ต้องเป็นตัวเลข
body("email").isEmail() // req.body.email เช็คว่าถูกต้องตาม format ของ email หรือไม่
```
เราสามารถใส่ `withMessage()` ต่อท้ายได้สำหรับ error นั้นๆ เพื่อข้อความเพิ่มเติมสำหรับ error
```js
body("username")
  .notEmpty()
  .withMessage("username cannot be empty.")
```

<br>

ถ้าเกิด `error` ขึ้นที่อันใดอันหนึ่ง express-validator จะเพิ่ม `error` เข้าไปใน request ของเรา (ใส่ไว้ใน `req`)
##### การตรวจสอบ Errors
```js
import { body, validationResult } from "express-validator";

const registerValidation = [
  body("username").notEmpty(),
  body("age").notEmpty().isNumeric(),
  body("email").notEmpty().isEmail
]

app.post("/register", registerValidation, (req: Request, res: Response) => {
  
  // ดึงผลลัพธ์ที่ได้จากการ validation ออกมาจาก req (request)
  const errors = validationResult(req);
  
  if (!errors.isEmpty()) {
    return res.status(400).json({
      errors: errors.array()
    })
  }
  res.json({
    username: req.body.username,
    age: req.body.req,
    email: req.body.email
  })
})
```
#### อธิบายการทำงาน
`validationResult()`
รับ input เป็น request (`req`) แล้ว return __array ของ error__ ที่ถูกเพิ่มเข้าไปใน req
##### ในกรณีที่มี error เกิดขึ้น
```js
  if (!errors.isEmpty()) {
    return res.status(400).json({
      // response กลับไปด้วย status 400 พร้อมข้อมูลที่เป็น json 
      // โดยมีเนื้อหาข้างในเป็น array ของ error ที่เราดึงออกมา
      errorsInfo: errors.array()
      // array() return array ของ error
    })
  }
```
```json
// without array()
{
  "errorsInfo": {
    "errors": []
  }
}
// with array()
{
  "errorsInfo": []
}
```
### ตัวอย่าง express.js, express-validator และ postman 
##### index.js
```ts
import express, { Request, Respones } from "express";
import { body, validationResult } from "express-validator";

const app = express();
const PORT = 8000;

app.use(express.json()); // สำหรับอ่าน json request (same concept with bodyParser)

const registerValidation = [
  body("username")
    .notEmpty()
    .withMessage("Please provide username")
    .isLength({ min: 5, max: 20 })
    .withMessage(
      "Username should be atleast 5 characters and atmost 20 characters"
    ),
  body("age")
    .notEmpty()
    .withMessage("Please provide age")
    .isNumeric()
    .withMessage("Age should be number"),
  body("email")
    .notEmpty()
    .withMessage("Please provide email")
    .isEmail()
    .withMessage("Incorrect email format")
];

app.post(
  "/register",
  registerValidation,
  (req: Request, res: Response) => {

    // get the result of validation
    const errors = validationResult(req);

    // check if error occur
    if (!errors.isEmpty()) {
      return res.status(400).json({
        errors: errors.array()
      });
    }

    // if not create a user
    const username = req.body.username;
    const age = req.body.age;
    const email = req.body.email;
    const user = new User(username, age, email);
    res.json(user);

});

// For creating user object
class User {
  username: string;
  age: number;
  email: string;

  constructor(username: string, age: number, email: string) {
    this.username = username;
    this.age = age;
    this.email = email;
  }
}

app.listen(PORT, () => {
  console.log(`App running on PORT: ${PORT}`);
});

```
##### Using Postman to send data to localhost:8000/register with POST method
1. เมื่อข้อมูลที่ได้คือ
```json
{
  "username": "",
  "age": "20",
  "email": "user@mail.com"
}
```
ผลลัพธ์ที่ได้จาก server จากการใช้ POSTMAN ยิง request
```json
{
  "errors": [
    {
      "value": "",
      "msg": "Please provide username",
      "param": "username",
      "location": "body"
    },
    {
      "value": "",
      "msg": "Username should be atleast 5 characters and atmost 20 characters",
      "param": "username",
      "location": "body"
    }
  ]
}
```

<br>

2. เมื่อข้อมูลที่ได้คือ
```json
{
  "username": "username",
  "age": "this is my age",
  "email": "user@mail.com"
}
```
ผลลัพธ์ที่ได้จาก server จากการใช้ POSTMAN ยิง request
```json
{
  "errors": [
    {
      "value": "this is my age",
      "msg": "Age should be number",
      "param": "age",
      "location": "body"
    }
  ]
}
```

<br>

3. เมื่อข้อมูลที่ได้คือ
```json
{
  "username": "username",
  "age": "20",
  "email": "user email"
}
```
ผลลัพธ์ที่ได้จาก server จากการใช้ POSTMAN ยิง request
```json
{
  "errors": [
    {
      "value": "user email",
      "msg": "Incorrect email format",
      "param": "email",
      "location": "body"
    }
  ]
}
```
## Document
- Official Document from express-validator is [here](https://express-validator.github.io/docs/index.html) (in case of customize validator and error messages)
- List of all function from [validator.js](https://github.com/validatorjs/validator.js)
### Validation Middleware
- [Official Document](https://express-validator.github.io/docs/check-api.html)

`check([field, message])`
- `field` _(optional)_ string หรือ array ของ string ที่เก็บชื่อของ field ที่ต้องการ validate
- `message` _(optional)_ ข้อความ error เมื่อ field validate ไม่ผ่าน _(เพิ่มเติม [Dynamic Messages](https://express-validator.github.io/docs/custom-error-messages.html#dynamic-messages))_

`check([field, message])` สร้าง validation chain (dot ต่อๆกัน) สำหรับแต่ละ field ใน request
field ใน request ได้แก่ body, cookies, headers, params, query
- `req.body`
- `req.cookies`
- `req.headers`
- `req.params`
- `req.query`

__Usage Example__
```js
check("age").notEmpty().isNumeric()
```

- `body([field, message])` เหมือนกันกับ `check([field, message])` แต่เช็คแค่ `req.body`
- `cookies([field, message])` เหมือนกันกับ `check([field, message])` แต่เช็คแค่ `req.cookies`
- `header([field, message])` เหมือนกันกับ `check([field, message])` แต่เช็คแค่ `req.header`
- `param([field, message])` เหมือนกันกับ `check([field, message])` แต่เช็คแค่ `req.param`
- `query([field, message])` เหมือนกันกับ `check([field, message])` แต่เช็คแค่ `req.query`

Official Document for these 3 methods below should be easy enough to understand by yourself
`checkSchema(schema)` [here](https://express-validator.github.io/docs/check-api.html#checkschemaschema)
`oneOf(validationChains[, message])` [here](https://express-validator.github.io/docs/check-api.html#oneofvalidationchains-message)
`buildCheckFunction(locations)` [here](https://express-validator.github.io/docs/check-api.html#oneofvalidationchains-message)
### Validation Chain API
- [Official Document](https://express-validator.github.io/docs/validation-chain-api.html)
<br>

- `.bail()` Stops running validations if any of the previous ones have failed.
<br>

- `.custom(validator)` Adds a custom validator to the current validation chain.
<br>

- `.exist(options)` Adds a validator to check for the existence of the current fields in the request.
<br>

- `.if(condition)` Adds a condition for deciding if validation should continue on a field or not.
<br>

- `.isArray(options)` Adds a validator to check if a value is an array.
<br>

- `.isObject(options)` Adds a validator to check if a value is an object.
<br>

- `.isString()` Adds a validator to check if a value is a string.
<br>

- `.not()` Negates the result of the next validator.
<br>

- `.notEmpty()` Adds a validator to check if a value is not empty; that is, a string with a length of 1 or bigger.
<br>

- `.optional(options)` Marks the current validation chain as optional.
<br>

- `.run()` Runs the current validation chain in an imperative way.
<br>

- `.withMessage(message)` Sets the error message for the previous validator.
### matchedData()
- [Official Document](https://express-validator.github.io/docs/matched-data-api.html)
Extracts data validated or sanitized by express-validator from the request and builds an object with them. Nested paths and wildcards are properly handled as well.
### validationResult()
_(ใช้ดึง Error ออกมา)_
- [Official Document](https://express-validator.github.io/docs/validation-result-api.html)
Extracts the validation errors from a request and makes them available in a `Result` object.