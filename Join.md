# Join
- POST /group/join

## POST /group/join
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
