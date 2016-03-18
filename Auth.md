## Auth

- GET /auth/me
- POST /auth  
- DELETE /auth

POSTのみ `X-Session-Token` は必要ない

### GET /auth/me

### `response`

```
{
    "status": 200,
    "result": {
    	"user": {
    		"id": "dlfajoeij0489u20",
    		"name": "kikurage",
    		"token": "93814h523nrfewjnr0293u"
    		"created": 12345678,
    		"updated": 12345678
    	}
    }
}
```

### POST /auth

#### `request`

```
{
    "name": "dooor",
    "password": "dooor_password"
}
```
#### `response`

```
{
    "status": 200,
    "result": {
    	"user": {
    		"id": "dlfajoeij0489u20",
    		"name": "dooor",
    		"token": "93814h523nrfewjnr0293u"
    		"created": 12345678,
    		"updated": 12345678
    	}
    }
}
```

### DELETE /auth

#### `response`

```
{
    "status": 200,
    "result": {}
}
```
