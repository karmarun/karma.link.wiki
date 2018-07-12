## Reference

- [Configuration](https://github.com/karmarun/karma.link/wiki/Configuration)
- [JSON RPC API v1](https://github.com/karmarun/karma.link/wiki/JSON-RPC-API-v1)

## Compatibility

karma.link is compatible with Go 1.9+ and geth/Parity nodes running Ethereum Byzantium, although it should work with any version from Homestead up.

## Getting Started

In order to start using karma.link, write a smart contract and install `solc`, the
[Solidity compiler](http://solidity.readthedocs.io/en/latest/installing-solidity.html).

Compile your contract(s) using `solc` as follows:

```bash
$ solc --combined-json 'ast,bin' *.sol > combined.json
```

This will produce a file named `combined.json` containing the AST and binary code of
your Solidity project.

You will also need the URL or IPC-path to a running geth RPC instance and,
for authenticated procedures, a private key. See [running geth in dev mode](https://github.com/karmarun/karma.link/wiki/Running-geth-in-dev-mode).

Now you can start karma.link (see README for installation instructions) as follows:

```bash
$ karma.link \
    --combined-json "/path/to/combined.json" \
    --geth-rpc      "/path/to/geth.ipc" \ # might be an URL
    --fs-auth-dir   "/path/to/private_key_directory"
```
