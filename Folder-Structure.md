To understand the folder structure, an understanding of the performed Design Science Research Iterations is required, as outlined in the following image:
![Iterations](https://github.com/the-future-of-benchmarking/proof-of-concept/blob/6950c867fed272e6d9aa9062ef72429f3a2ea934/iterations.png)
The folder structure of this repo (with explanations):
* miscellaneous files (including README.md)
* iterations
  * [01-qldb](https://github.com/the-future-of-benchmarking/proof-of-concept/tree/main/iterations/01-qldb)
  * [02-simple-example](https://github.com/the-future-of-benchmarking/dapp/tree/main) (submodule pointing to the [main branch](https://github.com/the-future-of-benchmarking/dapp/tree/main) of the `dapp` repo)
  => Includes code for the "simple" version of the smart contract and webclient with simple referring to the lack of encryption 
  * [03-homomorphic-encryption](https://github.com/the-future-of-benchmarking/proof-of-concept/tree/main/iterations/03-homomorphic-encryption)
    * [experiment](https://github.com/the-future-of-benchmarking/proof-of-concept/tree/main/iterations/03-homomorphic-encryption/experiment)
      * [advanced](https://github.com/the-future-of-benchmarking/proof-of-concept/tree/main/iterations/03-homomorphic-encryption/experiment/advanced)(contains typescript and solidity code written with the excellent truffle framework. The code (mainly `keygen.js` and `server.js` is targeted for execution via Node.js to interact with the Solidity smart contract (deployable via `npx truffle migrate`))
      * [basic](https://github.com/the-future-of-benchmarking/paillier-experiment-dapp/tree/main) (refers to a less advanced version of the same interaction testing done in the advanced folder. The code is stored in a seperate repository [paillier-experiment-dapp](https://github.com/the-future-of-benchmarking/paillier-experiment-dapp))
    * [implementation](https://github.com/the-future-of-benchmarking/dapp/tree/homomorphic-encryption) (Links to the [dapp repo/ its homomorphic-encryption branch](https://github.com/the-future-of-benchmarking/dapp/tree/homomorphic-encryption) this is an advanced version and fork of iteration-02/ the main branch)
  * [04-ipfs](https://github.com/the-future-of-benchmarking/proof-of-concept/tree/main/iterations/04-ipfs)
    * [go-ipfs-cluster-service](https://github.com/the-future-of-benchmarking/go-ipfs-cluster-service/tree/main) (custom fork of an IPFS node.js binary, allowing the execution of IPFS cluster as a subprocess in a running node.js environment [links to the [go-ipfs-cluster-service Repo](https://github.com/the-future-of-benchmarking/go-ipfs-cluster-service/tree/main)]
    * [src](https://github.com/the-future-of-benchmarking/proof-of-concept/tree/main/iterations/04-ipfs/src) (code written for a Electron.js/node.js runtime with custom async eventing and built with the usage as IPFS node in mind)
