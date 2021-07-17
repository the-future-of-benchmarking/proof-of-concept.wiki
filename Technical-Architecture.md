# Architecture
The following (German) diagram explains the interactions of the main components:  
<p align="center">
<img src="https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/client/src/components/Architektur.png" align="center" width="600" >
</p> 
In the setup of Iteration 02 & 03 IndexedDB is used to cache important information locally, to avoid costly calls to the smart contract.
React is used as a webframework, as it was more flexible for this usecase than for instance Angular.
As Metamask is the most popular web3 extension at the moment, it was used due to its extensive documentation and integration abilities.
The smart contract is built with Solidity and depends in iteration 02 on the [prb-math library by hifi-finance](https://github.com/hifi-finance/prb-math). 
Truffle was used as a complementary tool to allow rapid iteration on the "TypeScript client" and the smart contracts.
After the contracts were stabilised and integrated into the client, it was of lesser importance and serves as the compilation tool now.

It is important to note, that this projects rapid iteration was only made possible by the work of the Truffle team, which developed both the framework and Ganache for testing.

## Iteration 02-UML 
The following UML diagram, which was generated with [https://github.com/naddison36/sol2uml](https://github.com/naddison36/sol2uml) shows the interface of iteration 02's smart contract:  
![Contract SVG](https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/contract/uml.svg)

The `external functions`, namely `unsignedMul` and `unsignedDiv` stem from the usage of the excellent [prb-math library by hifi-finance](https://github.com/hifi-finance/prb-math) and our [custom fork](https://github.com/the-future-of-benchmarking/prb-math), which exposes some of its JavaScript/Typescript utilities.

The calculation of ratings is performed via the smart contract in this iteration (calculating with percentages proved trickier than originally estimated).
The following scheme shows the calculation logic:  
<p align="center">
<img src="https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/client/src/components/participate/scale.jpeg" align="center" width="500" >
</p> 

## Iteration 03-UML 
This UML diagram, was generated with [https://github.com/naddison36/sol2uml](https://github.com/naddison36/sol2uml) for iteration 03's contract as well:    
![Iteration 3 UML](https://github.com/the-future-of-benchmarking/dapp/blob/e5b23013ee525122e9ba04aea1916c2e9465b358/contract/uml.svg)

The calculation of ratings is performed in the client at this iteration. 
This scheme describes the used logic (luckily, as Solidity is pretty similar to JavaScript, the logic itself could be recycled):  
<p align="center">
<img src="https://github.com/the-future-of-benchmarking/dapp/blob/e5b23013ee525122e9ba04aea1916c2e9465b358/client/src/components/participate/scale.jpeg" align="center" width="500" >
</p> 

## Important Client Libraries
Important dependencies of the Client are:
* final-form ^4.20.2, react-final-form ^6.5.3 (for form validation)
* localforage ^1.9.0 (provides a unified storage interface for the browser)
* luxon ^1.27.0 (allows the better handling of dates for storage expiration)
* primeflex ^2.0.0, primeicons ^4.1.0, primereact ^6.4.1v (Design framework used to rapidly iterate on the frontend without spending countless hours on designing)
* react 16.11.0 (frontend rendering library by Facebook, allows to handle complex state updates)
* react-router ^5.2.0 (used for multi page routing)
* web3 1.2.2 (client library for metamask, allows communication with Ethereum)

Without these excellent libraries, the artifact would not be possible.

  

