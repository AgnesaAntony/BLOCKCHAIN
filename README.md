# Certify - Blockchain Certificate Verification System

A decentralized application (dApp) for issuing and verifying academic certificates on the blockchain. Built with React, TypeScript, and Ethereum smart contracts.

## 🚀 Features

- **Blockchain-Powered**: Certificates stored immutably on Ethereum blockchain
- **Tamper-Proof**: Once issued, certificates cannot be altered or forged
- **Instant Verification**: Anyone can verify certificate authenticity in seconds
- **MetaMask Integration**: Secure wallet connection for universities
- **Role-Based Access**: Separate interfaces for Universities, Students, and Verifiers
- **Modern UI**: Built with React, TypeScript, Tailwind CSS, and shadcn/ui

## 📋 Prerequisites

- Node.js 18+ and npm
- MetaMask browser extension
- Test ETH from Sepolia faucet (for testnet)

## 🛠️ Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd sweet-memories-keeper
```

2. Install dependencies:
```bash
npm install
```

3. Install Hardhat for smart contract deployment:
```bash
npm install --save-dev hardhat @nomicfoundation/hardhat-toolbox dotenv
```

4. Initialize Hardhat:
```bash
npx hardhat init
# Select "Create an empty hardhat.config.js"
```

## 🔧 Configuration

### 1. Set up environment variables

```bash
copy .env.example .env
```

Edit `.env` and add:
- Your Infura/Alchemy Sepolia RPC URL
- Your wallet private key (for deployment)
- Your Etherscan API key (optional)

### 2. Deploy Smart Contract

**For Sepolia Testnet:**
```bash
npx hardhat run scripts/deploy.js --network sepolia
```

**For Local Development:**
```bash
# Terminal 1: Start local blockchain
npx hardhat node

# Terminal 2: Deploy contract
npx hardhat run scripts/deploy.js --network localhost
```

### 3. Update Frontend Configuration

After deployment, update `src/config/blockchain.ts`:
- Replace `contractAddress` with your deployed contract address
- Update RPC URL if needed

## 🚀 Running the Application

```bash
npm run dev
```

Open http://localhost:8080

## 📖 Usage Guide

### For Universities

1. **Connect Wallet**
   - Click "Connect Wallet" in University Dashboard
   - Approve MetaMask connection
   - Ensure you're on the correct network (Sepolia)

2. **Issue Certificate**
   - Click "Issue Certificate"
   - Fill in student details
   - Click "Issue on Blockchain"
   - Approve transaction in MetaMask
   - Wait for confirmation

3. **Authorization Required**
   - Only authorized university addresses can issue certificates
   - Contact admin to authorize your wallet address

### For Students

1. **View Certificates**
   - Login as student
   - View all your certificates
   - Download or share certificate details

### For Verifiers

1. **Verify Certificate**
   - Go to Verify page
   - Enter certificate ID
   - Click "Verify"
   - See blockchain verification results instantly

## 🏗️ Project Structure

```
├── contracts/              # Solidity smart contracts
│   └── CertificateRegistry.sol
├── scripts/               # Deployment scripts
│   └── deploy.js
├── src/
│   ├── components/        # React components
│   ├── config/           # Blockchain configuration
│   ├── contexts/         # React contexts (Blockchain state)
│   ├── lib/              # Blockchain service layer
│   ├── pages/            # Page components
│   └── hooks/            # Custom React hooks
├── hardhat.config.js     # Hardhat configuration
└── BLOCKCHAIN_SETUP.md   # Detailed setup guide
```

## 🔐 Smart Contract

The `CertificateRegistry` contract provides:

- **issueCertificate**: Issue new certificates (authorized universities only)
- **verifyCertificate**: Verify certificate authenticity (public, read-only)
- **authorizeUniversity**: Authorize university addresses (admin only)
- **revokeUniversity**: Revoke university authorization (admin only)

## 🧪 Testing

```bash
# Run frontend tests
npm test

# Run smart contract tests (create test files first)
npx hardhat test
```

## 📝 Environment Variables

```env
SEPOLIA_RPC_URL=https://sepolia.infura.io/v3/YOUR_PROJECT_ID
PRIVATE_KEY=your_wallet_private_key
ETHERSCAN_API_KEY=your_etherscan_api_key
```

## 🔒 Security Notes

- Never commit `.env` file
- Never share your private key
- Test on testnet before mainnet
- Use hardware wallet for production
- Regular security audits recommended

## 💰 Cost Estimates (Sepolia Testnet)

- Contract deployment: ~0.01 ETH (test ETH, free)
- Issue certificate: ~0.0005 ETH per certificate
- Verify certificate: FREE (read-only)

## 🐛 Troubleshooting

### MetaMask not detected
- Install MetaMask extension
- Refresh the page

### Transaction fails
- Check you have enough ETH for gas
- Verify contract address is correct
- Ensure you're on the correct network

### Not authorized to issue
- Your wallet must be authorized by admin
- Use the admin account to authorize your address

## 🚀 Deployment to Production

1. Deploy contract to mainnet or Layer 2
2. Update `blockchain.ts` with mainnet config
3. Build frontend: `npm run build`
4. Deploy to hosting (Vercel, Netlify, etc.)
5. Set up proper access control
6. Implement admin panel

## 📚 Resources

- [Hardhat Documentation](https://hardhat.org/docs)
- [Ethers.js Documentation](https://docs.ethers.org/)
- [Sepolia Faucet](https://sepoliafaucet.com/)
- [MetaMask Guide](https://metamask.io/faqs/)

## 🤝 Contributing

1. Fork the repository
2. Create feature branch
3. Commit changes
4. Push to branch
5. Open pull request

## 📄 License

MIT License

## 👥 Authors

Your Name / Team

## 🙏 Acknowledgments

- shadcn/ui for components
- Hardhat for development tools
- OpenZeppelin for smart contract patterns
