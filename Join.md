# Group
- POST /group/:groupId/join

## POST /group/:groupId/join
### `request`

```
{
    "userId": "dlfajoeij0489u20"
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
