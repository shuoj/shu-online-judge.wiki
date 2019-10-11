# Get All Groups

## HTTP Request
```http request
GET /api/v1/groups
```

## Response
```json
[
    {
        "id": 123,
        "name": "更改",
        "createDate": "2018-10-04T16:31:40",
        "jwtUserList": [
            {
                "username": "shu-test",
                "firstname": null,
                "lastname": null,
                "email": "test@163.com",
                "school": "上海大学",
                "signature": null,
                "acCount": 0,
                "submitCount": 0,
                "acRate": 0,
                "enabled": true,
                "authorities": [
                    {
                        "authority": "ROLE_USER"
                    }
                ]
            },
            {
                "username": "Sylvia",
                "firstname": null,
                "lastname": null,
                "email": "sylviaagirl@163.com",
                "school": "上海大学",
                "signature": null,
                "acCount": 0,
                "submitCount": 0,
                "acRate": 0,
                "enabled": true,
                "authorities": [
                    {
                        "authority": "ROLE_ADMIN"
                    }
                ]
            }
        ]
    },
    {
        "id": 125,
        "name": "test three!!!",
        "createDate": "2018-09-18T21:30:00",
        "jwtUserList": [
            {
                "username": "test",
                "firstname": null,
                "lastname": null,
                "email": "test@oj.kastner.cn",
                "school": "上海大学",
                "signature": null,
                "acCount": 0,
                "submitCount": 0,
                "acRate": 0,
                "enabled": true,
                "authorities": [
                    {
                        "authority": "ROLE_ADMIN"
                    }
                ]
            }
        ]
    }
]
```
# Get a Specific Group

## HTTP Request
```http request
GET /api/v1/groups/:id
```

## Response
```json
{
    "id": 123,
    "name": "更改",
    "createDate": "2018-10-04T16:31:40",
    "jwtUserList": [
        {
            "username": "shu-test",
            "firstname": null,
            "lastname": null,
            "email": "test@163.com",
            "school": "上海大学",
            "signature": null,
            "acCount": 0,
            "submitCount": 0,
            "acRate": 0,
            "enabled": true,
            "authorities": [
                {
                    "authority": "ROLE_USER"
                }
            ]
        },
        {
            "username": "test",
            "firstname": null,
            "lastname": null,
            "email": "test@oj.kastner.cn",
            "school": "上海大学",
            "signature": null,
            "acCount": 0,
            "submitCount": 0,
            "acRate": 0,
            "enabled": true,
            "authorities": [
                {
                    "authority": "ROLE_ADMIN"
                }
            ]
        },
        {
            "username": "Sylvia",
            "firstname": null,
            "lastname": null,
            "email": "sylviaagirl@163.com",
            "school": "上海大学",
            "signature": null,
            "acCount": 0,
            "submitCount": 0,
            "acRate": 0,
            "enabled": true,
            "authorities": [
                {
                    "authority": "ROLE_ADMIN"
                }
            ]
        }
    ]
}
```

# Create a group

> ADMIN Required

## HTTP Request
```http request
POST /api/v1/groups
```

## Request Parameters
| Parameter	| Default	| Description		|
| ---			|---		|---				|
| `name`	| `null`	| groupName


## Response
```json
{
    "id": 131,
    "name": "2018年冬季赛",
    "createDate": "2018-10-05T13:55:19.593",
    "jwtUserList": null
}
```

# Update a Specific Group

> ADMIN Required

## HTTP Request
```http request
PUT /api/v1/groups/:id
```

## Request Parameters
| Parameter	| Default	| Description		|
| ---			|---		|---				|
| `name`	| `null`	|

## Response
```json
{
    "id": 131,
    "name": "2018年冬季赛热身赛",
    "createDate": "2018-10-05T13:55:20",
    "jwtUserList": []
}
```

# Delete a Specific Group

> ADMIN Required

## HTTP Request
```http request
DELETE /api/v1/groups/:id
```

## Response
```json
{
    "id": 131,
    "name": "2018年冬季赛热身赛",
    "createDate": "2018-10-05T13:55:20",
    "jwtUserList": null
}

```

# Add Members to group

> ADMIN Required

## HTTP Request
```http request
POST /api/v1/groups/:id/members
```

## Request Parameter
| Parameter	| Default	| Description		|
| ---			|---		|---				|
| `userIdList`	| `null`	|example:[20,91,111]

## Response

```
{
    "id": 132,
    "name": "2019年春季赛",
    "createDate": "2018-10-05T14:15:53",
    "jwtUserList": [
        {
            "username": "kastnerorz",
            "firstname": null,
            "lastname": null,
            "email": "kastnerorz@gmail.com",
            "school": "上海大学",
            "signature": null,
            "acCount": 0,
            "submitCount": 0,
            "acRate": 0,
            "enabled": true,
            "authorities": [
                {
                    "authority": "ROLE_ADMIN"
                }
            ]
        },
        {
            "username": "iris",
            "firstname": null,
            "lastname": null,
            "email": "iris@test.com",
            "school": "上海大学",
            "signature": null,
            "acCount": 0,
            "submitCount": 0,
            "acRate": 0,
            "enabled": true,
            "authorities": [
                {
                    "authority": "ROLE_USER"
                }
            ]
        }
    ]
}
```

# Delete Members in a specific group

> ADMIN Required

# HTTP Request

```http request
DELETE /api/v1/groups/:id/members
```

## Request Parameters
| Parameter	| Default	| Description		|
| ---			|---		|---				|
| `userIdList`	| `null`	|example:[20,91,111]


## Response

```
{
    "id": 132,
    "name": "2019年春季赛",
    "createDate": "2018-10-05T14:15:53",
    "jwtUserList": [
        {
            "username": "iris",
            "firstname": null,
            "lastname": null,
            "email": "iris@test.com",
            "school": "上海大学",
            "signature": null,
            "acCount": 0,
            "submitCount": 0,
            "acRate": 0,
            "enabled": true,
            "authorities": [
                {
                    "authority": "ROLE_USER"
                }
            ]
        }
    ]
}
```

