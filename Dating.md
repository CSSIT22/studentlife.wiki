# Using for Dating & Finding Friend's module
**this path goes under /dating/*****

### Navigates to the profile randomization page
Navigate to the profile randomization page
#### URL
`GET /`

#### query params
PARAMS
| Parameter | Type | Description |
|----------|:-------------:|------:|
| front_user_id | String | User id of the user in the front |
| back_user_id | String | User id of the user in the back |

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
| front_interest_id | Int | Tags of interest ID of the user in the front |
| back_interest_id | Int | Tags of interest ID of the user in the back |
| front_interest_name | String | Tags of interest of the user in the front |
| back_interest_name | String | Tags of interest of the user in the back |

EXAMPLE 
```
{ User_id: “2”,
  front_user_id: “1”,
  Back_user_id: “3”,
  front_Fname: “Narongrit”,
  back_Fname: “Chonlatarn”,
  front_Lname: “Waraporn”,
  back_Lname: “Arpnam”,
  front_age: “20”,
  Back_age: “14”,
  Front_gender: “male”,
  back_gender: “male”,
  front_faculty: “School of Information Technology”,
  back_faculty: “School of Information Technology”,
  { 
        front_interest_id: “2”,
	front_interest_name: “Animal”,
  },
  { 
        front_interest_id: “3”,
	front_interest_name: “Book”,
  },
  { 
        front_interest_id: “5”,
	front_interest_name: “Hot Pot”,
  },
  { 
        front_interest_id: “7”,
	front_interest_name: “Swim”,
  },
  { 
        front_interest_id: “11”,
	front_interest_name: “T-Pop”,
  },
  {
        back_interest_id: “1”,
        back_interest_name: “Computer”,
  },
  {
        back_interest_id: “2”,
        back_interest_name: “Animal”,
  },
  {
        back_interest_id: “3”,
        back_interest_name: “Book”,
  },
  {
        back_interest_id: “4”,
        back_interest_name: “Food”,
  },
  {
        back_interest_id: “5”,
        back_interest_name: “Hot Pot”,
  }
}
`````
#### fail

`000` ( unknown )
