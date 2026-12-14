# CAT Bridge

The warp.green cross-chain messaging protocol can carry messages for any app, but the current validators only sign messages created by the two bridge apps we provided at launch (see the [spend policy](../../validators/deployment.md#spend-policy)). One of them is called the CAT Bridge. This app allows XCH (native currency of the Chia blockchain) and CATs (tokens on the Chia blockchain following the official token standard) to be wrapped into ERC-20 tokens on EVM chains (Ethereum/Base) . The WrappedCAT contract can be found [here](https://github.com/warpdotgreen/cli/blob/master/contracts/WrappedCAT.sol), and puzzles can be found [here](https://github.com/warpdotgreen/cli/tree/master/puzzles/wrapped\_cats).

Instead of a contract or singleton owning funds, CATs that have been wrapped are locked in a special puzzle to form a vault coin. The vault coin can only be spent by an unlocker puzzle, which only runs when the equivalent ERC-20 token is burned.
