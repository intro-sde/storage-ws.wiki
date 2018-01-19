All parameters are strings and all response bodies return void or JSON structures or strings.

## /users
https://sde-storage-ws.herokuapp.com/rdb/users:

  `GET /all`  Lists all user in database.

Success Response:

Code: `200 `
Content: 
```json
        [
         {
          "userId":"1",
          "firstname":"Julia",
          "lastname":"Hermann",
          "email":"julia@gmail.com",
          "birthyear":"1993"
         },
         {
          "userId":"10",
          "firstname":"Jacek",
          "lastname":"Rafaelle",
          "email":"Jacek@gmail.com",
          "birthyear":"1993"
         },
         {
          "userId":"11",
          "firstname":"Maurizio",
          "lastname":"Rosanelli",
          "email":"Maurizio@gmail.com",
          "birthyear":"1988"
         },
         {
          "userId":"12",
          "firstname":"Renu",
          "lastname":"Jhalani",
          "email":"Renu@gmail.com",
          "birthyear":"1991"
         }
        ]
```
---
  `GET` `[firstname, lastname, email, birthyear]` Gives back the userId of the given User.

Success Response:

Code: `200 `
Content: 1

---
 `POST` `[firstname, lastname, email, birthyear]` Creates new user, where id is assigned automatically.
Code: `200 `
Content: 
```json
           {
             "userId" : "35",
             "firstname" : "Bela",
             "lastname" : "Pal",
             "email" : "bela@gmail.com",
             "birthyear" : "1975"
            }
```
---
  `DELETE` `[userId]` Deletes user with given id.

Success Response:

Code: `204 `
Content: 

## /items
https://sde-storage-ws.herokuapp.com/rdb/items:

  `GET /all`  Lists all items.

Success Response:

Code: `200 `
Content: 
```json
[ 
 {
    "itemId": "115",
    "type": "activity",
    "name": "Normodotati - Iscrizione individuale € 15",
    "city": "Toscana",
    "topic": "Cycling",
    "from": "2019-07-06T22:00:00Z",
    "to": "2019-07-07T21:59:59Z",
    "rating": "null",
    "address": "null"
  },
  {
    "itemId": "173",
    "type": "restaurant",
    "name": "Cioccolati Italiani",
    "city": "Milano",
    "topic": "Ice Cream,Cafe",
    "from": "null",
    "to": "null",
    "rating": "4.8",
    "address": "Via San Raffaele,4,Duomo,Milano 20121"
  },
  {
    "itemId": "174",
    "type": "restaurant",
    "name": "Cumino Bistrot",
    "city": "Milano",
    "topic": "Italian",
    "from": "null",
    "to": "null",
    "rating": "4.4",
    "address": "Via Cicco Simonetta,17,Ticinese,Milano 20123"
  }
]
```
---
  `GET /activities` `[count(optional)]`  Lists all activities.

Success Response:

Code: `200 `
Content: 
```json
[ 
 {
    "itemId": "115",
    "type": "activity",
    "name": "Normodotati - Iscrizione individuale € 15",
    "city": "Toscana",
    "topic": "Cycling",
    "from": "2019-07-06T22:00:00Z",
    "to": "2019-07-07T21:59:59Z",
    "rating": "null",
    "address": "null"
  },
  {
    "itemId": "116",
    "type": "activity",
    "name": "Triathlon-Distanza: media/mezza - Gara Individuale",
    "city": "Lago Maggiore",
    "topic": "Triathlon",
    "from": "2018-07-21T22:00:00Z",
    "to": "2018-07-22T21:59:59Z",
    "rating": "null",
    "address": "null"
  }
]
```
---
  `GET /restaurants` `[count(optional)]` Lists all restaurants.

Success Response:

