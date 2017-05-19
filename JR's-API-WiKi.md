# Shopping Center WiKi
## Table of Contents
- **[Shop](#shop)**
  - [View all Shops](#view-all-shops)
  - [View Shop](#view-shop)
  - [Create Shop](#create-shop)
  - [Update Shop](#update-shop)
  - [Delete Shop](#delete-shop)
  - [Shop Request Body](#shop-request-body)
  - [Shop Response Body](#shop-response-body)
- **[Tag](#cinema)**
  - [View all Tags](#view-all-tags)
  - [View Tag](#view-tag)
  - [Create Tag](#create-tag)
  - [Update Tag](#update-tag)
  - [Delete Tag](#delete-tag)
  - [Tag Request Body](#tag-request-body)
  - [Tag Response Body](#tag-response-body)


### Shop

<hr />

#### View all Shops
##### Request
GET: `/api/v1/shop`

| Filter |   Type   |Required   | Description |Possible Values   |
|----------------|----------------|--------------|--------------|--------------|
| tagId           | Long           | Optional   | Return only list of shop with the specific tag `tagId` |  |
| offset         | Integer           | Optional   | Required with `max`, return list of movies starting with `offset` |
| max            | Integer           | Optional   | Required with `offset`, return `max` list of movies  |


##### Response
HTTP Status: `200 OK`

Response Body: [Shop Response Body](#shop-response-body)

#### View Shop
##### Request
GET: `/api/v1/shop/{shopId}`

#### Response
HTTP Status: `200 OK`

Response Body: [Shop Response Body](#shop-response-body)

#### Create Shop
##### Request
POST: `/api/v1/shop`

Request Body: [Shop Request Body](#shop-request-body)

#### Response
HTTP Status: `201 CREATED`

Response Body: [Shop Response Body](#shop-response-body)

#### Update Shop
##### Request
PUT: `/api/v1/shop/{shopId}`

Request Body: [Shop Request Body](#shop-request-body)

#### Response
HTTP Status: `200 OK`

Response Body: [Shop Response Body](#shop-response-body)

#### Delete Shop
##### Request
DELETE : `/api/v1/shop/{shopId}`

#### Response
HTTP Status: `204 NO CONTENT`

###### Shop Request Body
```json
{
  "name": "Jolly Bakeshop",
  "description": "Bida ang pandesal.",
  "location": "FOURTH_FLOOR",
  "tags": [1, 2, 3]
}
```
###### Permissible Fields

| Element/ Attribute           | Description                                   | POST       | Type   |Possible Values   |
|----------------|-----------------------------------------------|----------------|--------|:--------|
| name           | The `name` of the shop.                        |  Required          | String |    |
| description    | The `description` of the shop               |  Optional         | String |    |
| location          | The `location` of the shop.                      |  Required          | String | <ul><li>`FIRST_FLOOR`</li><li>`SECOND_FLOOR`</li><li>`THIRD_FLOOR`</li><li>`FOURTH_FLOOR`</li></ul>   |
| tags       | The list of `tag` *id*'s to be tagged to a shop. <br /> Kindly enclosed with `[square brackets]`                    |  Optional          | Long |  `[1, 2, 3]`  |


###### Shop Response Body
```json
{
  "id": 1,
  "name": "Jolly Bakeshop",
  "description": "Bida ang pandesal.",
  "location": "FOURTH_FLOOR",
   "tags": [
        {
      "id": 1,
      "name": "Bakery"
    },
    {
      "id": 2,
      "name": "Panederia"
    },
    {
      "id": 3,
      "name": "Fast-food chain"
    }
   ]
}
```

<hr />

### Tag

#### View all Tags
##### Request
GET: `/api/v1/tag`

##### Response
HTTP Status: `200 OK`

Response Body: [Tag Response Body](#tag-response-body)

#### View Tag
##### Request
GET: `/api/v1/tag/{tagId}`

#### Response
HTTP Status: `200 OK`

Response Body: [Tag Response Body](#tag-response-body)

#### Create Tag
##### Request
POST: `/api/v1/tag`

Request Body: [Tag Request Body](#tag-request-body)

#### Response
HTTP Status: `201 CREATED`

Response Body: [Tag Response Body](#tag-response-body)

#### Update Tag
##### Request
PUT: `/api/v1/tag/{tagId}`

Request Body: [Tag Request Body](#tag-request-body)

#### Response
HTTP Status: `200 OK`

Response Body: [Tag Response Body](#tag-response-body)

#### Delete Tag
##### Request
DELETE : `/api/v1/tag/{tagId}`

#### Response
HTTP Status: `204 NO CONTENT`

###### Tag Request Body
```json
{
  "name": "Thag Life"
}
```
###### Permissible Fields

| Element/ Attribute           | Description                                   | POST       | Type   |
|----------------|-----------------------------------------------|----------------|--------|
| name           | The `name` of the tag.                        |  Required          | String |

###### Tag Response Body
```json
{
  "totalRecords": 4,
  "tags": [
    {
      "id": 1,
      "name": "Bakery"
    },
    {
      "id": 2,
      "name": "Panederia"
    },
    {
      "id": 3,
      "name": "Fast-food chain"
    },
    {
      "id": 4,
      "name": "Thag Life"
    }
  ]
}
```
