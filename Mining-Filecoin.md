This guide is provides an overview of how mining works, and a step-by-step of how to mine on the Filecoin network.

## Table of contents

* [What is mining?](#what-is-mining)
* [Start mining](#start-mining)
* [Explore mined blocks](#explore-mined-blocks)
* [Create an ask](#create-an-ask)
* [Accept a deal and get paid](#accept-a-deal-and-get-paid)
* [Stop mining](#stop-mining)

## <div id="what-is-mining" />What is mining?

In most blockchain protocols, "miners" are the participants on the network that do the work necessary to keep the blockchain valid and secure. For providing these services, miners are compensated in the native cryptocurrency. The term "miner" emerged to compare the work of securing blockchains with that of gold miners who expended resources to expand the supply of gold.
<!--
One key difference between Proof-of-Work systems (such as Bitcoin) and Filecoin is that Filecoin is designed to generate a native token as. More specifically, in the case of Filecoin, miners secure the network by computing proofs of storage and the overall purpose of the network is for miners to provide storage to other users. Contrast this to Bitcoin, in which miners secure the network by computing wasteful proofs of work, while the overall purposes of the network are transactions and store-of-value.-->

The Filecoin network will have multiple types of miners:
* Storage miners
* Retrieval miners
* Repair miners

In the current implementation, we focus mostly on storage miners. A storage miner sells storage capacity in exchange for filecoin.

## Start mining

After you `init` the Filecoin node and run the go-filecoin daemon, you can create a miner. By default, Filecoin nodes are not set up to mine. (See [Getting Started](Getting-Started) for how to initialize a Filecoin node).

1. Export the default wallet address that will own the miner into a shell variable:
    ```shell
    export MINER_OWNER_ADDR=`go-filecoin wallet addrs ls`
    ```
1. Create a miner that pledges 10 GB of storage and 100 FIL as collateral. When successful, it returns the miner address of the newly created miner: 
    ```shell
    go-filecoin miner create 10 100 --from=${MINER_OWNER_ADDR} --price=0 --limit=300    # this may take a minute
    ```
1. After running `miner create`, there will be a lag of about 30 seconds as the block gets mined. Wait for the command to finish, then run:
    ```shell
    go-filecoin mining start
    ```
:star2: Congrats, you are now mining filecoin! For now, you are mining blocks that contain activity on the network. Let's take a detour to explore these blocks. (Or, to begin mining your unused storage, skip directly to [Create an ask](#create-an-ask).)

## Explore mined blocks

You can explore the Filecoin blockchain using the [Filecoin Block Explorer](http://nightly.kittyhawk.wtf:8000/), or via the command line.  For example, let's get the `blockID` of the very first block of the blockchain. This is known as the _head_.

1. Show the chain head and copy the a block ID (there may be more than one):
    ```Shell    
    go-filecoin chain head # returns JSON including the <blockID> of the chain head
    ```
1. Then, view the contents of that block with `show block`: 
    ```Shell    
    go-filecoin show block <blockID>
    ```

Many commands also support a `--enc=json` option for machine-readable output.

## Create an ask

In the Filecoin storage market, miners submit *ask orders* that provide some detail on their available storage space. Clients propose *deals* to miners for the files they want to store. Creating an _ask_ requires the following values:
1. your miner address (created earlier in this tutorial via [Start Mining](#start-mining))
1. your miner owner address (created automatically when you started the daemon)
1. the price at which you are willing to sell that much storage (in FIL/MB/month)
1. the number of blocks for which this asking price is valid
1. price option: the price to pay for each gas unit consumed mining this message (in FIL)
1. gas limit: max number of gas units to be consumed by this message

Let's submit an ask order!

1. Get the miner address, and export it into a variable:
    ```Shell
    export MINER_ADDR=`go-filecoin config mining.minerAddress | tr -d \"` 
    ```

1. Get the miner owner address, and export it into a variable:
    ```shell
    export MINER_OWNER_ADDR=`go-filecoin miner owner $MINER_ADDR`
    ```
   _Both of these values can also be found in the `fixtures/gen.json` config file._

1. Add an ask. In this example, let's say we want to ask for a price of 2.5 FIL, and let the ask be valid for 5 blocks, with gas price and limit set to a hypothetical value of zero:
    ```shell
    go-filecoin miner add-ask --from=$MINER_OWNER_ADDR $MINER_ADDR 2.5 5 --price=0 --limit=300 # output: CID of the ask
    ```
1. Once you have placed the _ask order_, you can wait for the block containing your ask to be mined (which should take around 30 seconds), and then check `client list-asks` to confirm that your ask has been added. This outputs nicely formatted JSON objects with 'price', 'size', 'owner', and 'id' (the index of the ask in the orderbook) fields:
    ```Shell
    go-filecoin client list-asks --enc=json | jq 
    ```

## Accept a deal and get paid

Clients propose storage deals to miners who have enough storage and at a price that is lower than their willingness to pay.

A few notes on the current implementation as of Dec 2018:
- Currently, miners accept all deals that are proposed to them. You don't have to take any action to accept a deal.
- Deal payments and payment channels are not yet implemented. Thus, miners are not paid and wallet balances will not change when deals are completed.

#### Connecting with storage clients
Currently, storage nodes will need to connect to your mining node explicitly before making deals. This is being fixed in #1209. In the meantime, you will need to provide the storage client (by chat or whatever else is most convenient for you) your node's multiaddress, also known as `multiaddr`. Run the following command:

```Shell
go-filecoin id
```

The output of the command is one or more `multiaddr`. The relevant `multiaddr` is the one that includes your external IP address, _not_ 127.0.0.1. For example, your multi-address could look like: `/ip4/10.4.152.237/tcp/6000/ipfs/QmQsWvXXdXY8UtX4zyL6hKyoCeG5n5v97FoQ8NBWozNW7b`.

Once you send the storage client your `multiaddr`, they can [connect to it](Getting-Started#connect-to-another-filecoin-devnet-or-peer) and propose a storage deal.

## Stop mining

If at any point you want to stop mining, you can always stop:
```Shell
go-filecoin mining stop
```
You can also remove all data associated with your Filecoin node instance:
```Shell
rm -rf ~/.filecoin
```
