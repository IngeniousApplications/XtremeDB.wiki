API Documentation

## Authentication

In every query to the database, the following request headers must be present:
`username` : The Database Administrative Username
`password` : The Database Administrative Password, **already hashed in MD5**. If you are using the XtremeDB Python Library, this will automatically be done for you. If not, use [hashlib](https://docs.python.org/3/library/hashlib.html#hash-algorithms) to hash your password into MD5.

## Passing Arguments into Requests

Arguments are passed into the db through the `?` html symbol. For example, passing `path` into the query:

```
requests.get("http://localhost:1901?path=default/data")
```

## Storage Data

In XDB, Files are stored in storage groups. Storage Groups (aka path) can have sub-groups, sub-sub-groups, etc.
Each Main storage group have different database storage files to prevent a huge database size.
An attempt to access a undefined group will end up automatically creating a new group with the name stated.
Each .xdb file will have a maximum file size of 10mb. If the file size is exceed, a new .xdb file will automatically be created and extended to prevent overflooding.

Accessing the path users/main/token will look something like this:
```
requests.get("http://localhost:1901?path=users/main/token")
```
## Endpoints

`/paths`
View database paths
`/get`
`/edit`

`/tree`
