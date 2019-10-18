The python client is mostly code generated using the openapi code generator. There are currently a single code generated clients:

- REST server API (array registration, udfs, serverless sql, etc). [Link to spec](https://github.com/TileDB-Inc/TileDB-REST/blob/master/swagger.yml)

There is a bash [script](https://github.com/TileDB-Inc/TileDB-Cloud-Py/blob/master/update_generated.sh) to regenerate the client code from the linked specs above.

## Procedure

```bash
# Clone (or pull) the repos where
$ cd /tmp/
$ git clone git@github.com:TileDB-Inc/TileDB-REST.git

# Regenerate
$ cd /path/to/TileDB-Distributed--Cloud-Py
$ rm -rf tiledb/cloud/rest_api && ./update_generated.sh rest /tmp/TileDB-REST/ tiledb/cloud
```

