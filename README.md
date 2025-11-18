Build a simplified NFT Minting and Display dApp using Solidity, Hardhat, and React with Ethers.js. 

Requirements:

1. Smart Contract (Solidity)
   - Use ERC721 standard from OpenZeppelin.
   - Allow users to mint NFTs with metadata: image URL, title, description.
   - Assign unique token IDs.
   - Emit a Minted event when an NFT is minted.
   - Include a function to retrieve all NFTs owned by a wallet.

2. Hardhat Setup
   - Include a Hardhat project with compilation scripts.
   - Write unit tests using Mocha/Chai for minting and ownership.
   - Include deployment scripts to deploy contracts to Polygon Mumbai or Ethereum Sepolia testnet.

3. Frontend (React + Ethers.js)
   - Mint Page: Form to upload NFT metadata and a Mint button.
   - My NFTs Page: Display all NFTs owned by the connected MetaMask wallet with image, title, and token ID.
   - Integrate MetaMask for wallet connection and transaction signing.
   - Display transaction status (pending, success, error).

4. Optional Enhancements:
   - IPFS integration for storing NFT images.
   - Event listener to update frontend when new NFTs are minted.

5. Deployment:
   - Instructions to deploy smart contract on testnet.
   - Verify contract on Etherscan.
   - Optionally host frontend on Netlify or Vercel.

Deliverables:
- Solidity smart contract file(s)
- Hardhat project with tests and deployment scripts
- React frontend code
- README with deployment instructions and how to run locally
