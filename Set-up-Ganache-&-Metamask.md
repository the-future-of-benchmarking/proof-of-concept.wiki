This tutorial assumes you are starting from scratch. 
If Ganache is already running, please start at "Key import from Ganache"

# Start Ganache 
Use the `Quickstart Ethereum` option (this should suffice for development purposes)

<p align="center">
<img src="https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/images/start-ganache.png" align="center" width="500" >
</p>



# Setup Metamask
Switch to the metamask extension. Change to the network selector by clicking at the right top dropdown of the Metamask window.
<p align="center">
<img src="https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/images/custom-rpc.png" align="center" height="300" >
</p>
Select `Custom RPC`.


To connect with Ganache, the following values are to be entered into the dialog that should open (see image below table).

| Attribut     | Wert                  |
|--------------|-----------------------|
| Network Name | Ganache               |
| New RPC URL  | http://127.0.0.1:7545 |
| Chain ID     | 1337                  |


<p align="center">
<img src="https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/images/final-setup-ganache.png" align="center" width="500" >
</p>

Click on `Save`.

# Key import from Ganache
Please switch back to Ganache.
It should display a list of accounts by now.
Select the `key` icon as displayed below.

<p align="center">
<img src="https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/images/import-key-ganache.png" align="center" width="500" >
</p>

The popup provides the private key to the selected account. Beware that this should be used for development only! Copy the value.

<p align="center">
<img src="https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/images/priv-key-ganache.png" align="center" width="500" >
</p>

Switch back to Metamask and click on the circle at the top right.

<p align="center">
<img src="https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/images/account-options-metamask.png" align="center" width="500" >
</p>

Click on `Import Account`.  
Paste the private key in the dialog as shown below:

<p align="center">
<img src="https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/images/import-metamask.png" align="center" width="500" >
</p>

After clicking on `Import` Metamask should show a balance > 0 ETH as shown below:

<p align="center">
<img src="https://github.com/the-future-of-benchmarking/dapp/blob/4554118e561097b441c09920eb34ae025762c28c/images/finished-metamask.png" align="center" width="750" >
</p>

As the last step, the account has to be connected to the webpage.
<p style="text-align: center"><img src="https://i.ibb.co/gzfx2gj/Screenshot-2021-07-17-162148.png" alt="Screenshot-2021-07-17-162148" border="0"></p>
As one can see in the above image, the current account is not connected.
Please click on `not connected`.

The following dialog should open:
<p style="text-align: center"><img src="https://i.ibb.co/QdkVy5c/Screenshot-2021-07-17-165649.png" alt="Screenshot-2021-07-17-162148" border="0"></p>
Click on connect/verbinden.

---


Congrats on completing the tutorial!
Metamask and Ganache are now synced and after a `refresh` of the webpage it is now possible to use the client.
