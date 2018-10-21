Each CRUD request is always a POST request. The URL always determines what is done and with which model it is done. The body of the request is a JSON object, whatever is equipped with a params property. The params property contains either the object to be created or a filter that filters the results of Read. params can also contain an Id + Update Set to modify the object or just the Id to delete it.

Lets say we want to CRUD a User...

## Create

Url: /create/User

Request Body
```javascript
{
    "params": {
        "name": "John",
        "password": "d88807c3c0af47d4b2379262a513b441",
        "age": 25
    }
}
```

Response Body
```javascript
{
    "data":[{
        "_id":"5ba749ff4d8ca93738ad8522",
        "name":"John",
        "password":"d88807c3c0af47d4b2379262a513b441",
        "age":25
   }],
   "errors":null
}
```

## Read

URL: /read/User

Request Body
```javascript
{
    "params": {
        "name": "John",
        "RESTRICTIONS": {
            "limit": 1
        }
    }
}
```

Response Body
```javascript
{
    "data":[{
        "_id":"5ba749ff4d8ca93738ad8522",
        "name":"John",
        "password":"d88807c3c0af47d4b2379262a513b441",
        "age":25
   }],
   "errors":null
}
```

### RESTRICTIONS

The RESTRICTIONS Property is to set some Options for the Filter. The follow Options are available:

| Option | Description                           | Example                      |
|--------|---------------------------------------|------------------------------|
| limit  | limit the Result                      | {"limit": 5}                 |
| skip   | skip the first Datasets of the Reuslt | {"skip": 5}                  |
| sort   | sort the Result by Properties         | {"sort": {_id: 1, name: -1}} |

## Update

Url: /update/User

Request Body
```javascript
{
    "params": {
        "id": "5ba749ff4d8ca93738ad8522",
        "updateSet": {
            "name": "David"
        }
    }
}
```

Response Body
```javascript
{
    "data":true,
    "errors":null
}
```

## Delete

Url: /delete/User

Request Body
```javascript
{
    "params": {
        "id": "5ba749ff4d8ca93738ad8522"
    }
}
```

Response Body
```javascript
{
    "data":true,
    "errors":null
}
```

## Errors
When we do something that ends in a Error, for Example delete a User with an invalid ObjectId, we get the Error in the Response. In this Case the data in the Response is always null.

URL: /delete/User

Request Body
```javascript
{
    "params": {
        "id": "xyz"
    }
}
```

Response Body
```javascript
{
    "data":null,
    "errors":"child \"id\" fails because [\"id\" length must be at least 24 characters long]"
}
```

[Back to Index](https://github.com/nodejayes/molly/wiki)