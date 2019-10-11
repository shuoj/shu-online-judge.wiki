# Get All Problems

## HTTP Request
```http
GET /api/v1/problems
```

## URL Parameters
| Parameter	| Default	| Description		|
| ---			|---		|---				|
| `page`	| `0`	|
| `size`	| `10`	|

## Query Parameters

| Parameter	| Default	| Description		|
| ---			|---		|---				|
| `title`	| `null` | fuzzy query
| `tags`| `null` | String,  separate `tagId` by commas

## Example
```http
GET /api/v1/problems?page=1&size=5&title=test&tags=37,42

```

## Response
```json
[
    {
        "id": 47,
        "authorId": 20,
        "authorName": "kastnerorz",
        "title": "test4",
        "description": "test",
        "timeLimit": 10,
        "ramLimit": 128,
        "difficulty": "HIGH",
        "enabled": true,
        "tagList": [
            {
                "id": 37,
                "name": "test"
            }
        ],
        "inputDesc": "test",
        "outputDesc": "test",
        "sampleIOList": [
            {
                "id": 48,
                "input": "test",
                "output": "test"
            },
            {
                "id": 49,
                "input": "test1",
                "output": "test1"
            }
        ],
        "specialJudged": false,
        "testData": "test",
        "hint": "",
        "source": "",
        "averageAcceptTime": 0,
        "acceptCount": 0,
        "submitCount": 0,
        "acceptRate": 0,
        "createDate": "2018-08-26T16:28:51",
        "lastUsedDate": "2018-08-26T16:28:51"
    },
    {
    	"...":"..."
    }
]
```
---
# Get a Specific Problem

## HTTP Request
```http
GET /api/v1/problems/:id
```

## Response
```json
{
    "...":"..."
}
```
---

# Create a Problem

## HTTP Request
```http
POST /api/v1/problems
```
## Request Parameters

> The parameter which default is "null" must be provided

| Parameter	| Default	| Description		|
| ---			|---		|---				|
| `authorId`	|			| 					|
| `title`		| 			| Unique			|
| `description`	|		|	 				|
| `timeLimit`	| 			| 					|
| `ramLimit`	| 			| 					|
| `difficulty`| 			| HIGH / MEDIUM / LOW |
| `enabled`	| `true`	| 					|
| `email`		| 			| 					|
| `tagList`	| 			| List				|
| `inputDesc`	| 			| 					|
| `outputDesc`| 			| Unique			|
| `sampleIOList`	| 		| List				|
| `sampleIOList.input`|
| `sampleIOList.output`|
| `specialJudged`	| `false` | 			|
| `testData`	| 			| file upload url|
| `hint`	|" "| 		|
| `source`|" "


## Response

> It will return the problem just created.

```json
{
  "...":"..."
}
```
---
# Update a Specific Problem

## HTTP Request
```http
PUT /api/v1/problems/:id
```

## Request Parameters

>Same as the previous one except the HTTP verb

| Parameter	| Default	| Description		|
| ---			|---		|---				|
| `authorId`	|			| 					|
| `title`		| 			| Unique			|
| `description`	|		|	 				|
| `timeLimit`	| 			| 					|
| `ramLimit`	| 			| 					|
| `difficulty`| 			| HIGH / MEDIUM / LOW |
| `enabled`	| `true`	| 					|
| `email`		| 			| 					|
| `tagList`	| 			| List				|
| `inputDesc`	| 			| 					|
| `outputDesc`| 			| Unique			|
| `sampleIOList`	| 		| List				|
| `sampleIOList.input`|
| `sampleIOList.output`|
| `specialJudged`	| `false` | 			|
| `testData`	| 			| file upload url|
| `hint`	|" "| 		|
| `source`|" "


## Response

> It will return the problem just updated.

```json
{
	"...":"..."
}
```
---
# Delete a Specific Problem

## HTTP Request
```http
DELETE /api/v1/problems/:id
```

## Response
```json
{
    "...":"..."
}
```
---

