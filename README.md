# MyNFT.sol
Solidity NFT project: deploy ERC721 tokens and mint unique NFTs with metadata
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.0;

import "@openzeppelin/contracts/token/ERC721/extensions/ERC721URIStorage.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract MyNFT is ERC721URIStorage, Ownable {
    uint256 public tokenIdCounter;

    event NFTMinted(address indexed owner, uint256 indexed tokenId, string tokenURI);

    constructor(string memory name, string memory symbol) ERC721(name, symbol) {}

    function mintNFT(address to, string memory tokenURI) external onlyOwner returns (uint256) {
        tokenIdCounter++;
        uint256 newTokenId = tokenIdCounter;

        _mint(to, newTokenId);
        _setTokenURI(newTokenId, tokenURI);

        emit NFTMinted(to, newTokenId, tokenURI);
        return newTokenId;
    }
}
