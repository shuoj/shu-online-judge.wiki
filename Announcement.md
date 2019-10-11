# Get All Announcements

## HTTP Request
```http request
GET /api/v1/announcements
```

## Response
```json
[
    {
        "id": 116,
        "authorId": 111,
        "authorName": "Sylvia",
        "content": "sixth announcement22",
        "title": "sixth",
        "modifiedDate": "2018-09-10 16:40:59"
    }
]
```
# Get a Specific Announcement

## HTTP Request
```http request
GET /api/v1/annoucements/:id
```

## Response
```json
{
    "id": 116,
    "authorId": 111,
    "authorName": "Sylvia",
    "content": "sixth announcement22",
    "title": "sixth",
    "modifiedDate": "2018-09-10 16:40:59"
}
```

# Create an announcement

> ADMIN Required

# HTTP Request
```http request
POST /api/v1/announcements
```

## Request Parameters
| Parameter	| Default	| Description		|
| ---			|---		|---				|
| `content`	| `null`	| 
| `title`	| `null`	| Unique				|

## Response
```json
{
    "id": 121,
    "authorId": 20,
    "authorName": "kastnerorz",
    "content": "test announce",
    "title": "test",
    "modifiedDate": "2018-10-03 12:02:06"
}
```

# Update a Specific Announcement

> ADMIN Required

# HTTP Request
```http request
PUT /api/v1/announcements/:id
```

## Request Parameters
| Parameter	| Default	| Description		|
| ---			|---		|---				|
| `content`	| `null`	| 
| `title`	| `null`	| Unique				|

## Response
```json
{
    "id": 121,
    "authorId": 20,
    "authorName": "kastnerorz",
    "content": "test announce",
    "title": "test",
    "modifiedDate": "2018-10-03 12:02:06"
}
```

# Delete a Specific Announcement

> ADMIN Required

# HTTP Request
```http request
DELETE /api/v1/announcements/:id
```

## Response
```json
{
    "id": 121,
    "authorId": 20,
    "authorName": "kastnerorz",
    "content": "test announce",
    "title": "test",
    "modifiedDate": "2018-10-03 12:02:06"
}