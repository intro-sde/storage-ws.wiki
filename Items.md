## https://sde-storage-ws.herokuapp.com/rdb/items:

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