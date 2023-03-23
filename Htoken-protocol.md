HToken Protocol
===============

The HToken Protocol is a decentralized protocol that enables users to create and exchange wrapped tokens backed by Pax Gold (PAXG), a stablecoin that is backed by physical gold. The HToken Protocol is implemented on the Ethereum blockchain and is designed to be trustless, permissionless, and open.

Architecture
------------

The HToken Protocol consists of two main contracts: HToken and HTokenFactory.

The HToken contract is an ERC20 token that is backed by PAXG. It is responsible for minting and burning wrapped tokens and managing the reserve of PAXG that backs the tokens.

The HTokenFactory contract is responsible for creating new instances of the HToken contract. It maintains a registry of all deployed HToken contracts and provides a convenient interface for querying the details of each contract.

Usage
-----

To use the HToken Protocol, users first need to obtain PAXG, which can be purchased from various cryptocurrency exchanges. Once a user has PAXG, they can use it to create new instances of HToken contracts by calling the createHToken function on the HTokenFactory contract.

Once an HToken contract has been created, users can mint new wrapped tokens by sending PAXG to the contract's address. They can then burn wrapped tokens to retrieve their corresponding amount of PAXG.

Users can also trade one HToken for another by using the HTokenRouter contract, which is responsible for swapping one HToken for another.

Conclusion
----------

The HToken Protocol is a powerful tool that enables users to create and exchange wrapped tokens that are backed by PAXG. It provides a simple, efficient, and decentralized mechanism for accessing the benefits of gold-backed stablecoins, making it an attractive option for investors and traders alike.