HToken Swap Web3 Example
This is a Web3 example for swapping one HToken for another using the HTokenRouter contract.

Usage
Replace factoryAbi with the ABI of your HTokenFactory contract.
Replace factoryAddress with the address of your HTokenFactory contract.
Replace routerAbi with the ABI of your HTokenRouter contract.
Replace routerAddress with the address of your HTokenRouter contract.
How It Works
The code connects to the user's Web3 provider and initializes the HTokenFactory and HTokenRouter contracts.

It then gets a list of all existing HTK tokens and adds them as options to two select elements, one for the "from" token and one for the "to" token.

When the user submits the swap form, the code retrieves the selected "from" and "to" tokens, as well as the amount of the "from" token to swap.

It then calls the swapExactHTKForHTK function on the HTokenRouter contract with the specified parameters.

If the transaction is successful, the code displays a confirmation message with the transaction hash and gas used. If the transaction fails, the code displays an error message with the error message provided by the Web3 provider.