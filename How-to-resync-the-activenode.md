Sometimes activenode could start skipping blocks. 

You can check it there: https://llc.is/#/activenodes.

The main reason of this behavior that activenode has lost connection to the mainnet and start sending activities to its own private network.

Use `--resync-blockchain` option to check your local copy of blockchain and resync it with the mainnet.

If you was following this instructions - https://github.com/LocalCoinIS/LocalCoin-core/wiki/How-to-setup-Activenode-in-Ubuntu-18.04 stop your node service, that resync it, and restart service.

```
sudo systemctl stop llcnode
cd ~
cd myactivenode
./witness_node --resync-blockchain
```

Node will start downloading blocks, wait for it's end. Then press ctrl+c to exit and restart the service `sudo systemctl start llcnode`.