Code: `200 `
Content: 
```json
[
 {
    "itemId": "173",
    "type": "restaurant",
    "name": "Cioccolati Italiani",
    "city": "Milano",
    "topic": "Ice Cream,Cafe",
    "from": "null",
    "to": "null",
    "rating": "4.8",
    "address": "Via San Raffaele,4,Duomo,Milano 20121"
  },
  {
    "itemId": "174",
    "type": "restaurant",
    "name": "Cumino Bistrot",
    "city": "Milano",
    "topic": "Italian",
    "from": "null",
    "to": "null",
    "rating": "4.4",
    "address": "Via Cicco Simonetta,17,Ticinese,Milano 20123"
  }
]
```
---
  `POST /activity` `[topic, city, name, from, to]`  Creates new activity item. (The columns that are not relevant will be null.

Success Response:

Code: `200 `
Content: 
```json
 {
    "itemId": "116",
    "type": "activity",
    "name": "Triathlon-Distanza: media/mezza - Gara Individuale",
    "city": "Lago Maggiore",
    "topic": "Triathlon",
    "from": "2018-07-21T22:00:00Z",
    "to": "2018-07-22T21:59:59Z",
    "rating": "null",
    "address": "null"
  }
```
---
  `POST /restaurant` `[topic, city, name, address, rating]`  Creates new restaurant item. (The columns that are not relevant will be null.

Success Response:

Code: `200 `
Content: 
```json
 {
    "itemId": "174",
    "type": "restaurant",
    "name": "Cumino Bistrot",
    "city": "Milano",
    "topic": "Italian",
    "from": "null",
    "to": "null",
    "rating": "4.4",
    "address": "Via Cicco Simonetta,17,Ticinese,Milano 20123"
  }
```
---
  `DELETE` `[itemId]` Deletes item with given id.

Success Response:

Code: `204 `
Content: 

## /ratings
https://sde-storage-ws.herokuapp.com/rdb/ratings:

  `GET /by_user` `[userId]` Lists all ratings of the given user.

Success Response:

Code: `200 `
Content: 
```json
[
  {
    "userId": "1",
    "itemId": "1",
    "rating": 1,
    "timestamp": 1516294350528
  },
  {
    "userId": "1",
    "itemId": "2",
    "rating": 1,
    "timestamp": 1516294364197
  }
]
```
---
  `GET /by_item` `[itemId]` Lists all ratings of the given item.

Success Response:

Code: `200 `
Content: 
```json
[
  {
    "userId": "3",
    "itemId": "10",
    "rating": 0.8,
    "timestamp": 1516314026425
  },
  {
    "userId": "3",
    "itemId": "10",
    "rating": 0.7,
    "timestamp": 1516365018701
  }
]
```
---
  `POST` `[userId, itemId, rating]` Creates new rating with automatic timestamp.

Success Response:

Code: `204`
Content: 

---
 `DELETE` `[userId, itemId, timestamp]`  Deletes rating with given user and item and timestamp.

Success Response:

Code: `204`
Content: 

## /preferences
https://sde-storage-ws.herokuapp.com/rdb/preferences:

  `GET /by_user` `[userId]` Lists all preferences of the given user.

Success Response:

Code: `200 `
Content: 
```json
[
  {
    "userId": "1",
    "itemId": "2",
    "timestamp": 1515254313792
  },
  {
    "userId": "1",
    "itemId": "1",
    "timestamp": 1515746514227
  }
]
```
---
  `GET /by_item` `[itemId]` Lists all preferences of the given item.

Success Response:

Code: `200 `
Content: 
```json
[
  {
    "userId": "1",
    "itemId": "1",
    "timestamp": 1515746514227
  },
  {
    "userId": "1",
    "itemId": "1",
    "timestamp": 1515746823446
  }
]
```
---
  `POST` `[userId, itemId]` Creates new preferende with automatic timestamp.

Success Response:

Code: `204`
Content: 

---
 `DELETE` `[userId, itemId, timestamp]`  Deletes preference with given user and item and timestamp.

Success Response:

Code: `204`
Content: 