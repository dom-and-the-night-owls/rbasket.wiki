# Endpoints

## Baskets

### Get Baskets
`GET /api/baskets`

#### Responses
* 200 OK

```json
{
  "baskets": [
    "basket22",
    "mybasket",
    "test123"
  ]
}
```

### Create new basket
`POST /api/baskets/{name}`

#### Responses
* 201 Created
```json
{
  "basketName": "mynewbasket"
}
```
* 409 Basket name taken

### Delete basket
`DELETE /api/baskets/{name}`

#### Responses
* 204 No Content - Basket is deleted
* 404 Not Found - Basket does not exist
## Requests

### Get Requests from a Basket
`GET /api/baskets/{name}/requests`

#### Responses
* 200 OK

```json
{
  "requests": [
    {<request data...>},
    {<request data...>},
  ]
}
```

* 422 Unprocessable Content - Basket does not exist (This is wrong in our backend it should be 404)

### Delete all requests in basket
`DELETE /api/baskets/{name}/requests`

#### Responses
* 204 No Content - Basket has been cleared (Need to update the backend to send the message)
* 404 Not Found - Basket does not exist

## Miscellaneous

### Generate random basket name (I feel this should be within the baskets path)
`GET /api/generate_name`

#### Responses
* 200 OK
```json
{ 
  "basketName": "randombasketname"
}
```

### Generate random basket name
`GET /api/generate_token?name=basketname`

#### Responses
* 200 Ok
```json
{ 
  "token": "tokenvalue"
}
```
* 400 Bad request - Missing basket name (Need to update the backend to the right status code)