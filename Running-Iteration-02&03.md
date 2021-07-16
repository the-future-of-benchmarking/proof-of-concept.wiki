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

### Start local "participation simulation" script

#### Iteration 02
The script that has to be used is located in [/contract/index_class.ts](https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/contract/index_class.ts)  

To run it, on ganache, leave the [truffle-config.json](https://github.com/the-future-of-benchmarking/dapp/blob/main/contract/truffle-config.js) at its defaults.

Otherwise please adjust the settings in this block: 
```
networks: {
        development: {
            host: "127.0.0.1", <== Insert the address of your node here
            port: 7545, <== Insert the RPC!! Port of your node here
            network_id: 5777, <== Insert network id here
            gas: 4698712, <== Use the default values of the network or remove the attribute
            gasPrice: 25000000000, <== Use the default values of the network or remove the attribute
            networkCheckTimeout: 5000,
        }
      }
```

Create a contract via the web interface and copy its address.
Insert the address at [line 19](https://github.com/the-future-of-benchmarking/dapp/blob/main/contract/index_class.ts#L19) `await instance.startFromAddress("[HERE]")`

Run the script via `npx ts-node index_class.ts`. 
If all goes well, one error message ala `revert: Already participated` ath the end should be visible. This is expected.
Change to the webconsole and check if the notifications are coming in on the side. These are events triggered, when the transactions of the script are processed on the blockchain.

#### Iteration 03
The script that has to be used is located in [/contract/index.ts](https://github.com/the-future-of-benchmarking/dapp/blob/homomorphic-encryption/contract/index.ts)  

To run it, on ganache, leave the [truffle-config.json](https://github.com/the-future-of-benchmarking/dapp/blob/homomorphic-encryption/contract/truffle-config.js) at its defaults.

Otherwise please adjust the settings in this block: 
```
networks: {
        development: {
            host: "127.0.0.1", <== Insert the address of your node here
            port: 7545, <== Insert the RPC!! Port of your node here
            network_id: 5777, <== Insert network id here
            gas: 4698712, <== Use the default values of the network or remove the attribute
            gasPrice: 25000000000, <== Use the default values of the network or remove the attribute
            networkCheckTimeout: 5000,
        }
      }
```

Create a contract via the web interface and copy its address.
Insert the address at [line 27](https://github.com/the-future-of-benchmarking/dapp/blob/homomorphic-encryption/contract/index.ts#L27) and [line 42](https://github.com/the-future-of-benchmarking/dapp/blob/homomorphic-encryption/contract/index.ts#L42) `const instance = new BenchmarkClient(web3, "[HERE]", account)`

Run the script via `npx ts-node index.ts`. 
Change to the webconsole and check if the notifications are coming in on the side. These are events triggered, when the transactions of the script are processed on the blockchain.

## Hosted app
Iteration 2 is hosted at [https://the-future-of-benchmarking.github.io/hosted-iteration-02/](https://the-future-of-benchmarking.github.io/hosted-iteration-02/). 
Iteration 3 is hosted at [https://the-future-of-benchmarking.github.io/hosted-iteration-03/](https://the-future-of-benchmarking.github.io/hosted-iteration-03/). 
Using a local blockchain hosted via Ganache is not possible, as Ganache runs on http and not https. 
Thus this version is not tested by the developer. 
Please use at your own risk.