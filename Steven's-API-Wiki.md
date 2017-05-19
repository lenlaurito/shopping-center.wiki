# Shopping Center
## Table of Contents
- [Shop](#shop)
  - View Shop
  - View All Shop
  - Create Shop
  - Update Shop
  - Delete Shop
- [Tag](#tag)
  - View Tag
  - View All Tag
  - Create Tag
  - Update Tag
  - Delete Tag


***


### Shop

- #### View Shop
   - ##### Request = GET: `/shopping-center/api/v1/shop/{shopId}`
   - ##### Response = HTTP Status: `200 OK`
   - ##### Response Body = [Cinema Response Body](#cinema-response-body)
- #### View All Shop
   - ##### Request = GET: `/shopping-center/api/v1/shop`
   - ##### Response = HTTP Status: `200 OK`
   - ##### Response Body = [Shop Response Body](#shop-response-body)
   - ##### Parameters = [Shop Parameter List](#shop-parameter-list)
- #### Create Shop
   - ##### Request = POST: `/shopping-center/api/v1/shop`
   - ##### Request Body = [Shop Request Body](#shop-request-body)
   - ##### Response = HTTP Status: `201 CREATED`
   - ##### Response Body = [Shop Response Body](#shop-response-body)
- #### Update Shop
   - ##### Request = PUT: `/shopping-center/api/v1/shop/{shopId}`
   - ##### Request Body = [Shop Request Body](#shop-request-body)
   - ##### Response = HTTP Status: `200 OK`
   - ##### Response Body = [Shop Response Body](#shop-response-body)
- #### Delete Shop
   - ##### Request = DELETE: `/shopping-center/api/v1/shop/{shopId}`
   - ##### Response = HTTP Status: `204 NO_CONTENT`

##### Request
###### Shop Request Body
```json
{
  "name": "Shop Name",
  "description": "This is a Shop",
  "location": 3,
  "tags": [1,2,3]
}
```
##### Response
###### Shop Response Body
```json
{
  "id": 1,
  "name": "Shop Name",
  "description": "This is a Shop",
  "location": 3,
  "tags": [
    {
      "id": 1,
      "name": "Book",
      "shopId": [
        1
      ]
    },
    {
      "id": 2,
      "name": "Food",
      "shopId": [
        1
      ]
    },
    {
      "id": 3,
      "name": "Jewelry",
      "shopId": [
        1
      ]
    }
  ]
}
```
##### Shop Field Values
| name       	| description         		| required | type        | Possible Values |
|---------------|-------------------------------|----------|-------------|--------|
| id         	| Id of the Shop      		| generated| Long        | 1, 2, 3 |
| name       	| Name of the Shop    		| true     | String      | "Jolibee"|
| description   | Description of the Shop  	| true     | String      | "Fast food for everyone" |
| location      | Location of the Shop (Equivalent to Floors)  	| true     | Integer      | 1, 2, 3, 4 only|
| Tags      | Tags attached to the Shop  	| false     | List<'Tag>     | [Tag](#tag)

##### Shop Parameter List (All Parameters are Optional)
| name       | Possible Values         | type | description|
|------------|----------------|-----|-----|
| offset |1, 2, 3, 4, 5| Integer| Offset for what page to start on paginated request
| max |1, 2, 3, 4, 5| Integer| Maximum number of elements per page on paginated request
| tagId | 1, 2, 3, 4, 5| Long| Id of the Tag used to filter on request

***

### Tag

- #### View Tag
   - ##### Request = GET: `/shopping-center/api/v1/tag/{tagId}`
   - ##### Response = HTTP Status: `200 OK`
   - ##### Response Body = [Tag Response Body](#tag-response-body)
- #### View Tag Movie
   - ##### Request = GET: `/shopping-center/api/v1/tag`
   - ##### Response = HTTP Status: `200 OK`
   - ##### Response Body = [Tag Response Body](#tag-response-body)
- #### Create Tag
   - ##### Request = POST: `/shopping-center/api/v1/tag`
   - ##### Request Body = [Tag Request Body](#tag-request-body)
   - ##### Response = HTTP Status: `201 CREATED`
   - ##### Response Body = [Tag Response Body](#tag-response-body)
- #### Update Tag
   - ##### Request = PUT: `/shopping-center/api/v1/tag/{tagId}`
   - ##### Request Body = [Tag Request Body](#tag-request-body)
   - ##### Response = HTTP Status: `200 OK`
   - ##### Response Body = [Tag Response Body](#tag-response-body)
- #### Delete Tag
   - ##### Request = DELETE: `/shopping-center/api/v1/tag/{tagId}`
   - ##### Response = HTTP Status: `204 NO_CONTENT`

##### Request
###### Tag Request Body
```json
{
  "name": "Food"
}
```
##### Response
###### Tag Response Body
```json
{
  "id": 1,
  "name": "Food",
  "shopId": [
        1,
        2
      ]
}
```
##### Tag Field Values
| name       | description         | required | type        |possible values
|------------|---------------------|----------|------------ |-----|
| id       | Id of the Tag  | generated      | Long      | 1, 2, 3, 4, 5
| name       | Name of the Tag (Unique) | true      | String      | "Food"
| shop       | Shops the Tag is attached into  |generated |List<'Shop>     | [Shop](#shop) |