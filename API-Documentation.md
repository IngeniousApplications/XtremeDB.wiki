API Documentation

## Authentication

In every query to the database, the following request headers must be present:

`username` : The Database Administrative Username

`password` : The Database Administrative Password, **already hashed in MD5**. If you are using the XtremeDB Python Library, this will automatically be done for you. If not, use [hashlib](https://docs.python.org/3/library/hashlib.html#hash-algorithms) to hash your password into MD5.

## Passing Arguments into Requests

Arguments are passed into the db through the `?` html symbol. For example, passing `path` into the query:

```
requests.get("http://localhost:1901?path=default-data")
```

## Storage Data

In XDB, Files are stored in storage groups. Storage Groups (aka path) can have sub-groups, sub-sub-groups, etc.

Each storage group have different database storage files to prevent a huge database size.

An attempt to access a undefined group will end up automatically creating a new group with the name stated.

Accessing the path users/main/token will look something like this:
```
requests.get("http://localhost:1901?path=users-main-token")
```
## Endpoints

### /paths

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

### /tree

View database tree, sorted in alphabetical order.
**This endpoint takes some time to return depending on the database size.**

Example return value:
```
default
default-abc
default-abc-def
default-abc-ghi
perms
perms-v2
``` 

### /get
Returns the complete data for a specified group. 
You are advised to use more groups in order to prevent a long return time.

**This endpoint does not create a group. If the group you are trying to get information from is non-existent, then an empty dictionary ( `{}` ) will be returned and the group will not exist still.**

**Parameters**:

`path` : The group to retrive information from.

optional `returnint` : `boolean`. Defaults to False, but if set to True, then a single integer will be returned, 0 if the group is existent and 1 if the group is non-existent.

** Return **:
There are several possible returned values, ranging from:

- json : The data in the group serialized in a JSON form

- str : If `boolean` was set to True, then an integer-value string will be returned

- str : A `"400"` (Bad Request) will be returned if `path` is not specified. **DO TAKE NOTE THAT THE RETURN CODE WILL NOT BE 400.

Example Query:
```
>>> import requests
>>> r = requests.get("http://localhost:1901/get?path=default&returnint=True") # Path exists
>>> r.text
"0"
>>> r = requests.get("http://localhost:1901/get?path=default") # Path exists
>>> r.json()
{"sample_value":"The value does get returned! Cool!"}
>>> r = requests.get("http://localhost:1901/get?path=test&returnint=True") # Path does not exist
>>> r.text
"1"
>>> r = requests.get("http://localhost:1901/get?path=test") # Path does not exist
>>> r.json()
{}
>>> r = requests.get("http://localhost:1901/get") # Path is not specified
>>> r.text
"400"
```
### /edit
Edit / Create the data for a group. **THIS IS A POST ENDPOINT.**

**If the attempted access group is non-existent, then a group will be automatically created.**

### /group_mgr
Manage DB Groups, eg. Delete / Rename

### /list_subgroups
List subgroups of a given group


