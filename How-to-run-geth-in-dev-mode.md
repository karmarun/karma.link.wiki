To develop and test your smart contracts it's easiest to run a local geth node in "dev mode" and connect directly to its IPC pipe:

```bash
    geth \
    --nodiscover \
    --maxpeers 0 \
    --datadir  "/path/to/empty/directory" \
    --keystore "/path/to/private-key/directory" \
    --dev
```

This will start geth and print out some information. Pay attention to the following line:

```
INFO [07-12|17:46:13.745] IPC endpoint opened    url=/path/to/geth.ipc
```

Take note of `/path/to/geth.ipc` and use it as karma.link's `--geth-rpc` configuration flag.