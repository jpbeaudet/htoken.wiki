HToken
======

`HToken` is an ERC20-compatible token contract representing a gold-backed token. Each HToken is backed by a certain amount of PAX Gold (PAXG) tokens. Users can mint new HToken by depositing PAXG and burn their HToken to retrieve PAXG. The contract also incorporates a small burn fee on each token transfer, which reduces the total supply and increases the value of the remaining tokens.

Features
--------

-   Users can mint HToken by depositing PAXG.
-   Users can burn HToken to retrieve the underlying PAXG.
-   A small burn fee is charged on each transfer of HToken.

Functions
---------

### Constructor

The constructor initializes the HToken contract with the PAX Gold (PAXG) token address and token metadata (name and symbol).

solidityCopy code

`constructor(
    IERC20 _paxGold,
    string memory _name,
    string memory _symbol
)`

### Mint

The `mint` function allows users to mint new HToken by depositing PAXG. The number of HToken minted is determined by the value of PAXG deposited.

solidityCopy code

`function mint(uint256 _value) public`

### Burn

The `burn` function allows users to burn their HToken in exchange for the underlying PAXG. The amount of PAXG retrieved depends on the number of HToken burned.

solidityCopy code

`function burn(uint256 _value) public`

### Transfer

The `transfer` function, which is an override of the OpenZeppelin ERC20 `transfer` function, allows users to transfer HToken to another address. A small burn fee is charged on each transfer, reducing the total supply and increasing the value of the remaining tokens.

solidityCopy code

`function transfer(address recipient, uint256 amount) public override returns (bool)`

Events
------

### HTokenMinted

Emitted when a new HToken is minted.

solidityCopy code

`event HTokenMinted(address indexed tokenAddress, string name, string symbol, address indexed account, uint256 value)`

### HTokenBurned

Emitted when an HToken is burned.

solidityCopy code

`event HTokenBurned(address indexed tokenAddress, string name, string symbol, address indexed account, uint256 value)`

Prerequisites
-------------

-   [OpenZeppelin Contracts](https://github.com/OpenZeppelin/openzeppelin-contracts) for the base ERC20 implementation and utility functions.

Dependencies
------------

-   `IERC20`: Interface for the PAX Gold (PAXG) token.
-   `ERC20`: Base ERC20 implementation from OpenZeppelin.
-   `SafeERC20`: Wrapper around the ERC20 token operations that throw on failure.
-   `SafeMath`: Library for safe mathematical operations.