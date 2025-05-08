## Baskets

### Create new basket
`POST /api/baskets/{name}`

#### Responses
* 201 Created

### Get Baskets
`GET /api/baskets`

#### Responses
* 200 OK
```json
{
  "names": [
    "basket22",
    "mybasket",
    "test123"
  ]
}
```

### Delete basket
`DELETE /api/baskets/{name}`

#### Responses
* 204 No Content - Basket is deleted
* 404 Not Found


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
* 404 Not Found - No such basket

### Delete all requests in basket
`DELETE /api/baskets/{name}/requests`

#### Responses
* 204 No Content - Basket has been cleared.
* 404 Not Found - No such basket.