# Blockchain Setup Guide

This guide will help you deploy and configure the blockchain functionality for the Certificate Verification System.

## Prerequisites

1. **MetaMask Wallet**
   - Install MetaMask browser extension: https://metamask.io/
   - Create a wallet and save your seed phrase securely
   - Get test ETH from Sepolia faucet: https://sepoliafaucet.com/

2. **Node.js & npm**
   - Already installed (you're using this project)

3. **Infura Account** (for blockchain RPC)
   - Sign up at https://infura.io/
   - Create a new project
   - Copy your Sepolia endpoint URL

## Step 1: Install Hardhat (Smart Contract Development)

```bash
npm install --save-dev hardhat @nomicfoundation/hardhat-toolbox dotenv
```

## Step 2: Configure Environment Variables

1. Copy `.env.example` to `.env`:
   ```bash
   copy .env.example .env
   ```

2. Edit `.env` and fill in:
   - `SEPOLIA_RPC_URL`: Your Infura Sepolia endpoint
   - `PRIVATE_KEY`: Your MetaMask wallet private key (for deployment)
   - `ETHERSCAN_API_KEY`: Your Etherscan API key (optional, for verification)

**⚠️ IMPORTANT**: Never commit `.env` file to git! It's already in `.gitignore`.

## Step 3: Deploy Smart Contract

### Option A: Deploy to Sepolia Testnet (Recommended for Testing)

```bash
npx hardhat run scripts/deploy.js --network sepolia
```

This will:
- Deploy the CertificateRegistry contract
- Output the contract address
- Verify the contract on Etherscan

### Option B: Deploy to Local Hardhat Network (For Development)

1. Start local blockchain:
   ```bash
   npx hardhat node
   ```

2. In another terminal, deploy:
   ```bash
   npx hardhat run scripts/deploy.js --network localhost
   ```

## Step 4: Update Frontend Configuration

After deployment, update `src/config/blockchain.ts`:

1. Replace `contractAddress` with your deployed contract address
2. If using Sepolia, update the RPC URL with your Infura endpoint

```typescript
export const BLOCKCHAIN_CONFIG = {
  networks: {
    sepolia: {
      chainId: '0xaa36a7',
      chainName: 'Sepolia Testnet',
      rpcUrl: 'https://sepolia.infura.io/v3/YOUR_INFURA_KEY', // ← Update this
      blockExplorer: 'https://sepolia.etherscan.io',
    },
  },
  contractAddress: '0xYOUR_DEPLOYED_CONTRACT_ADDRESS', // ← Update this
};
```

## Step 5: Authorize University Addresses

Only authorized addresses can issue certificates. To authorize a university:

1. Connect to the contract using the admin account (deployer)
2. Call `authorizeUniversity(universityAddress)`

You can do this via:
- Etherscan contract interface
- Hardhat console
- Custom admin panel (to be built)

Example using Hardhat console:
```bash
npx hardhat console --network sepolia
```

```javascript
const contract = await ethers.getContractAt("CertificateRegistry", "YOUR_CONTRACT_ADDRESS");
await contract.authorizeUniversity("0xUNIVERSITY_WALLET_ADDRESS");
```

## Step 6: Test the Application

1. Start the development server:
   ```bash
   npm run dev
   ```

2. Open http://localhost:8080

3. Connect MetaMask:
   - Make sure you're on Sepolia network
   - Click "Connect Wallet" in University Dashboard

4. Issue a certificate:
   - Fill in student details
   - Click "Issue on Blockchain"
   - Approve the transaction in MetaMask

5. Verify the certificate:
   - Go to Verify page
   - Enter the certificate ID
   - See blockchain verification results

## Troubleshooting

### "MetaMask is not installed"
- Install MetaMask browser extension
- Refresh the page

### "Not an authorized university"
- Make sure your wallet address is authorized (Step 5)
- Check you're using the correct account in MetaMask

### "Insufficient funds"
- Get test ETH from https://sepoliafaucet.com/
- Wait a few minutes for the faucet transaction to confirm

### "Wrong network"
- Switch MetaMask to Sepolia network
- Or update the app to use your local Hardhat network

### Transaction fails
- Check you have enough ETH for gas
- Verify the contract address is correct
- Check the contract is deployed on the network you're using

## Production Deployment

For production (mainnet):

1. **DO NOT use your test private key**
2. Get real ETH for gas fees
3. Deploy to Ethereum mainnet or a Layer 2 (Polygon, Arbitrum, etc.)
4. Update `blockchain.ts` with mainnet configuration
5. Implement proper access control and admin panel
6. Consider using a multisig wallet for admin functions

## Cost Estimates (Sepolia Testnet)

- Contract deployment: ~0.01 ETH (test ETH, free from faucet)
- Issue certificate: ~0.0005 ETH per certificate
- Verify certificate: FREE (read-only operation)

## Security Notes

- Never share your private key
- Use environment variables for sensitive data
- Test thoroughly on testnet before mainnet
- Consider using a hardware wallet for production
- Implement rate limiting and access controls
- Regular security audits for production use

## Next Steps

1. Build an admin panel for managing authorized universities
2. Add event listeners to show real-time certificate issuance
3. Implement certificate revocation functionality
4. Add IPFS for storing certificate PDFs
5. Create a mobile app for students
6. Implement batch certificate issuance

## Resources

- Hardhat Documentation: https://hardhat.org/docs
- Ethers.js Documentation: https://docs.ethers.org/
- Sepolia Faucet: https://sepoliafaucet.com/
- Sepolia Explorer: https://sepolia.etherscan.io/
- MetaMask Guide: https://metamask.io/faqs/
