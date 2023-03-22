CreateHTK
=========

This script creates an HToken by deploying a new smart contract on the blockchain.

How to use
----------

1.  Include the `createHTK.js` script in your HTML file.
2.  Add a form with two input fields: `htk-name` and `htk-symbol`.
3.  Add an ID of `create-htk-form` to the form.
4.  Add a button to the form to submit the data.
5.  When the form is submitted, the script will try to create the HToken.

### Example

htmlCopy code

`<!-- Include Web3.js -->
<script src="https://cdn.jsdelivr.net/npm/web3@1.5.2/dist/web3.min.js"></script>

<!-- Include createHTK.js -->
<script src="createHTK.js"></script>

<!-- Create the form -->
<form id="create-htk-form">
  <label for="htk-name">Name</label>
  <input type="text" name="htk-name" id="htk-name" />

  <label for="htk-symbol">Symbol</label>
  <input type="text" name="htk-symbol" id="htk-symbol" />

  <button type="submit">Create HToken</button>
</form>`

Code explanation
----------------

This script listens to the `submit` event of the `create-htk-form` form. When the form is submitted, it checks if the user is connected to a wallet. If not, it alerts the user to connect to a wallet.

Next, it retrieves the data from the `htk-name` and `htk-symbol` input fields. If either of these fields are empty, it alerts the user to fill in all the form fields.

Then, it gets the contract instance and estimates the gas cost of the transaction. Once the gas cost is estimated, it sends the transaction to create the HToken.

If the transaction is successful, it alerts the user that the HToken has been created and provides the transaction hash. If the transaction fails, it alerts the user of the error.

Dependencies
------------

-   Web3.js - The `web3` object is used to interact with the blockchain.