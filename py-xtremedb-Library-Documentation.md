Library Docs

Impression of DB Usage:
```py
xdb.info = {
  "address":"http://localhost:1901",
  "username":"admin",
  "password" : "abc"

} # Give library information of how to connect to db

db = xdb.init()
xdb.ensure_db("C:/Users/..../XtremeDB") # Ensure the DB Is up and running before the app that will be dependent on the DB starts.
```