# eth14
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract Marketplace {
    struct Item {
        address seller;
        uint256 price;
        bool sold;
    }

    uint256 public itemCount;
    mapping(uint256 => Item) public items;

    function listItem(uint256 _price) public {
        require(_price > 0, "Price must be greater than zero");
        itemCount++;
        items[itemCount] = Item(msg.sender, _price, false);
    }

    function buyItem(uint256 _id) public payable {
        Item storage item = items[_id];
