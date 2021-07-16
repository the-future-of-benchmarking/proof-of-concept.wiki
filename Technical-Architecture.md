# Architecture
The following (German) diagram explains the interactions of the main components:  
![architecture](https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/client/src/components/Architektur.png)
## Iteration 02-UML 
![Contract SVG](https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/contract/uml.svg)

The `external functions`, namely `unsignedMul` and `unsignedDiv` stem from the usage of the excellent [prb-math library by hifi-finance](https://github.com/hifi-finance/prb-math) and our [custom fork](https://github.com/the-future-of-benchmarking/prb-math), which exposes some of its JavaScript/Typescript utilities.

The calculation of ratings is performed via the smart contract in this iteration (calculating with percentages proved trickier than originally estimated).
The following scheme shows the calculation logic:  
![Scheme Iteration 02](https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/client/src/components/participate/scale.jpeg)

## Iteration 03-UML 
![Iteration 3 UML](https://github.com/the-future-of-benchmarking/dapp/blob/e5b23013ee525122e9ba04aea1916c2e9465b358/contract/uml.svg)

The calculation of ratings is performed in the client at this iteration. 
This scheme describes the used logic (luckily, as Solidity is pretty similar to JavaScript, the logic itself could be recycled):  
![scale](https://github.com/the-future-of-benchmarking/dapp/blob/e5b23013ee525122e9ba04aea1916c2e9465b358/client/src/components/participate/scale.jpeg)

