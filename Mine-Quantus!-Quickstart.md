Create a rewards address in our mobile wallet:
- Download iPhone or Android here:
https://linktr.ee/quantusnetwork

Create a directory for our downloads
```bash
mkdir quantus
cd quantus
```

Download latest release of node:
- [https://github.com/Quantus-Network/chain/releases/latest](https://github.com/Quantus-Network/chain/releases/latest)

Download latest release of miner:
- [https://github.com/Quantus-Network/quantus-miner/releases/latest](https://github.com/Quantus-Network/quantus-miner/releases/latest)


[MacOS] Make binaries executable

```bash
xattr -d com.apple.quarantine quantus-node
xattr -d com.apple.quarantine quantus-miner-macos-aarch64
chmod u+x quantus-miner-macos-aarch64
```


In a new terminal window, run the external miner process
```bash
./quantus-miner-macos-aarch64 --workers 4
```

Generate a node identity for your node:

```bash
./quantus-node key generate-node-key --file node-key
```

In the main window, run the node - change MYNAME to your preferred node name


```bash
./quantus-node \
    --max-blocks-per-request 64 \
    --validator \
    --chain live_resonance \
    --external-miner-url "http://0.0.0.0:9833" \
    --sync full \
    --node-key-file node-key \
    --bootnodes /ip4/37.60.245.15/tcp/30333/p2p/QmYM5KSbc5abpfhCGC2NKhqWhGiPcgtmrFyihz4nSKT3SA \
    --rewards-address qznd1YWbgQrviV76psu5n8d24mHSuHtAc9JmJLB42gTELksvQ \
    --name MYNAME
```

It should now be syncing.

Watch progress here 
https://telemetry.res.fm/
