# To Do List Module API

**this path goes under /todolist/*****

#### URL
`GET /`

#### REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| task_id | INT | task id of any task |
| isCheck | BOOLEAN | check that finish or fail |
| percentage | INT | calculate by (isCheck:Yes/ AmountOfTask)*100 |

EXAMPLE
```json
{
    "task_id":"1",
    "task_id":"2",
    "isCheck":"yes"
    "percentage":"40"
}

```