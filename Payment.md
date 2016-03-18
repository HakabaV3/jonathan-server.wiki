# Payment
- POST /group/:groupId/payment
- DELETE /group/:groupId/payment/:paymentId

## POST /group/:groupId/payment
### `request`

```
{
  "price": 10000,
  "title": "sushi",
  "payerId": "dlfajoeij0489u20"
}
```

### `response`

```
{
  "status": 200,
  "result": {
    "groups": [{
      "id": "dlfajoeij0489u20",
      "name": "hakaba",
      "created": 12345678,
      "updated": 12345678,
      "members": [{
        "id": "dlfajoeij0489u20",
        "name": "kikurage",
        "created": 12345678,
        "updated": 12345678
      }, {
        "id": "dlfajoeij0489u20",
        "name": "dooor",
        "created": 12345678,
        "updated": 12345678
      }, {
        "id": "dlfajoeij0489u20",
        "name": "jinssk",
        "created": 12345678,
        "updated": 12345678
      }, {
        "id": "dlfajoeij0489u20",
        "name": "susaki",
        "created": 12345678,
        "updated": 12345678
      }],
      "payments": [{
        "id": "dlfajoeij0489u20",
        "title": "Wii U",
        "price": 40000,
        "payerId": "dlfajoeij0489u20"
      }, {
        "id": "dlfajoeij0489u20",
        "title": "sushi",
        "price": 10000,
        "payerId": "dlfajoeij0489u20"
      }]

    }]
  }
}
```

## DELETE /group/:groupId/payment/:paymentId
### `response`

```
{
    "status": 200,
    "result": {}
}
```
