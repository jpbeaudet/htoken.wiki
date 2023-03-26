HTokenRouter
============

`HTokenRouter` is a smart contract that allows users to swap between different HToken instances. It is built on the Ethereum blockchain using Solidity programming language and interacts with the `HTokenFactory` and `HToken` contracts.

Contract Overview
-----------------

### Variables

-   `factory`: A public variable representing the `HTokenFactory` contract.

### Constructor

-   `constructor(HTokenFactory _factory)`: Initializes the `HTokenRouter` contract with the address of the `HTokenFactory` contract.

### Functions

-   `isValidHTK(address htk) public view returns (bool)`: Checks whether the given address is a valid HToken contract.

-   `getUserBalances(address user) public view returns (uint256[] memory)`: Returns an array of HToken balances for a specific user.

-   `swapExactHTKForHTK(address fromHTK, uint256 fromAmount, address toHTK) public nonReentrant`: Swaps a specific amount of one HToken for another HToken.

### Events

-   `Swap`: An event emitted when a swap occurs, containing the user's address, the amount of input HToken, the address of the input HToken, the address of the output HToken, and the amount of output HToken.

Usage
-----

1.  Deploy the `HTokenRouter` contract, providing the `HTokenFactory` contract address as a constructor parameter.
2.  Call the `isValidHTK` function to check if a given address is a valid HToken contract.
3.  Call the `getUserBalances` function to get an array of HToken balances for a specific user.
4.  Call the `swapExactHTKForHTK` function to swap a specific amount of one HToken for another HToken, specifying the input HToken address, the amount to swap, and the output HToken address as arguments.