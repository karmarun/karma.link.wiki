karma.link's can be configured through command-line flags and / or environment variables. For any given configuration item karma.link will first check if a matching environment variable is set. If so, it will use it as a default. Command line flags override defaults.

## HTTP Bind

Sets the address and port to bind the JSON RPC API over HTTP. Defaults to `":8080"` (all interfaces on port 8080).

#### Command Line Flag

`--http-bind`

#### Environment Variable

`KARMA_HTTP_BIND`

## Geth RPC

Sets the URL or path to a running geth (or Parity) JSON RPC API. This can be a local IPC pipe, WebSocket or HTTP URL.


#### Command Line Flag

`--geth-rpc`

#### Environment Variable

`KARMA_GETH_RPC`

## Combined JSON

[will be replaced in the future]

Sets the initialization path to a `combined.json` file produced by the Solidity compiler. The file must have been generated through the use of `solc` with command line argument `--combined-json 'ast,bin'` set.


#### Command Line Flag

`--combined-json`

#### Environment Variable

`KARMA_COMBINED_JSON`

## Filesystem Auth Directory

Configures the path to a directory of Ethereum private keys.


#### Command Line Flag

`--fs-auth-dir`

#### Environment Variable

`KARMA_FS_AUTH_DIR`

