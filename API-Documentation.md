API DOCS


## Authentication

In every query to the database, the following request headers must be present:
`username` : The Database Administrative Username
`password` : The Database Administrative Password, **already hashed in MD5**. If you are using the XtremeDB Python Library, this will automatically be done for you. If not, use [hashlib](https://docs.python.org/3/library/hashlib.html#hash-algorithms) to hash your password into MD5.

## Passing Arguments into Requests

Arguments are passed into the db through the `?` html symbol. For example, passing `path` into the query:

```
requests.get("http://localhost:1901?path=default/data")
```

## Endpoints


