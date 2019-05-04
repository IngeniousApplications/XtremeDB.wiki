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
Each storage group have different database storage files to prevent a huge database size.
An attempt to access a undefined group will end up automatically creating a new group with the name stated.

Accessing the path users/main/token will look something like this:
```
requests.get("http://localhost:1901?path=users/main/token")
```
## Endpoints

`/paths`
View database paths
Data returned from this endpoint is not meant for a program to be able to comprehend. This should be used for debugging purposes only.
Example return value:
```
Folder PATH listing for volume XtremeCoder OS
Volume serial number is ######## ####:####
C:\...\MAINDB\STORAGE_DATA
    default.xdb
    
No subfolders exist 
```

`/tree`
View database tree
Example return value:
```
default
default-abc
default-abc-def
default-abc-ghi
perms
perms-v2
``` 
`/get`
`/edit`


