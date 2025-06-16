Resources about Tindermint organized.

- [Tindermint Paper](https://arxiv.org/pdf/1807.04938)

- [Official Tindermint repo](https://github.com/tendermint/tendermint)

This repo seems to have been more or less untouched for the past 3 years. It does contain a very in-depth spec of the tindermint white paper
[Spec](https://github.com/tendermint/tendermint/tree/main/spec). 

There seems to have been a split in development 3 years ago (https://github.com/tendermint/tendermint2).

### Cosmos forked to cometbft

who initially funded and maintained the tindermint repository forked and created cometbft. https://github.com/cometbft/cometbft. A successor 

> CometBFT is the canonical implementation of the Tendermint consensus algorithm and is a primary building block for the [Interchain Stack](https://interchain.io/). Historically, CometBFT originated as a fork of [Tendermint Core](https://github.com/tendermint/tendermint) in early 2023 (announcement [here](https://informal.systems/blog/cosmos-meet-cometbft)) and since then it diverged significantly by adopting modern features such as [PBTS](https://docs.cometbft.com/v1.0/explanation/core/proposer-based-timestamps) or [ABCI v2](https://docs.cometbft.com/v1.0/spec/abci/). CometBFT provides [optimistic responsiveness](https://informal.systems/blog/tendermint-responsiveness) guarantees.

The cometbft spec still seems up to date. [CometBft Spec](https://github.com/cometbft/cometbft/tree/main/spec)


### Gno.land fork of tindermint2

https://github.com/jaekwon Jae Kwon seems to be the founder of cosmos that forked off it

- This article clears up some on the GnoLand fork https://medium.com/coinmonks/gnoland-cosmos-founders-reboot-to-become-a-better-cosmos-4e4af42af1d7

[Tindermint2](https://github.com/tendermint/tendermint2) was the inital fork that lead development to a new project called gno.land. Not sure what they are doing, at a first glance they are using the tindermint2 repo to add go-lang esque smartcontracts on top of a chain. They seem to be trying to make a smartcontract. Unsure how they use tindermint.

https://github.com/gnolang/gno