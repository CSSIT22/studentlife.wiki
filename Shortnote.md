
# Using for Shortnote's module.
**this path goes under /shortnote/*****
### List shortnotes and recent
Show all of shortnotes and recent views.
#### URL
`GET /`
#### REQUEST BODY
No request.
#### success
RESPONSE

| Parameter | Type | Description |
|----------|:-------------:|------:|
| sn | { id:String, topic:String, course:String, owner:String, createAt:dateTime, isPublic:boolean }[] | shortnote's detail |
| rsn | { id:String, topic:String, course:String, owner:String, createAt:dateTime, isPublic:boolean }[] | recent shortnote's detail |

EXAMPLE
```
{
	sn:[{  id:"9b1deb4d-3b7d-4bad-fb78-2b0d7b3dcb6d",topic:"How to make ER diagram in 10 minutes.",course:"CSC218",owner:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",createAt:"10-6-22",isPublic:"FALSE"},
		{  id:"f6hjk89o-d458-4bad-9bdd-j8fklg0d9ifh",topic:"Network foro eginner.",course:"CSC220",owner:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",createAt:"10-6-22",isPublic:"TRUE"},
		{  id:"fvb4h8l6-3b7d-f5jv-grt7-lfepgb9ogldg",topic:"Productive with agile.",course:"CSC218",owner:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",createAt:"10-6-22",isPublic:"TRUE"}],

	rsn:[{  id:"9b1deb4d-3b7d-4bad-fb78-2b0d7b3dcb6d",topic:"How to make ER diagram in 10 minutes.",course:"CSC218",owner:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",createAt:"10-6-22",isPublic:"TRUE"},
		{  id:"f6hjk89o-d458-4bad-9bdd-j8fklg0d9ifh",topic:"Shortest path",course:"CSC210",owner:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",createAt:"10-6-22",isPublic:"FALSE"},
		{  id:"fvb4h8l6-3b7d-f5jv-grt7-lfepgb9ogldg",topic:"Java programming",course:"CSC110",owner:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",createAt:"10-6-22",isPublic:"TRUE"}]
}
```

#### fail
`400`  bad request



***



### Create new shortnote
Create a new shortnote.
#### URL
`POST /`
#### REQUEST BODY
REQUEST BODY

| Parameter | Type | Description |
|----------|:-------------:|------:|
| topic | String | shortnote's topic |
| desc | String | shortnote's description |
| course | String | shortnote's course |
| isPublic | boolean | shortnote's type |

EXAMPLE
```
{
	topic :"How to make ER diagram in 10 minutes.",
	desc:"Lorem ipsum",
	course:"CSC218:",
	isPublic:"TRUE"
}
```
#### success
RESPONSE

| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | uuid | shortnote's id |
| topic | string | shortnote's topic |
| desc | String | shortnote's description |
| course | string | shortnote's course |
| link | string | shortnote's link |
| owner | string | shortnote's owner id |
| createAt| dateTime | shortnote's created date |
| isPrivate | boolean | shortnote's type |

EXAMPLE
```
{
	id:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
	topic:"How to make ER diagram in 10 minutes.",
	desc:"Lorem ipsum",
	course:"CSC218",
	link:"www.studentlife/shortnote/lecture.pdf",
	owner:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
	createAt:"10-6-22",
	isPublic:"TRUE"
}
```

#### fail
`400 ` bad request



***



### shortnote detail and its comments
Show shortnote detail an its comments.
#### URL
`GET /:id`
#### REQUEST BODY
REQUEST BODY

| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | String | shortnote's id |

EXAMPLE
```
{
	id:"V1StGXR8_Z5jdHi6B-myT.",
}
```
#### success
RESPONSE

| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | String | shoretnote's id |
| topic | String |  shoretnote's topic |
| desc | String | shoretnote's description |
| link | String | shoretnote's link |
| owner | String | shoretnote's owner |
| createAt| dateTime | shortnote's created time |
| isPublic | boolen | shortnote's type |
| upvote | int | shoretnote's upvote points |
| downvote | int | shoretnote's downvote points |
| comments | { cm_id:String, sn_desc:String, owner_id:String, create_at:dateTime }[] | Shortnote's comments |


EXAMPLE
```
{
	id:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
	topic:"How to make ER diagram in 10 minutes.",
	desc:"Lorem ipsum",
	course:"CSC218",
	link:"www.studentlife/shortnote/lecture.pdf",
	owner:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
	createAt:"10-6-22",
	isPrivate:"TRUE",
	upvote:20,
	downvote:42,
	comments:[{ id:9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d, desc:"This is really nice!!", ownerId:9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d, createAt:20-06-22},
			{ id:9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d, desc:"This is really nice!!", ownerId:9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d, createAt:20-06-22}]
}
```

#### fail
`400 ` bad request



***



### delete shortnote
delete shortnote by shortnote's id.
#### URL
`DELETE /:id`
#### REQUEST BODY
REQUEST BODY

| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | String | shortnote's id |

EXAMPLE
```
{
	id:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d"
}
```
#### success
`200` ok

#### fail
`400 ` bad request



***



### List libraries
List all user's libraries.
#### URL
`GET /library`
#### REQUEST BODY
REQUEST BODY

No request

#### success
RESPONSE

| Parameter | Type | Description |
|----------|:-------------:|------:|
| li | { id:String, name:String, owner:String }[] | library's detail |

EXAMPLE
```
{
	li:[{id:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d", name:"csc120 week 2", owner:"grehg343-gj54-4bad-9gre-fkg9fidhjd89"},
		{id:"grehg343-gj54-4bad-9gre-fkg9fidhjd89", name:"csc210 week 6", owner:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d"}]
}
```

#### fail
`400` bad request



***



### Create new library
Create a new library.
#### URL
`POST /library`
#### REQUEST BODY
REQUEST BODY

| Parameter | Type | Description |
|----------|:-------------:|------:|
| name | String | library's name |

EXAMPLE
```
{
	name:"midterm exam"
}
```
#### success
RESPONSE

| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | String | library's id |
| name | String | library's name |
| owner | String | owner id |

EXAMPLE
```
{
	id:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
	name:"midterm exam",
	owner:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d"
}
```

#### fail
`400` bad request



***



### delete library
delete a library
#### URL
`DELETE /library`
#### REQUEST BODY
REQUEST BODY

| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | String | library's id |

EXAMPLE
```
{
	id:"V1StGXR8_Z5jdHi6B-myT"
}
```

#### success
`200` ok

#### fail
`400` bad request



***






### list all shortnote in a library
list all shortnotes in a library.
#### URL
`GET /libraly/:li_id`
#### REQUEST BODY
REQUEST BODY

| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | String | library's id |

EXAMPLE
```
{
	id:"V1StGXR8_Z5jdHi6B-myT"
}
```
#### success
RESPONSE

| Parameter | Type | Description |
|----------|:-------------:|------:|
| sn | { topic :String, course:String, owner:String, createAt:dateTime, isPublic:boolean }[] | shortnote's detail |

EXAMPLE
```
{
	sn:[{  topic:"How to make ER diagram in 10 minutes.", course:"CSC218", owner:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d", createAt:"10-6-22", isPublic:"TRUE"},
		{  topic:"Network for beginner", course:"CSC220", owner:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d", createAt:"10-6-22", isPublic:"TRUE"},
		{  topic:"Productive with agile", course:"CSC213", owner:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d", createAt:"10-6-22", isPublic:"TRUE"}],
}
```

#### fail
`400`x bad request



***




### post a comment
Post a comment under shortnote.
#### URL
`POST /:id`
#### REQUEST BODY
REQUEST BODY

| Parameter | Type | Description |
|----------|:-------------:|------:|
| desc | String | description |

EXAMPLE
```
{
	desc:"Good note."
}
```
#### success
RESPONSE

| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | String | comment's id |
| desc | String | comment's description |
| owner | String | comment's owner |
| cm_of_sn | int | comment's th|
| createAt | dateTime | comment's created time|

EXAMPLE
```
{
	id:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
	desc:"Good note.",
	owner:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
	cm_of_sn:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d",
	createAt:"30-05-19"
}
```

#### fail
`400` bad request



***



### delete comment
delete a comment.
#### URL
`DELETE /:id`
#### REQUEST BODY
REQUEST BODY

| Parameter | Type | Description |
|----------|:-------------:|------:|
| id | String | comment's id |

EXAMPLE
```
{
	id:"9b1deb4d-3b7d-4bad-9bdd-2b0d7b3dcb6d"
}
```

#### success
`200` ok
#### fail
`400` bad request



***
