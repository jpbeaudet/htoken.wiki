walletConnect.js
================

This code demonstrates how to connect to a wallet using the WalletConnect protocol.

Usage
-----

1.  Include the `walletConnect.js` file in your HTML file.
2.  Replace `your-infura-id` with your Infura project ID in the `providerOptions` object.
3.  Add an HTML element with the ID `connect-wallet-button` for the button that will trigger the wallet connection.
4.  Add an HTML element with the ID `connected-wallet-address` to display the connected wallet address.
5.  Add your own code to handle the connected wallet address.

Example
-------

htmlCopy code

`<!DOCTYPE html>
<html>
  <head>
    <title>WalletConnect Example</title>
  </head>
  <body>
    <button id="connect-wallet-button">Connect Wallet</button>
    <div id="connected-wallet-address"></div>

    <script src="walletConnect.js"></script>
  </body>
</html>`

javascriptCopy code

`document.getElementById("connect-wallet-button").addEventListener("click", () => {
  connectWallet();
});

const providerOptions = {
  walletconnect: {
    package: WalletConnectProvider,
    options: {
      rpc: {
        1: 'https://mainnet.infura.io/v3/your-infura-id',
        4: 'https://rinkeby.infura.io/v3/your-infura-id'
      }
    }
  }
};

const web3Modal = new Web3Modal({
  network: "mainnet", // optional
  cacheProvider: true, // optional
  providerOptions // required
});

const connectWalletButton = document.getElementById("connect-wallet-button");
const connectedWalletAddress = document.getElementById("connected-wallet-address");

connectWalletButton.addEventListener("click", async () => {
  const provider = await web3Modal.connect();
  const web3 = new Web3(provider);
  const accounts = await web3.eth.getAccounts();

  if (accounts.length > 0) {
    connectedWalletAddress.innerText = accounts[0];
    // Add code to handle connected wallet address
  }
});`

This example code will display a button to connect to a wallet using WalletConnect. When the user clicks on the button, it will open a modal to connect to a wallet. After the user connects to a wallet, the code will display the connected wallet address in the `connected-wallet-address` element. You can add your own code to handle the connected wallet address.