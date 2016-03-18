# Group
- GET /group
- PUT /group/:groupId
- POST /group
- DELETE /group/:groupId

## GET /group
## `response`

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

## PUT /group
### `request`

```
{
    "userId": "dlfajoeij0489u20"
}
```

### `response`

```
{
  "status": 200,
  "result": {
    "group": {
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
        "name": "jinssk",
        "created": 12345678,
        "updated": 12345678
      }],
      "payments": []
    }
  }
}
```

## POST /group
### `request`

```
{
    "name": "hakaba"
}
```

### `response`

```
{
  "status": 201,
  "result": {
    "group": {
      "id": "dlfajoeij0489u20",
      "name": "hakaba",
      "created": 12345678,
      "updated": 12345678,
      "members": [{
        "id": "dlfajoeij0489u20",
        "name": "kikurage",
        "created": 12345678,
        "updated": 12345678
      }],
      "payments": []
    }
  }
}
```

## DELETE /group/:groupId
### `response`

```
{
    "status": 200,
    "result": {}
}
```
