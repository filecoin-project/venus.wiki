### Check your connection
First, let's confirm that you are connected to the network, and that a wallet exists:
* `go-filecoin swarm peers`

TODO: Expected output, and common errors & fixes.

### Create a bid
This step is not yet required

### Add and retrieve your own file
1. To add a file: ` go-filecoin client import <filepath>`. This returns a CID.
2. To retrieve that file: `go-filecoin client cat <cid>`, using the CID from above.