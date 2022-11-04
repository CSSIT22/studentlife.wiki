# To Do List Module API

**this path goes under /todolist/*****

## Swipe
### Navigates to the profile randomization page
Get front and back user
#### URL
`GET /`

#### REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| front_user_id | String | User id of the user in the front |
| back_user_id | String | User id of the user in the back |

EXAMPLE
```json
{
    "front_user_id":"1",
    "back_user_id":"3"
}

```