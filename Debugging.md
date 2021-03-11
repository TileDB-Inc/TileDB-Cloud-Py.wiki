# Viewing HTTP queries

The simplest way to verify as-sent request data on the client side is to use netcat (or a python HTTP echo server) and override the REST endpoint.

1) `export TILEDB_REST_HOST=http://localhost:8080`
  - note: the TileDB Embedded config parameter `rest.server_address` does _not_ currently apply to TileDB-Cloud-Py config context
2) run `nc -lv 8080` in a separate terminal
3) run a TileDB-Cloud-Py command and view the HTTP requests in the verbose `nc` output
  - note: some parts of the request are base64-encoded so would need to be decoded to verify.