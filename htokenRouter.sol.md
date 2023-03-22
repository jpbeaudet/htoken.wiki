HTokenRouter
============

`HTokenRouter` is a contract that enables users to swap one HToken for another. This contract interacts with the `HTokenFactory` contract to verify that the provided HToken addresses are valid.

Features
--------

-   Verifies if a given HToken is valid.
-   Swaps one HToken for another HToken.

Functions
---------

### Constructor

The constructor initializes the HTokenRouter contract with the HTokenFactory contract address.

solidityCopy code

`constructor(HTokenFactory _factory)`

### isValidHTK

The `isValidHTK` function checks if the given HToken address is valid by comparing it with the HToken address stored in the factory contract.

solidityCopy code

`function isValidHTK(address htk) public view returns (bool)`

### swapExactHTKForHTK

The `swapExactHTKForHTK` function allows users to swap one HToken for another by specifying the HToken addresses and the amount to swap. The function ensures that both HToken addresses are valid and that the user has enough balance of the `fromHTK` token.

solidityCopy code

`function swapExactHTKForHTK(
    address fromHTK,
    uint256 fromAmount,
    address toHTK
) public`

Events
------

### Swap

Emitted when a successful swap between two HTokens occurs.

solidityCopy code

`event Swap(
    address indexed user,
    uint256 amount,
    address indexed fromHTK,
    address indexed toHTK,
    uint256 toAmount
)`

Prerequisites
-------------

-   The `HToken` contract representing a gold-backed token.
-   The `HTokenFactory` contract for creating and managing HToken instances.

Dependencies
------------

-   `HToken`: The gold-backed token contract.
-   `HTokenFactory`: The contract for creating and managing HToken instances.