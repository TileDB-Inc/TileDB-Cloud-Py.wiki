# Viewing HTTP queries

This package uses [urllib3] to make HTTP requests. Client-side queries can be logged (see [SO answer](https://stackoverflow.com/a/31892364/508431) by running the following before making a TileDB-Cloud-Py query:
```
import http.client
http.client.HTTPConnection.debuglevel = 5
```