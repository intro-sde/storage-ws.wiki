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

  `GET /all`  Lists all items

Success Response:

Code: `200 `
Content: 
```json
[{"itemId":"1","type":"activity","name":"Original Gram Curt - Gara per solo atleti competitivi Età di almeno 18 anni al 28/05/2017","city":"Centro città","topic":"Running","from":"2018-05-18T23:00:00Z","to":"2018-05-19T22:59:59Z","rating":"null","address":"null"},{"itemId":"10","type":"activity","name":"Camp Fee","city":"Lignano Sabbiadoro","topic":"Soccer","from":"2018-07-22T00:00:00Z","to":"2018-07-28T23:59:00Z","rating":"null","address":"null"}]
```