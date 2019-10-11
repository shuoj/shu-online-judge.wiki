# Login

> Login and get a Token.

## HTTP Request
```http
POST /api/v1/auth
```

## Request Parameters
| Parameter|Type | Default| Description	|
| ---|---|---|---|
| `username`	|`string`| `null`	|					|
| `password`	|`string`| `null`	|					|

## Response
```
{
    "token":"..."
}
```
---

# Register

## HTTP Request
```http
POST /api/v1/register
```
## Request Parameters
| Parameter	| Default	| Description		|
| ---			|---		|---				|
| `username`	| `null`	| Unique			|
| `password`	| `null`	| 					|
| `email`		| `null`	| Unique			|

## Response

---
# Refresh Token

## HTTP Request
```http
GET /api/v1/refresh
```
## Response
```json
{
    "token":"..."
}
```
---