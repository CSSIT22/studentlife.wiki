# To Do List Module API

**this path goes under /todolist/*****

##Home Page of ToDoList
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
    "isCheck":"no"
    "task_id":"2",
    "isCheck":"yes"
    "percentage":"50"
}

```

##Create Task
#### URL
`GET /`

#### REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| title_task | STRING | title name of task briefly |
| description_task | STRING | description of task |
| duedate | DATETIME | set a deadline of your task |
| type | STRING | group or individual |
| type | STRING | type of alert day (1/3/7 days) |

EXAMPLE
```json
{
    "title_task":"Dijkstra's algorithm",
    "description_task":"exercise 1.1 and exercise 1.2",
    "duedate":"23 aug 2022"
    "type":"individual"
    "type":"3 days"
}

```

##Create Group
#### URL
`GET /`

#### REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| user_id | STRING | user id |
| back_Fname | STRING | Your first name |
| back_Lname | STRING | Your last name |

EXAMPLE
```json
{
    "user_id":"001",
    "Fname":"Yanisa",
    "Lname":"Jaroenjan"

    "user_id":"002",
    "Fname":"Panusorn",
    "Lname":"Roeksukrungrueang"
}

```

##Task Page
#### URL
`GET /`

#### REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| title_task | STRING | title name of task briefly |
| description_task | STRING | description of task |
| duedate | DATETIME | set a deadline of your task |
| type | STRING | group or individual |
| isCheck | BOOLEAN | check finish or no |

EXAMPLE
```json
{
    "title_task":"Dijkstra's algorithm",
    "description_task":"exercise 1.1 and exercise 1.2",
    "duedate":"23 aug 2022"
    "type":"individual"
    "isCheck":"yes"
}

```

##Folder Page
#### URL
`GET /`

#### REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| Folder_name | STRING | name of folder |

EXAMPLE
```json
{
    "Folder_name":"CSC210"
}

```

##Folder Page
#### URL
`GET /`

#### REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| Folder_name | STRING | name of folder |
| task_id | INT | task id of any task |
| isCheck | BOOLEAN | check that finish or fail |
| percentage | INT | calculate by (isCheck:Yes/ AmountOfTask)*100 |

EXAMPLE
```json
{
    "Folder_name":"CSC210",
    "task_id":"1",
    "isCheck":"no"
    "task_id":"2",
    "isCheck":"yes"
    "task_id":"3",
    "isCheck":"yes"
    "task_id":"4",
    "isCheck":"yes"
    "percentage":"75"
}

```