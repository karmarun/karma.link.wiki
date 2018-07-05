karma.link's JSON RPC API is exposed over HTTP on the address specified by command line flag `--http-bind` (or environment variable `KARMA_HTTP_BIND`). It uses Go's [`rpc/jsonrpc`](https://golang.org/pkg/net/rpc/jsonrpc/) package internally and hence only supports version 1.0 of the JSON RPC standard.

## Index

 - [v1.GetFiles](#v1getfiles)
 - [v1.GetContracts](#v1getcontracts)

## v1.GetFiles

Returns an array of strings representing the available file paths of managed smart contracts.

### Example Request
```json
{
    "jsonrpc": "1.0",
    "method": "v1.GetFiles",
    "params": [],
    "id": 1
}
```

### Example Response
```json
{
    "id": 1,
    "result": [
        "Test.sol",
        "subdir/ImportMe.sol"
    ],
    "error": null
}
```
## v1.GetContracts

Returns an array of strings indicating the names of all contracts defined in a particular file.

### Example Request
```json
{
    "jsonrpc": "1.0",
    "method": "v1.GetContracts",
    "params": [
        "Test.sol"
    ],
    "id": 1
}
```

### Example Response
```json
{
    "id": 1,
    "result": [
        "TestLibrary",
        "TestExtension",
        "TestInterface",
        "TestContract"
    ],
    "error": null
}
```