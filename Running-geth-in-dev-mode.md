If you don't have geth installed yet, [click here](https://www.ethereum.org/cli).

To develop and test your smart contracts it's easiest to run a local geth node in "dev mode" and connect directly to its IPC pipe:

```bash
geth \
--nodiscover \
--maxpeers 0 \
--datadir  "/path/to/empty/directory" \
--keystore "/path/to/private-key/directory" \
--dev
```

This will start geth, create a new private key (passphrase = "") in the directory specified in `--keystore` and print out some information.

Pay attention to the following line in geth's output:

```
INFO [07-12|17:46:13.745] IPC endpoint opened    url=/path/to/geth.ipc
```

Take note of `/path/to/geth.ipc` and use it as karma.link's `--geth-rpc` configuration flag.

## Resetting the local chain

In order to reset / wipe all local blockchain data, simply delete the data directory specified in geth's `--datadir` flag.