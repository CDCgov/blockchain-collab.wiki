Below is a list of suggested technologies to have installed on your local environment.

- [ ] Install [NodeJS](https://nodejs.org/en/): Node is used for a lot of the tools that will be needed for testing ethereum development locally.
- [ ] Install [Docker](https://www.docker.com/): Much of the tech we'll be using such as Ethereum, IPFS, etc. release official Docker images that make it easier to run locally.
- [ ] Install [TestRPC](https://github.com/ethereumjs/testrpc): This tool is very useful for setting up an in-memory blockchain for Ethereum.
- [ ] Install [Truffle](http://truffleframework.com/): This framework is used to easily create smart contract projects, handle migrations/deployments, testing and many other useful features.

Below are some recommended Docker images to start with.

- [ ] Running a private [IPFS](https://ipfs.io/) Cluster
      `docker pull ipfs/ipfs-cluster`
- [ ] [Ethereum Go Client](https://geth.ethereum.org/) the official golang implementation of the Ethereum protocol: `docker pull ethereum/client-go`