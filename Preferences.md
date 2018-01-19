## https://sde-storage-ws.herokuapp.com/rdb/preferences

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