karma.link's JSON RPC API is exposed over HTTP on the address specified by command line flag `--http-bind` (or environment variable `KARMA_HTTP_BIND`). It uses Go's [`rpc/jsonrpc`](https://golang.org/pkg/net/rpc/jsonrpc/) package internally and hence only supports version 1.0 of the JSON RPC standard.

## Index

 - [v1.GetFiles](#v1getfiles)
 - [v1.GetContracts](#v1getcontracts)
 - [v1.GetFile](#v1getfile)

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

## v1.GetFile

Retrieves all contract definitions in a file.

### Example Request
```json
{
    "jsonrpc": "1.0",
    "method": "v1.GetFile",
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
    "result": {
        "TestContract": {
            "kind": "contract",
            "file": "Test.sol",
            "name": "TestContract",
            "parents": [
                "subdir/ImportMe.sol:ImportMe"
            ],
            "natSpec": "",
            "contractKind": "contract",
            "api": {
                "...": "..."
            },
            "types": {
                "...": "..."
            },
            "binary": "..."
        },
        "TestExtension": {
            "kind": "contract",
            "file": "Test.sol",
            "name": "TestExtension",
            "parents": [
                "Test.sol:TestInterface",
                "Test.sol:TestContract",
                "subdir/ImportMe.sol:ImportMe"
            ],
            "natSpec": "",
            "contractKind": "contract",
            "api": {
                "...": "..."
            },
            "types": {},
            "binary": "..."
        },
        "TestInterface": {
            "kind": "contract",
            "file": "Test.sol",
            "name": "TestInterface",
            "parents": [],
            "natSpec": "",
            "contractKind": "interface",
            "api": {
                "...": "..."
            },
            "types": {},
            "binary": "0x"
        },
        "TestLibrary": {
            "kind": "contract",
            "file": "Test.sol",
            "name": "TestLibrary",
            "parents": [],
            "natSpec": "",
            "contractKind": "library",
            "api": {
                "...": "..."
            },
            "types": {
                "...": "..."
            },
            "binary": "..."
        }
    },
    "error": null
}
```
