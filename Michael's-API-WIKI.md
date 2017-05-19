# Shopping Center Wiki
## Table of Contents
- **[Shop](#shop)**
  - [Listing Shops](#listing-shops)
  - [View Shop](#view-shop)
  - [Create Shop](#create-shop)
  - [Update Shop](#update-shop)
  - [Delete Shop](#delete-shop)
  - [Movie Request Body](#shop-request-body)
  - [Movie Response Body](#shop-response-body)
- **[Tag](#tag)**
  - [Listing Tag](#list-all-Tag)
  - [View Tag](#view-Tag)
  - [Create Tag](#create-Tag)
  - [Update Tag](#update-Tag)
  - [Delete Tag](#delete-Tag)
  - [Cinema Request Body](#cinema-request-body)
  - [Cinema Response Body](#cinema-response-body)

### Shop

#### Listing Shops
##### Request
GET: `/api/v1/shop`

#### Params
| Parameter name |   Required   |
|----------------|--------------|
| offset         | (Optional)   |
| max            | (Optional)   |
| tagName        | (Optional)   |


##### Response
HTTP Status: `200 OK`

Response Body: [Shop Response Body](#shop-response-body)

#### View Shop
##### Request
GET: `/api/v1/shop/{shopId}`

#### Response
HTTP Status: `200 OK`

Response Body: [ Response Body](#shop-response-body)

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
    "name": "jollibee",
    "description": "bida ang saya",
    "tags": [1,2,3,4,5]
    "location": ["FIRST_FLOOR]
}
```
###### Shop Response Body
```json
{
    "id": 1,
    "name": "jollibee",
    "description": "bida ang saya",
    "tags": [
        {
          "id": 1,
          "name": "restaurant"
        },
        {
          "id": 2,
          "name": "cloth"
        },
        {
          "id": 3,
          "name": "grocery"
        }
      ],
    "locations": ["FIRST_FLOOR]
}
```

| name           | description                                   | required       | type   |
|----------------|-----------------------------------------------|----------------|--------|
| id             | The id of the shop.                           | auto-generated | Long   |
| name           | The name of the shop.                         |  true          | String |
| description    | The description of the shop.                  |  false         | String |
| tags           | The duration of the shop.                     |  false         | List   |
| locations      | The description of the shop.                  |  false         | List   |


### Tag

#### List all Tags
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

Response Body: [Cinema Response Body](#cinema-response-body)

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
  "name": "Grocery"
}
```
###### Tag Response Body
```json
{
  "id": 1,
  "name": "Grocery"
}
```

| name           | description                                   | required       | type   |
|----------------|-----------------------------------------------|----------------|--------|
| id             | The id of the cinema.                         | auto-generated | Long   |
| name           | The name of the cinema.                       |  true          | String |

