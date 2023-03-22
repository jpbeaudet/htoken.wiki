exploreHTK.js
=============

This is an example JavaScript script that uses the `Web3` library to explore the details of HTK tokens deployed using the `hTokenFactory` contract.

Requirements
------------

-   `Web3` library (imported as a module or from a CDN).
-   A deployed instance of the `hTokenFactory` contract, and its ABI.

Usage
-----

1.  Replace the `contractAddress` and `abi` variables with the actual address and ABI of the `hTokenFactory` contract.
2.  Include the script in an HTML page or run it in a browser's console.
3.  The script will retrieve and display the details of each deployed HTK token, including its name, symbol, address, total supply, and balance.

Implementation Details
----------------------

The script uses the `Web3` library to interact with the `hTokenFactory` contract and retrieve the address of each deployed HTK token. For each HTK token, the script creates a new `Contract` instance and uses it to retrieve its name, symbol, total supply, and balance.

The details of each HTK token are then displayed on the page using HTML, using the `displayHTokenData` function.