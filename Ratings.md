## https://sde-storage-ws.herokuapp.com/rdb/ratings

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