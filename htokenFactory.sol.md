HTokenFactory
=============

`HTokenFactory` is a factory contract that allows users to create new instances of the `HToken` contract, each representing a gold-backed token. Users can create new HToken instances by providing a name and a symbol, as well as depositing a minimum amount of PAX Gold (PAXG) tokens.

Features
--------

-   Allows users to create new instances of HToken with a unique name and symbol.
-   Stores metadata of all created HTokens.
-   Provides functions to query HTokens by index, name, or symbol.

Functions
---------

### Constructor

The constructor initializes the HTokenFactory contract with the PAX Gold (PAXG) token address, burn fee, max burn fee, and minimum deposit required to create a new HToken.

solidityCopy code

`constructor(
    IERC20 _paxGold,
    uint256 _burnFee,
    uint256 _maxBurnFee,
    uint256 _minDeposit
)`

### createHToken

The `createHToken` function allows users to create a new HToken instance by providing a unique name and symbol. Users must also deposit the minimum required amount of PAXG tokens.

solidityCopy code

`function createHToken(string memory name, string memory symbol) public`

### getHTokenCount

The `getHTokenCount` function returns the total number of HToken instances created by the factory.

solidityCopy code

`function getHTokenCount() public view returns (uint256)`

### getHTokenAtIndex

The `getHTokenAtIndex` function returns the address of the HToken instance at the specified index.

solidityCopy code

`function getHTokenAtIndex(uint256 index) public view returns (address)`

### getHTokenNameAtIndex

The `getHTokenNameAtIndex` function returns the name of the HToken instance at the specified index.

solidityCopy code

`function getHTokenNameAtIndex(uint256 index) public view returns (string memory)`

### getHTokenSymbolAtIndex

The `getHTokenSymbolAtIndex` function returns the symbol of the HToken instance at the specified index.

solidityCopy code

`function getHTokenSymbolAtIndex(uint256 index) public view returns (string memory)`

### getHTokenByName

The `getHTokenByName` function returns the address of the HToken instance with the specified name.

solidityCopy code

`function getHTokenByName(string memory name) public view returns (address)`

### getHTokenBySymbol

The `getHTokenBySymbol` function returns the address of the HToken instance with the specified symbol.

solidityCopy code

`function getHTokenBySymbol(string memory symbol) public view returns (address)`

Events
------

### HTokenCreated

Emitted when a new HToken instance is created.

solidityCopy code

`event HTokenCreated(address hTokenAddress, string name, string symbol)`

Prerequisites
-------------

-   The `HToken` contract representing a gold-backed token.

Dependencies
------------

-   `HToken`: The gold-backed token contract.
-   `IERC20`: Interface for the PAX Gold (PAXG) token.