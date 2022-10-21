# Using for restaurant’s module.
**this path goes under /restaurant /*****
### After Like and search restuarant
add data about restaurant from google map’s api / and add status that user like or not
#### URL
`POST /res`
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| res_id| String| restaurant_id |
| user_id| String| user_id|
| like| Boolean| like or not|

EXAMPLE
```
{
res_id : “ChIJi6C1MxquEmsR9-c-3O48ykI”,
user_id: “12asfsef324123”,
like: true
}
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| res_id| String| restaurant_id |
| user_id| String| user_id|
| like| Boolean| like or not|

EXAMPLE
```
{
res_id : “ChIJi6C1MxquEmsR9-c-3O48ykI”,
user_id: “12asfsef324123”,
like: true
}
```
#### fail
`400 ` ( Create restaurant failed )
***

### Show detail
 Retrieve the restaurant’s data using the restaurant’s id.
#### URL
`GET /detail`
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| res_id| String| restaurant_id |

EXAMPLE
```
{
res_id : “ChIJi6C1MxquEmsR9-c-3O48ykI”
}
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| res_id| String| restaurant_id |
| res_name| String| name of the restaurant|
| open| datetime|Restaurant opening hours|
| close| datetime|Restaurant closing hours|
| phone_number| String|Restaurant’s phone number|
| open_now| boolean|The Restaurant that open or not|
| Link_website| String| Restaurant’s website|
| vicinity| String| places that are near this restaurant|
| Link| String| Link for going to restaurant in Google Map|
| img_link| String[]| Link of restaurant’s image|

EXAMPLE
```
{
res_id: “ChIJi6C1MxquEmsR9-c-3O48ykI” ,
res_name: “Cruise Bar” ,
open:  “0800” ,
close: “1700” ,
phone_number: “(02) 9374 4000”,
open_now: true,
Link_website: “https://Nao.Nait.com”,
vicinty: “48 Pirrama Road, Pyrmont”,
Link: “https://maps.google.com/?cid=10281119596374313554”,
img_link: [“https://maps.googleapis.com/maps/api/place/photo?maxwidth=400&photo_reference=Aap_uEBVsYnNcrpRixtrlHBztigZh70CwYkNWZzQnqJ39SjeBo_wvgKf-kXc6tgaMLBdQrRKmxmSKjOezoZrv-sHKVbTX0OI48HBqYYVnQiZQ-WGeuQDsLEPwX7LaVPa68nUAxX114Zpqt7bryoO9wL4qXdgEnopbOp5WWLALhKEHoIEH7f7&key=AIzaSyAhn_dfU_ClHb7fJ90yyvuFg1jxrP1ONqI”]
}
```
#### fail
‘400‘ ( detail not found )
***

### Show history
Show history list that user have been viewed a restaurant
#### URL
`GET /history `
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| user_id| String| user_id|

EXAMPLE
```
{
user_id: “12asfsef324123”
}
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| res_id| String| restaurant_id |
| user_id| String| user_id|
| res_name| String| name of the restaurant|
| date| datetime| viewed day and time|
| img_link| String| A Image of the restaurant|
| status| Boolean| Liked or not|

EXAMPLE
```
{ [ {res_id: “ChIJi6C1MxquEmsR9-c-3O48ykI” ,
user_id: “12asfsef324123” ,
res_name: “Cruise Bar” ,
date:  “2022-10-19 20:20:31.407718 ” ,
img_link: ““https://maps.googleapis.com/maps/api/place/photo?maxwidth=400&photo_reference=Aap_uEBVsYnNcrpRixtrlHBztigZh70CwYkNWZzQnqJ39SjeBo_wvgKf-kXc6tgaMLBdQrRKmxmSKjOezoZrv-sHKVbTX0OI48HBqYYVnQiZQ-WGeuQDsLEPwX7LaVPa68nUAxX114Zpqt7bryoO9wL4qXdgEnopbOp5WWLALhKEHoIEH7f7&key=AIzaSyAhn_dfU_ClHb7fJ90yyvuFg1jxrP1ONqI”,
 ”,
status: true},
{res_id: “ChIJi6C1MxquEmsR9-c-3O48ykI” ,
user_id: “efwefdawefd13” ,
res_name: “Cruise Bar” ,
date:  “2022-10-19 20:20:31.407718 ” ,
img_link: ““https://maps.googleapis.com/maps/api/place/photo?maxwidth=400&photo_reference=Aap_uEBVsYnNcrpRixtrlHBztigZh70CwYkNWZzQnqJ39SjeBo_wvgKf-kXc6tgaMLBdQrRKmxmSKjOezoZrv-sHKVbTX0OI48HBqYYVnQiZQ-WGeuQDsLEPwX7LaVPa68nUAxX114Zpqt7bryoO9wL4qXdgEnopbOp5WWLALhKEHoIEH7f7&key=AIzaSyAhn_dfU_ClHb7fJ90yyvuFg1jxrP1ONqI”,
 ”,
status: true}
 ]}
```
#### fail
`400 `( history not found )
***


### Add history
add data about restaurant from google map’s api and add the status that user have been liked or not
#### URL
`Post /addhistory`
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| res_id| String| restaurant_id |
| user_id| String| user_id|
| res_name| String| name of the restaurant|
| date| datetime| viewed day and time|
| img_link| String| A Image of the restaurant|
| status| Boolean| Liked or not|



EXAMPLE
```
{ 
res_id: “ChIJi6C1MxquEmsR9-c-3O48ykI” ,
user_id: “46545uyfffyu” ,
res_name: “Cruise Bar” ,
date:  “2022-10-19 20:20:31.407718 ” ,
img_link: “https://maps.googleapis.com/maps/api/place/photo?maxwidth=400&photo_reference=Aap_uEBVsYnNcrpRixtrlHBztigZh70CwYkNWZzQnqJ39SjeBo_wvgKf-kXc6tgaMLBdQrRKmxmSKjOezoZrv-sHKVbTX0OI48HBqYYVnQiZQ-WGeuQDsLEPwX7LaVPa68nUAxX114Zpqt7bryoO9wL4qXdgEnopbOp5WWLALhKEHoIEH7f7&key=AIzaSyAhn_dfU_ClHb7fJ90yyvuFg1jxrP1ONqI”,
status: true
}
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| res_id| String| restaurant_id |
| user_id| String| user_id|
| res_name| String| name of the restaurant|
| date| datetime| viewed day and time|
| status| Boolean| Liked or not|

EXAMPLE
```
{ 
res_id: “ChIJi6C1MxquEmsR9-c-3O48ykI” ,
user_id: “46545uyfffyu” ,
res_name: “Cruise Bar” ,
date:  “2022-10-19 20:20:31.407718” ,
status: true
}

```
#### fail
`400 ` ( Add history fail )
***

### Add favorite restaurant
add data when user would like to add a restaurant to favorite list
#### URL
`Post  /add_favorite`
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| user_id| String| user_id|
| favorite_res_id| String| restaurantId that been added|

EXAMPLE
```
{ 
user_id: “1231aidjdaoi2123” ,
favorite_res_id: “ChIJi6C1MxquEmsR9-c-3O48ykI”
}
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| user_id| String| user_id|
| favorite_res_id| String| restaurantId that been added|

EXAMPLE
```
{ 
user_id: “1231232wehfewf” ,
favorite_res_id: “ChIJi6C1MxquEmsR9-c-3O48ykI”
}

```
#### fail
`400 ` ( Add favorite fail )
***

### Show favorite restaurant
Show favorite restaurant list

#### URL

Get /favorite
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
|user_id| String| user id|

EXAMPLE
```
{ user_id: “ifnjnf28ci9nfa820zjxl” }
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| name| String| name of restaurant|
|res_id| String| restaurant id|
|open| datetime| open time of restaurant|
|close| datetime| close time of restaurant|
|open_now| boolean| restaurant that open or not|
|phone_number| String| phone number of restaurant|
|Link_website| String| website|
|Link_img| String| image link|

EXAMPLE
```
{ [
    { name: “Kitchen chief’s”,
    res_id: “qwewsfd342424”,
    open: “1800”,
    close: “2300”,
    open_now: true,
    phone_number: “(02) 9374 4000”,
    Link_website: “https://nao.nait.com/”,
    Link_img: “https://maps.googleapis.com/maps/api/place/photo?maxwidth=400&photo_reference=Aap_uEBVsYnNcrpRixtrlHBztigZh70CwYkNWZzQnqJ39SjeBo_wvgKf-kXc6tgaMLBdQrRKmxmSKjOezoZrv-sHKVbTX0OI48HBqYYVnQiZQ-WGeuQDsLEPwX7LaVPa68nUAxX114Zpqt7bryoO9wL4qXdgEnopbOp5WWLALhKEHoIEH7f7&key=AIzaSyAhn_dfU_ClHb7fJ90yyvuFg1jxrP1ONqI”
   },
      { name: “Kitchen chief’s”,
    res_id: “qwewsfd342424”,
    open: “1800”,
    close: “2300”,
    open_now: true,
    phone_number: “(02) 9374 4000”,
    Link_website: “https://nao.nait.com/”,
    Link_img: “https://maps.googleapis.com/maps/api/place/photo?maxwidth=400&photo_reference=Aap_uEBVsYnNcrpRixtrlHBztigZh70CwYkNWZzQnqJ39SjeBo_wvgKf-kXc6tgaMLBdQrRKmxmSKjOezoZrv-sHKVbTX0OI48HBqYYVnQiZQ-WGeuQDsLEPwX7LaVPa68nUAxX114Zpqt7bryoO9wL4qXdgEnopbOp5WWLALhKEHoIEH7f7&key=AIzaSyAhn_dfU_ClHb7fJ90yyvuFg1jxrP1ONqI”
   }
]}

```
#### fail
`400 ` ( Add favorite fail )
***

### Search restaurant
get information about restaurant that user want to see
#### URL
`GET /search`
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| res_name | String| restaurant name |

EXAMPLE
```
{
 res_name: “chitchom”
}
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| res_name | String| restaurant name |
| res_id | String | restaurant id |
| open | datetime| open time of restaurant |
| close | datetime| close time of restaurant|
| phone_number | String| phone number of this restaurant |
| vicinty | String | places that are near this restaurant |

EXAMPLE
```
{ [ {
res_name: “ChitChom”,
res_id: “12312dfxvszfs”,
open: “0700”,
close: “1800”,
phone_number: “(02) 9374 4000”,
vicinity: “48 Pirrama Road, Pyrmont”
 },
 {
res_name: “ChitChom”,
res_id: “12312dfxvszfs”,
open: “0700”,
close: “1800”,
phone_number: “(02) 9374 4000”,
vicinity: “48 Pirrama Road, Pyrmont”
 }
]
}
```
#### fail
`400 ` ( Not found that restaurant )
***


### Show restaurant’s review
Show the restaurant's review
#### URL
`Get  /review`
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| res_id| String| restaurantId id|

EXAMPLE
```
{
  res_id: "Csgfagfa13123"
}
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| res_id| String| restaurant id|
| Review_ID| int| review id|
| image| bytea| image|
| reviewdate| datetime| date of the review|
| reviewtext| String| what user said to that restaurant|
| reviewimage| bytea| show images of foods  or something else |
| amountlike | int| amount like of that review|
| amount_rate| int | show how many points user give to restaurant|


EXAMPLE
```
{ [  {res_id : “Csgfagfa13123”,
  Review_ID :56899,
  user_ID :”adth75ufvk74okkm”,
  reviewdate : “2022-10-19 20:20:31.407718 ”,
  reviewtext : “This restaurant is very great.”,
  reviewimage :”01010101001010101”,
  amountlike :14998,
  amount_rate : 5 
  },
{res_id : “Csgfagfa13123”,
  Review_ID :56899,
  user_ID :”adth75ufvk74okkm”,
  reviewdate : “2022-10-19 20:20:31.407718 ”,
  reviewtext : “This restaurant is very great.”,
  reviewimage :”01010101001010101”,
  amountlike :14998,
  amount_rate : 5 
  }

]
}
```
#### fail
`400 ` ( review not found )
***


### Show restaurant
Show data about restaurant from google map’s api
#### URL
`Get /`
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| latitude | String| user’s latitude |
| longtitude | String| user’s longtitude |
| radius| int | radius |

EXAMPLE
```
{
latitude: ​​-33.85739847010727,
longtitude: 151.2112436298927,
radius: 1500
}
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| res_id| String| restaurant id|
| res_name | String | restaurant name |
| img_link | String[] | Images of the restaurant |
| open_now | boolean | Is the restaurant open|
| vicinty | String| places that are near a restaurant |

EXAMPLE
```
{
res_id: “sfasfsfe12312efasd,
res_name: kitchen chief’s,
img_link: [ “https://maps.googleapis.com/maps/api/place/photo?maxwidth=400&photo_reference=Aap_uEBVsYnNcrpRixtrlHBztigZh70CwYkNWZzQnqJ39SjeBo_wvgKf-kXc6tgaMLBdQrRKmxmSKjOezoZrv-sHKVbTX0OI48HBqYYVnQiZQ-WGeuQDsLEPwX7LaVPa68nUAxX114Zpqt7bryoO9wL4qXdgEnopbOp5WWLALhKEHoIEH7f7&key=AIzaSyAhn_dfU_ClHb7fJ90yyvuFg1jxrP1ONqI”,
“https://maps.googleapis.com/maps/api/place/photo?maxwidth=400&photo_reference=Aap_uEBVsYnNcrpRixtrlHBztigZh70CwYkNWZzQnqJ39SjeBo_wvgKf-kXc6tgaMLBdQrRKmxmSKjOezoZrv-sHKVbTX0OI48HBqYYVnQiZQ-WGeuQDsLEPwX7LaVPa68nUAxX114Zpqt7bryoO9wL4qXdgEnopbOp5WWLALhKEHoIEH7f7&key=AIzaSyAhn_dfU_ClHb7fJ90yyvuFg1jxrP1ONqI”],
open_now: true,
vicinty: "Kmutt Prachauthit 47"
}
```
#### fail
`400 ` ( Not found that restaurant )
***

### Delete favorite restaurant
Delete the restaurant that user want to delete in favorite list
#### URL
`Delete /delete_res`
#### REQUEST BODY
REQUEST BODY
| Parameter | Type | Description |
|----------|:-------------:|------:|
| res_id | String| restaurant id |
| user_id | String| user id |

EXAMPLE
```
{
res_id: “adjaidj21312312”,
user_id: “asdasd1234243”
}
```
#### success
RESPONSE
| Parameter | Type | Description |
|----------|:-------------:|------:|
| res_id | String| restaurant id |
| user_id | String| user id |

EXAMPLE
```
{
res_id: “adjaidj21312312”,
user_id: “asdasd1234243”
}
```
#### fail
`400 ` ( Not found that restaurant )
***





