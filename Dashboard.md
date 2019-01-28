## Filecoin Dashboard

The [Filecoin Dashboard](http://nightly.kittyhawk.wtf:8010/) provides a visual way to see nodes on the Filecoin network coming to consensus. You can see peers on the network, the time since the last block was mined, and the heaviest tipsets (the blocks at the head of the Filecoin blockchain) for each peer. 

First, configure your node to [stream its activity](Getting-Started#start-streaming-activity-from-your-node):

```Shell
go-filecoin config heartbeat.beatTarget "/dns4/nightly.kittyhawk.wtf/tcp/9081/ipfs/QmVR3UFv588pSu8AxSw9C6DrMHiUFkWwdty8ajgPvtWaGU"
```

Then, visit the Dashboard: http://nightly.kittyhawk.wtf:8010.

If you nicknamed your node in [Getting Started](Getting-Started#name-your-filecoin-node), it will be listed by that nickname under "Peers". Otherwise, look for your node's alphanumeric id, which you can obtain by running `go-filecoin id`.

If your node is in consensus with all other nodes, you should see the tipset indicator colored green.
