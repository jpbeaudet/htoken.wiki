Mint HTK Web3.js Example
========================

This example shows how to mint a new HTK (HRC20 token) using Web3.js library. The example assumes that you have a deployed HTK factory contract and at least one HTK contract deployed.

Requirements
------------

-   Web3.js library (version 1.0 or higher)
-   `hTokenFactoryABI.json` and `hTokenABI.json` ABI files
-   Access to a deployed HTK factory and at least one HTK contract
-   A Web3 provider (e.g. MetaMask, Infura, etc.)

Getting Started
---------------

1.  Import the required dependencies:

    jsCopy code

    `import Web3 from 'web3';
    import hTokenFactoryABI from './abi/hTokenFactoryABI.json';
    import hTokenABI from './abi/hTokenABI.json';`

2.  Initialize the Web3 provider:

    jsCopy code

    `let web3 = window.web3;
    if (typeof web3 !== 'undefined') {
      web3 = new Web3(web3.currentProvider);
    } else {
      web3 = new Web3(new Web3.providers.HttpProvider("http://localhost:8545"));
    }`

3.  Initialize the HTK factory contract:

    jsCopy code

    `const hTokenFactoryAddress = "0x123..."; // Enter the address of your deployed HTK factory
    const hTokenFactory = new web3.eth.Contract(hTokenFactoryABI, hTokenFactoryAddress);`

4.  Get a list of existing HTK tokens and add them as options to a select element:

    jsCopy code

    `const select = document.getElementById("mint-HTKSelect");
    hTokenFactory.methods.getHTokenCount().call().then(count => {
      for (let i = 0; i < count; i++) {
        hTokenFactory.methods.getHTokenAtIndex(i).call().then(address => {
          const hToken = new web3.eth.Contract(hTokenABI, address);
          hToken.methods.symbol().call().then(symbol => {
            const option = document.createElement("option");
            option.value = address;
            option.text = `${symbol} (${address})`;
            select.add(option);
          });
        });
      }
    });`

5.  Handle the form submission to mint HTK:

    jsCopy code

    `const form = document.getElementById("mintHTKForm");
    form.addEventListener("submit", event => {
      event.preventDefault();
      const address = select.value;
      const amount = event.target.elements.amount.value;

      const hToken = new web3.eth.Contract(hTokenABI, address);

      web3.eth.getAccounts((error, accounts) => {
        if (error) {
          console.error(error);
        } else {
          const account = accounts[0];

          hToken.methods.mint(web3.utils.toWei(amount)).send({from: account})
            .on("transactionHash", hash => {
              const resultDiv = document.getElementById("result");
              resultDiv.innerHTML = `Transaction Hash: <a href="https://etherscan.io/tx/${hash}" target="_blank">${hash}</a>`;
            })
            .on("confirmation", (confirmationNumber, receipt) => {
              const resultDiv = document.getElementById("result");
              resultDiv.innerHTML += `<br>Transaction confirmed in block ${receipt.blockNumber}`;
            })
            .on("error", error => {
              console.error(error);
              const resultDiv = document.getElementById("result");
              resultDiv.innerHTML = `Error: ${error.message}`;
            });
        }
      });
    });`

Usage
-----

To use this code, you will need to replace the following values with your own:

1.  `hTokenFactoryAddress`: This is the address of the deployed HTokenFactory contract that you want to interact with. You will need to replace the placeholder value `"0x123..."` with your own contract address.

2.  `mint-HTKSelect`: This is the ID of the select element in the HTML form that lists all the existing HTK tokens. You should update this ID in the JavaScript code to match the ID of your select element.

3.  `mintHTKForm`: This is the ID of the HTML form that handles the minting of HTK tokens. You should update this ID in the JavaScript code to match the ID of your form.

Once you have updated the values above, you can run the script by including it in your HTML file with a script tag, like so:

htmlCopy code

`<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Mint HTK Example</title>
</head>
<body>
  <form id="mintHTKForm">
    <label for="mint-HTKSelect">Select an existing HTK token:</label>
    <select id="mint-HTKSelect"></select>
    <br>
    <label for="amount">Enter the amount of HTK tokens to mint:</label>
    <input type="text" id="amount" name="amount">
    <br>
    <input type="submit" value="Mint HTK">
  </form>
  <div id="result"></div>

  <script src="web3.min.js"></script>
  <script src="abi/hTokenFactoryABI.json"></script>
  <script src="abi/hTokenABI.json"></script>
  <script src="mintHTK.js"></script>
</body>
</html>`

When the user submits the form, the `mintHTK.js` script will:

1.  Get the selected HTK token address and the amount of HTK tokens to mint from the form.
2.  Initialize a contract instance for the selected HTK token.
3.  Get the current user account.
4.  Call the `mint` function on the selected HTK token contract with the specified amount.
5.  Display the transaction hash and confirmation information on the page.