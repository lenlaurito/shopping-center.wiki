
# Shopping Center Wiki
## Table of Contents
 - **[Shop](#shop)**
   - [Fetch Shops](#fetch-shops)
   - [Fetch Shop](#fetch-shop)
   - [Create Shop](#create-shop)
   - [Update Shop](#update-shop)
   - [Delete Shop](#delete-shop)
 - **[Tag](#tag)**
   - [Fetch Tags](#fetch-tags)
   - [Fetch Tag](#fetch-tag)
   - [Create Tag](#create-tag)
   - [Update Tag](#update-tag)
   - [Delete Tag](#delete-tag)

# Shop 

### Fetch Shops
* #### Request
GET: `/api/v1/shops`

Params: offset, max

Body:
-none-

* #### Response
HTTP Status: `200 OK`

Body: 
```json
{
  "id": 1,
  "name": "Face Shop",
  "location": FIRST_FLOOR,
  "description": "Buy faces...",
  "tags": [
    {
      "id": 1,
        "name": "Clothing",
        "shops": [
          "Clothes Shop"
        ]
    }
  ]
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the shop.                                             |
| name                   | The name of the shop.                                           |
| location               | The floor the shop is located in.(enum)                         |
| description            | The description of the shop.                                    |
| tags                   | The tags associated to the shop.                                |   

### Fetch Shop
* #### Request
GET: `/api/v1/shop/{shopId}`

Params: 

Body:
-none-

* #### Response
HTTP Status: `200 OK`

Body: 
```json
{
  "id": 1,
  "name": "Face Shop",
  "location": FIRST_FLOOR,
  "description": "Buy faces...",
  "tags": [
    {
      "id": 1,
        "name": "Clothing",
        "shops": [
          "Clothes Shop"
        ]
    }
  ]  
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the shop.                                             |
| name                   | The name of the shop.                                           |
| location               | The floor the shop is located in.(enum)                         |
| description            | The description of the shop.                                    |
| tags                   | The tags associated to the shop.                                | 

### Create Shop
* #### Request
POST: `/api/v1/shop`

Params: 

Body:
```json
{
  "name": "Face Shop",
  "location": FIRST_FLOOR,
  "description": "Buy faces...",
  "tagIds": [1,2,3,4,5] 
}
```
| name                   | description                                                   | required | type     |
|------------------------|---------------------------------------------------------------|----------|----------|
| name                   | The name of the shop.                                         | true     | String   |
| location               | The floor the shop is located in.(enum)                       | true     | Location |
| description            | The description of the shop.                                  | false    | String   |
| tags                   | The tags associated to the shop.                              | false    | Tag      |

* #### Response
HTTP Status: `201 CREATED`

Body: 
```json
{
  "id": 1,
  "name": "Face Shop",
  "location": FIRST_FLOOR,
  "description": "Buy faces...",
  "tags": [
    {
      "id": 1,
        "name": "Clothing",
        "shops": [
          "Clothes Shop"
        ]
    }
  ] 
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the shop.                                             |
| name                   | The name of the shop.                                           |
| location               | The floor the shop is located in.(enum)                         |
| description            | The description of the shop.                                    |
| tags                   | The tags associated to the shop.                                | 

### Update Shop
* #### Request
PUT: `/api/v1/shop/{shopId}`

Params: 

Body:
```json
{
  "name": "Clothes Shop",
  "location": SECOND_FLOOR,
  "description": "Buy clothes...",
  "tagIds": [1,2,3,4,6] 
}
```
| name                   | description                                                   | required | type     |
|------------------------|---------------------------------------------------------------|----------|----------|
| name                   | The name of the shop.                                         | true     | String   |
| location               | The floor the shop is located in.(enum)                       | true     | Location |
| description            | The description of the shop.                                  | false    | String   |
| tags                   | The tags associated to the shop.                              | false    | Tag      |

* #### Response
HTTP Status: `200 OK`

Body: 
```json
{
  "id": 1,
  "name": "Clothes Shop",
  "location": SECOND_FLOOR,
  "description": "Buy clothes...",
  "tags": [
    {
      "id": 1,
        "name": "Clothing",
        "shops": [
          "Clothes Shop"
        ]
    }
  ]
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the shop.                                             |
| name                   | The name of the shop.                                           |
| location               | The floor the shop is located in.(enum)                         |
| description            | The description of the shop.                                    |
| tags                   | The tags associated to the shop.                                |  

### Delete Shop
* #### Request
POST: `/api/v1/shop/{shopId}`

Params: 

Body:
-none-

* #### Response
HTTP Status: `204 NO CONTENT`

Body: 
-none-

***

# Tag 

### Fetch Tags
* #### Request
GET: `/api/v1/tag`

Params: 

Body:
-none-

* #### Response
HTTP Status: `200 OK`

Body: 
```json
{
  "id": 1,
  "name": "Cosmetics",
  "shops": ["The Face Shop"]
 }
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the tag.                                              |
| name                   | The name of the tag.                                            |
| shops                  | The shops associated with the tag.                              |  

### Fetch Tag
* #### Request
GET: `/api/v1/tag/{tagId}`

Params: 

Body:
-none-

* #### Response
HTTP Status: `200 OK`

Body: 
```json
{
  "id": 1,
  "name": "Cosmetics",
  "shops": ["The Face Shop"]
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the tag.                                              |
| name                   | The name of the tag.                                            |
| shops                  | The shops associated with the tag.                              |

### Create Tag
* #### Request
POST: `/api/v1/tag`

Params: 

Body:
```json
{
  "name": "Cosmetics" 
}
```
| name                   | description                                                 | required | type       |
|------------------------|-------------------------------------------------------------|----------|------------|
| name                   | The name of the tag.                                        | true     | String     |

* #### Response
HTTP Status: `201 CREATED`

Body: 
```json
{
  "id": 1,
  "name": "Cosmetics",
  "shops": ["The Face Shop"] 
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the tag.                                              |
| name                   | The name of the tag.                                            |
| shops                  | The shops associated with the tag.                              |

### Update Tag
* #### Request
PUT: `/api/v1/tag/{tagId}`

Params: 

Body:
```json
{
  "name": "Clothing"
}
```
| name                   | description                                                 | required | type       |
|------------------------|-------------------------------------------------------------|----------|------------|
| name                   | The name of the tag.                                        | true     | String     |

* #### Response
HTTP Status: `200 OK`

Body: 
```json
{
  "id": 1,
  "name": "Clothing",
  "shops": ["The Face Shop"] 
}
```
| name                   | description                                                     |
|------------------------|-----------------------------------------------------------------|
| id                     | The id of the tag.                                              |
| name                   | The name of the tag.                                            |
| shops                  | The shops associated with the tag.                              |

### Delete Tag
* #### Request
POST: `/api/v1/tag/{tagId}`

Params: 

Body:
-none-

* #### Response
HTTP Status: `204 NO CONTENT`

Body: 
-none-



