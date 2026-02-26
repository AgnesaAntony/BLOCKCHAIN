# Quick Start Guide - Certify

Get your blockchain certificate verification system running in 10 minutes!

## Option 1: Quick Demo (No Blockchain Setup)

The app will run with UI only. You can see the interface but blockchain features won't work until you deploy the contract.

```bash
npm run dev
```

Open http://localhost:8080 and explore the UI.

## Option 2: Full Blockchain Setup (Recommended)

### Step 1: Install MetaMask
1. Install MetaMask: https://metamask.io/
2. Create a wallet
3. Switch to Sepolia Test Network
4. Get test ETH: https://sepoliafaucet.com/

### Step 2: Install Hardhat
```bash
npm install --save-dev hardhat @nomicfoundation/hardhat-toolbox dotenv
```

### Step 3: Configure Environment
```bash
copy .env.example .env
```

Edit `.env`:
```env
SEPOLIA_RPC_URL=https://sepolia.infura.io/v3/YOUR_INFURA_KEY
PRIVATE_KEY=your_metamask_private_key
```

**Get Infura Key:**
1. Sign up at https://infura.io/
2. Create new project
3. Copy Sepolia endpoint URL

**Get Private Key:**
1. Open MetaMask
2. Click account menu → Account Details → Export Private Key
3. Enter password and copy key
4. ⚠️ NEVER share this key!

### Step 4: Deploy Contract
```bash
npx hardhat run scripts/deploy.js --network sepolia
```

Copy the contract address from output.

### Step 5: Update Frontend
Edit `src/config/blockchain.ts`:
```typescript
contractAddress: '0xYOUR_CONTRACT_ADDRESS_HERE',
```

### Step 6: Authorize Your Wallet

Your deployer wallet is automatically authorized. To authorize additional universities:

```bash
npx hardhat console --network sepolia
```

```javascript
const contract = await ethers.getContractAt("CertificateRegistry", "YOUR_CONTRACT_ADDRESS");
await contract.authorizeUniversity("0xUNIVERSITY_WALLET_ADDRESS");
```

### Step 7: Run the App
```bash
npm run dev
```

### Step 8: Test It Out

1. **Connect Wallet**
   - Go to University Dashboard
   - Click "Connect Wallet"
   - Approve in MetaMask

2. **Issue Certificate**
   - Click "Issue Certificate"
   - Fill in details:
     - Student Name: John Doe
     - Program: B.Sc Computer Science
     - University: MIT
   - Click "Issue on Blockchain"
   - Approve transaction in MetaMask
   - Wait for confirmation
   - Copy the certificate ID

3. **Verify Certificate**
   - Go to Verify page
   - Paste certificate ID
   - Click "Verify"
   - See blockchain verification!

## Troubleshooting

### "MetaMask is not installed"
→ Install MetaMask extension and refresh page

### "Insufficient funds"
→ Get test ETH from https://sepoliafaucet.com/

### "Not an authorized university"
→ Run Step 6 to authorize your wallet

### "Wrong network"
→ Switch MetaMask to Sepolia network

### Transaction pending forever
→ Check Sepolia network status: https://sepolia.etherscan.io/

## What's Next?

- Read full documentation: `BLOCKCHAIN_SETUP.md`
- Explore smart contract: `contracts/CertificateRegistry.sol`
- Customize UI: `src/pages/`
- Add features: IPFS storage, batch issuance, etc.

## Need Help?

- Check `BLOCKCHAIN_SETUP.md` for detailed guide
- Review `README_BLOCKCHAIN.md` for architecture
- Test on local Hardhat network first (see docs)

## Production Checklist

Before going to mainnet:
- [ ] Thorough testing on testnet
- [ ] Security audit of smart contract
- [ ] Use hardware wallet for admin
- [ ] Set up monitoring and alerts
- [ ] Implement proper access control
- [ ] Create admin panel
- [ ] Set up backup and recovery
- [ ] Calculate gas costs
- [ ] Legal compliance review

Happy building! 🚀
