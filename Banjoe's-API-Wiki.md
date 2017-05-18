# Shopping Center Wiki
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

#### View all Shops
##### Request
GET: `/api/v1/shop`

#### Params
| Parameter name |   Required   |
|----------------|--------------|
| tagId          | (Optional)   |
| offset         | (Optional)   |
| max            | (Optional)   |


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
  "name": "Common Ground",
  "description": "A store for shoes",
  "location": "Third Floor",
  "tags": [1, 2, 3]
}
```
###### Shop Response Body
```json
{
  "id": 1,
  "name": "Common Ground",
  "description": "A store for shoes",
  "location": {
       "enumType": "com.synacy.shoppingcenter.Location",
       "name": "THIRD_FLOOR"
   },
   "tagId": [
        1,
        2,
        3
   ]
}
```

| name           | description                                   | required       | type     |
|----------------|-----------------------------------------------|----------------|----------|
| id             | The id of the shop.                           | auto-generated | Long     |
| name           | The name of the shop.                         |  true          | String   |
| description    | The description of the shop.                  |  false         | String   |
| location       | The location of the shop                      |  true          | Location |
| tags           | The tags of the shop                          |  false         | Tag      |

| field name |  type    |      values                   |
|------------|----------|-------------------------------|
| location   | Location | FIRST_FLOOR ("First Floor")   |
|            |          | SECOND_FLOOR ("Second Floor") |
|            |          | THIRD_FLOOR ("Third Floor")   |
|            |          | FOURTH_FLOOR ("Fourth Floor") |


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
  "name": "First Tag"
}
```
###### Tag Response Body
```json
{
  "id": 2,
  "name": "Second Tag",
  "shopId": [
      1
  ]
}
```

| name            | description                                   | required       | type   |
|-----------------|-----------------------------------------------|----------------|--------|
| id              | The id of the tag.                            | auto-generated | Long   |
| name            | The name of the tag.                          |  true (unique) | String |
| shops           | The shops assigned to the tag.                |  false         | Shop   |
