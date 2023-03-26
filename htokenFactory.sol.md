HTokenFactory
=============

`HTokenFactory` is a smart contract that allows users to create HToken instances backed by the PAX Gold ERC20 token. It is built on the Ethereum blockchain using Solidity programming language.

Contract Overview
-----------------

### Variables

-   `paxGold`: A public variable representing the PAX Gold ERC20 token.
-   `hTokenIndexToData`: A mapping that stores HToken data by index.
-   `hTokenNameToIndex`: A mapping that stores the index of an HToken by its name.
-   `hTokenSymbolToIndex`: A mapping that stores the index of an HToken by its symbol.
-   `hTokenAddressToIndex`: A mapping that stores the index of an HToken by its address.
-   `hTokenCount`: A public variable representing the total number of HToken instances.

### Structs

-   `HTokenData`: A struct to store HToken data, including its address, name, symbol, and existence status.

### Events

-   `HTokenCreated`: An event emitted when an HToken is created, containing the HToken address, name, and symbol.

### Constructor

-   `constructor(IERC20 _paxGold)`: Initializes the `HTokenFactory` contract with the address of the PAX Gold ERC20 token.

### Functions

-   `createHToken(string memory name, string memory symbol, uint256 initialDeposit, uint256 initialSupply) public`: Creates a new HToken instance, validating the input parameters, creating the HToken, transferring the initial deposit of PAX Gold, and storing the HToken data in the mappings.

-   `getHTokenCount() public view returns (uint256)`: Returns the total count of HToken instances.

-   `getHTokenDetailsByIndex(uint256 index) public view returns (address, string memory, string memory)`: Returns the HToken address, name, and symbol by index.

-   `getHTokenIndexByAddress(address target) public view returns (uint256)`: Returns the index of an HToken by its address.

-   `getHTokenByName(string memory name) public view returns (address)`: Returns the address of an HToken by its name.

-   `getHTokenBySymbol(string memory symbol) public view returns (address)`: Returns the address of an HToken by its symbol.

Usage
-----

1.  Deploy the `HTokenFactory` contract, providing the PAX Gold ERC20 token address as a constructor parameter.
2.  Call the `createHToken` function to create a new HToken instance, specifying the name, symbol, initial deposit, and initial supply as arguments.
3.  Use the various getter functions like `getHTokenCount`, `getHTokenDetailsByIndex`, `getHTokenIndexByAddress`, `getHTokenByName`, and `getHTokenBySymbol` to retrieve information about the created HToken instances.