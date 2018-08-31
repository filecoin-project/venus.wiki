### How to proof
- Concepts
- Details needed to run proving functions

### Set up a storage miner
* First, create a miner: `go-filecoin miner create [--from=<from>] [--peerid=<peerid>] [--] <pledge> <collateral>`
* Next, put it on-chain by mining a block containing this (can be self-referential)

At this point, you need storage users to submit bids. If you are running locally, submit a bid with: `go-filecoin client add-bid [--from=<from>] [--] <size> <price>`

Now, you can have your miner submit an ask: `go-filecoin miner add-ask [--from=<from>] [--] <miner> <size> <price>`

### Example script
(makes bid, makes ask, makes deal, fetch deal content)
https://github.com/filecoin-project/filecoin-network-sim/blob/d1a65992edf9285a11693f38a64d1d4b2b850d5d/demos/makeDeal.sh