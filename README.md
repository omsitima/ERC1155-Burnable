# ERC1155-Burnable
ERC1155 Burnable
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC1155/extensions/ERC1155Burnable.sol";

contract Burn1155 is ERC1155Burnable {
    constructor() ERC1155("ipfs://example/") {}

    function mint(uint256 id, uint256 amount) public {
        _mint(msg.sender, id, amount, "");
    }
}
