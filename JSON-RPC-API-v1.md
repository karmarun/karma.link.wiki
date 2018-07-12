karma.link's JSON RPC API is exposed over HTTP on the address specified by command line flag `--http-bind`
(or environment variable `KARMA_HTTP_BIND`, see [Configuration](https://github.com/karmarun/karma.link/wiki/Configuration)).
It uses Go's [`rpc/jsonrpc`](https://golang.org/pkg/net/rpc/jsonrpc/) package internally and hence only supports version 1.0
of the JSON RPC standard.

## Index

Unauthenticated Procedures

 - [v1.GetFiles](#v1getfiles)
 - [v1.GetContracts](#v1getcontracts)
 - [v1.GetFile](#v1getfile)
 - [v1.GetContract](#v1getcontract)
 - [v1.GetType](#v1gettype)
 - [v1.GetOverloads](#v1getoverloads)
 - [v1.GetFunction](#v1getfunction)
 - [v1.EncodeFunctionCall](#v1encodefunctioncall)

Authenticated Procedures

 - [v1.Authenticate](#v1authenticate)
 - [v1.CreateContract](#v1createcontract)
 - [v1.DispatchFunctionCall](#v1dispatchfunctioncall)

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

## v1.GetContract

Returns an individual contract definition from a file.

### Example Request
```json
{
    "jsonrpc": "1.0",
    "method": "v1.GetContract",
    "params": [
        {
            "file": "Test.sol",
            "contract": "TestContract"
        }
    ],
    "id": 1
}
```

### Example Response
```json
{
    "id": 1,
    "result": {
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
    "error": null
}
```

## v1.GetType

Retrieves a named type definition (a struct or enum) from a contract.

### Example Request
```json
{
    "jsonrpc": "1.0",
    "method": "v1.GetType",
    "params": [
        {
            "file": "Test.sol",
            "contract": "TestContract",
            "type": "Bar"
        }
    ],
    "id": 1
}
```

### Example Response
```json
{
    "id": 1,
    "result": {
        "kind": "type",
        "definition": {
            "kind": "named",
            "name": "Test.sol:TestContract.Bar",
            "type": {
                "kind": "struct",
                "keys": [
                    "bar"
                ],
                "types": [
                    {
                        "kind": "elementary",
                        "name": "uint256"
                    }
                ]
            }
        }
    },
    "error": null
}
```

## v1.GetOverloads

Returns all overloads of a function name in a contract.

### Example Request
```json
{
    "jsonrpc": "1.0",
    "method": "v1.GetOverloads",
    "params": [
        {
            "file": "Test.sol",
            "contract": "TestContract",
            "function": "zap"
        }
    ],
    "id": 1
}
```

### Example Response
```json
{
    "id": 1,
    "result": [
        {
            "kind": "function",
            "signature": "zap()",
            "fingerprint": "262d6152",
            "name": "zap",
            "natSpec": "",
            "visibility": "external",
            "inputs": [],
            "outputs": [
                {
                    "kind": "type",
                    "definition": {
                        "kind": "elementary",
                        "name": "uint16"
                    }
                },
                {
                    "kind": "type",
                    "definition": {
                        "kind": "elementary",
                        "name": "uint16"
                    }
                }
            ]
        },
        {
            "kind": "function",
            "signature": "zap(uint16)",
            "fingerprint": "882822e8",
            "name": "zap",
            "natSpec": "",
            "visibility": "external",
            "inputs": [
                {
                    "kind": "type",
                    "definition": {
                        "kind": "elementary",
                        "name": "uint16"
                    }
                }
            ],
            "outputs": []
        }
    ],
    "error": null
}
```

## v1.GetFunction

Returns a particular function of a contract, given its signature.

### Example Request
```json
{
    "jsonrpc": "1.0",
    "method": "v1.GetFunction",
    "params": [
        {
            "file": "Test.sol",
            "contract": "TestContract",
            "signature": "zap(uint16)"
        }
    ],
    "id": 1
}
```

### Example Response
```json
{
    "id": 1,
    "result": {
        "kind": "function",
        "signature": "zap(uint16)",
        "fingerprint": "882822e8",
        "name": "zap",
        "natSpec": "",
        "visibility": "external",
        "inputs": [
            {
                "kind": "type",
                "definition": {
                    "kind": "elementary",
                    "name": "uint16"
                }
            }
        ],
        "outputs": []
    },
    "error": null
}
```


## v1.EncodeFunctionCall

ABI-encodes a solidity function invokation using JSON arguments.

### Example Request
```json
{
    "jsonrpc": "1.0",
    "method": "v1.EncodeFunctionCall",
    "params": [
        {
            "file": "Test.sol",
            "contract": "TestContract",
            "signature": "egal(uint32[][])",
            "arguments": [
                [
                    [1, 2, 3],
                    [4, 5],
                    [6],
                    []
                ]
            ]
        }
    ],
    "id": 1
}
```

### Example Response
```json
{
    "id": 1,
    "result": "0xcce62e5d0000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000000400000000000000000000000000000000000000000000000000000000000000800000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000000000000000000000016000000000000000000000000000000000000000000000000000000000000001a00000000000000000000000000000000000000000000000000000000000000003000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000000000000000000000020000000000000000000000000000000000000000000000000000000000000003000000000000000000000000000000000000000000000000000000000000000200000000000000000000000000000000000000000000000000000000000000040000000000000000000000000000000000000000000000000000000000000005000000000000000000000000000000000000000000000000000000000000000100000000000000000000000000000000000000000000000000000000000000060000000000000000000000000000000000000000000000000000000000000000",
    "error": null
}
```


## v1.Authenticate

Authenticate with a key provider. Providers / authenticators are pluggable and the structure of
`credentials` varies depending on which one you use. The example below makes use of the default `auth/fs`
authenticator, which reads private keys from a directory. The response structure of this call also
depends on the authenticator used but is always some sort of "token", which you include in requests
to other authenticated calls.

### Example Request
```json
{
    "jsonrpc": "1.0",
    "method": "v1.Authenticate",
    "params": [
        {
            "authenticator": "fs",
            "credentials": {
                "filepath": [
                    "path",
                    "to",
                    "my.key"
                ],
                "passphrase": "my-secret-passphrase"
            }
        }
    ],
    "id": 1
}
```

### Example Response
```json
{
    "id": 1,
    "result": {
        "address": "0x86b9e45598287CdBb2ad11DfEBEb2b4D5dcE7265",
        "secret":  "i+Rw7biYkvY5zFuWVAIX3FOWe8KQ6iiwg6Xi60ZAQIWOzZlji275AkBtARiXjRxykeD91MkDK5I9Xh0hxzjhzQ==",
        "expires": "2018-07-05T16:37:51+02:00"
    },
    "error": null
}
```

## v1.CreateContract

Deploys a contract to Ethereum, returning a transaction receipt. The address of the deployed
contract is the field `contractAddress` in the response.

Parameters `gasLimit` and `gasPrice` are optional.

### Example Request
```json
{
    "jsonrpc": "1.0",
    "method": "v1.CreateContract",
    "params": [
        {
            "file": "Test.sol",
            "contract": "TestContract",
            "gasLimit": 5000000,
            "gasPrice": 44000000000,
            "auth": {
                "address": "0x86b9e45598287CdBb2ad11DfEBEb2b4D5dcE7265",
                "secret":  "i+Rw7biYkvY5zFuWVAIX3FOWe8KQ6iiwg6Xi60ZAQIWOzZlji275AkBtARiXjRxykeD91MkDK5I9Xh0hxzjhzQ==",
                "expires": "2018-07-05T16:37:51+02:00"
            }
        }
    ],
    "id": 1
}
```

### Example Response
```json
{
    "id": 1,
    "result": {
        "status": "0x1",
        "transactionHash": "0x2f207bf941a5d92b360746fd8d3f792158e746118411dbd476be6e991607d7fb",
        "blockHash": "0xfbd281a003f7ad2cbb72ae49c022d633a70c0c57bfda261cff618b758530ff8d",
        "transactionIndex": "0x0",
        "blockNumber": "0xcd",
        "cumulativeGasUsed": "0x1b64e2",
        "gasUsed": "0x1b64e2",
        "contractAddress": "0x91bc62fb8f570d7b7f253fc7a787aafff5cb99f3",
        "logs": []
    },
    "error": null
}
```

## v1.DispatchFunctionCall

Dispatches a function call to a smart contract, taking JSON arguments, encoding them on-the-fly and
decoding the resulting ABI response back into JSON for you.

The `mode` parameter is optional and can be `default`, `callOnly` or `transactionOnly`.
 - `default`: Spends no gas if not necessary.
 - `callOnly`: Never spends gas, any state changes won't be applied in the blockchain.
 - `transactionOnly`: Forces a transaction (spends gas), does not return the result of the call.

Parameter `gasLimit` is also optional.

### Example Request
```json
{
    "jsonrpc": "1.0",
    "method": "v1.DispatchFunctionCall",
    "params": [
        {
            "file": "Test.sol",
            "contract": "TestContract",
            "signature": "mix(int32[][])",
            "arguments": [
                [[1,2,3],[4,5,6]]
            ],
            "gasLimit": 5000000,
            "mode": "default",
            "target": "0x91bc62fb8f570d7b7f253fc7a787aafff5cb99f3",
            "auth": {
                "address": "0x86b9e45598287CdBb2ad11DfEBEb2b4D5dcE7265",
                "secret":  "i+Rw7biYkvY5zFuWVAIX3FOWe8KQ6iiwg6Xi60ZAQIWOzZlji275AkBtARiXjRxykeD91MkDK5I9Xh0hxzjhzQ==",
                "expires": "2018-07-05T16:37:51+02:00"
            }
        }
    ],
    "id": 1
}
```

### Example Response

Note that `mix(int32[][])` returns `(int32[][], bytes, int64)`

```json
{
    "id": 1,
    "result": {
        "result": [
            [
                [3, 2, 1],
                [9, 8, 7]
            ],
            "Hello, world!",
            -34
        ]
    },
    "error": null
}
```
