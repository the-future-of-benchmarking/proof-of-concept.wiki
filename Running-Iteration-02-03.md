## Using/Hosting the app (developer mode)

### Dependencies:
Blockchain/Ethereum:
- Ganache (Emulates an Ethereum Blockchain and provides 10 Accounts for usage) https://www.trufflesuite.com/ganache
- Metamask Browser extension (provides underlying primitives for connecting to Ethereum/Ganache either via Infura or locally) https://chrome.google.com/webstore/detail/metamask/nkbihfbeogaeaoehlefnkodbefgpgknn?hl=de

Webclient:
- either Chrome or any Chromium related browser (i.e. Chromium Edge) [it might work on Firefox as well, although not tested]
- Node.js > v12

### Procedures:
#### Compiling the contract (in case something has changed)
Run `npm install` and then `npx truffle compile` in the `contract` directory.
In case you are running windows copy the contracts like this: `cp -r build/contracts ../client/src`
For running on bash compatible OS'es (i.E. Mac or Linux-derivatives) use the `./compile-contracts.sh` script in the `contracts` folder

### Start Ganache 
![Start Ganache](https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/images/start-ganache.png)
Use the `Quickstart Ethereum` option (this should suffice for development purposes)

### Setup Metamask
![Custom RPC](https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/images/custom-rpc.png)

| Attribut     | Wert                  |
|--------------|-----------------------|
| Network Name | Ganache               |
| New RPC URL  | http://127.0.0.1:7545 |
| Chain ID     | 1337                  |


![Ganache Final Setup](https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/images/final-setup-ganache.png)

### Key import from Ganache
![Ganache Import Key](https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/images/import-key-ganache.png)

![Ganache Priv Key](https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/images/priv-key-ganache.png)

![Account Options Metamask](https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/images/account-options-metamask.png)

![Import Metamask](https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/images/import-metamask.png)

![Finished Metamask](https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/images/finished-metamask.png)

### Start Web Frontend
Run `npm run start`