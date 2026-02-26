# Deployment Checklist

Use this checklist to deploy your blockchain certificate verification system.

## Pre-Deployment Setup

### 1. MetaMask Setup
- [ ] Install MetaMask browser extension
- [ ] Create wallet and save seed phrase securely
- [ ] Switch to Sepolia Test Network
- [ ] Get test ETH from https://sepoliafaucet.com/
- [ ] Verify you have at least 0.02 ETH for deployment

### 2. Infura/Alchemy Setup
- [ ] Sign up at https://infura.io/ or https://alchemy.com/
- [ ] Create new project
- [ ] Copy Sepolia RPC endpoint URL
- [ ] Save API key securely

### 3. Install Dependencies
```bash
npm install
npm install --save-dev hardhat @nomicfoundation/hardhat-toolbox dotenv
```

### 4. Environment Configuration
- [ ] Copy `.env.example` to `.env`
- [ ] Add Sepolia RPC URL to `.env`
- [ ] Add wallet private key to `.env`
- [ ] Add Etherscan API key to `.env` (optional)
- [ ] Verify `.env` is in `.gitignore`

## Smart Contract Deployment

### 5. Compile Contract
```bash
npx hardhat compile
```
- [ ] Contract compiles without errors
- [ ] Check `artifacts/` folder created

### 6. Run Tests (Optional but Recommended)
```bash
npx hardhat test
```
- [ ] All tests pass
- [ ] No errors or warnings

### 7. Deploy to Sepolia
```bash
npx hardhat run scripts/deploy.js --network sepolia
```
- [ ] Deployment successful
- [ ] Contract address received
- [ ] Transaction confirmed on Sepolia
- [ ] Copy contract address

### 8. Verify Contract on Etherscan (Optional)
- [ ] Contract auto-verified during deployment
- [ ] Or manually verify at https://sepolia.etherscan.io/
- [ ] Contract source code visible on Etherscan

## Frontend Configuration

### 9. Update Blockchain Config
Edit `src/config/blockchain.ts`:
- [ ] Replace `contractAddress` with deployed address
- [ ] Update `rpcUrl` with your Infura endpoint (if needed)
- [ ] Save file

### 10. Test Frontend Locally
```bash
npm run dev
```
- [ ] App starts without errors
- [ ] Open http://localhost:8080
- [ ] No console errors in browser

### 11. Test Wallet Connection
- [ ] Go to University Dashboard
- [ ] Click "Connect Wallet"
- [ ] MetaMask popup appears
- [ ] Approve connection
- [ ] Wallet address displayed
- [ ] No errors in console

## Authorization Setup

### 12. Authorize University Addresses
```bash
npx hardhat console --network sepolia
```

```javascript
const contract = await ethers.getContractAt("CertificateRegistry", "YOUR_CONTRACT_ADDRESS");
await contract.authorizeUniversity("0xUNIVERSITY_WALLET_ADDRESS");
```

- [ ] Admin wallet authorized (automatic)
- [ ] Additional university wallets authorized
- [ ] Transactions confirmed

## Testing

### 13. Test Certificate Issuance
- [ ] Connect wallet in University Dashboard
- [ ] Click "Issue Certificate"
- [ ] Fill in test data:
  - Student: Test Student
  - Program: Test Program
  - University: Test University
- [ ] Click "Issue on Blockchain"
- [ ] Approve transaction in MetaMask
- [ ] Wait for confirmation
- [ ] Success message appears
- [ ] Copy certificate ID

### 14. Test Certificate Verification
- [ ] Go to Verify page
- [ ] Paste certificate ID
- [ ] Click "Verify"
- [ ] Certificate details appear
- [ ] Data matches what was issued
- [ ] No errors

### 15. Test Error Scenarios
- [ ] Try issuing without wallet connected → Error shown
- [ ] Try issuing with unauthorized wallet → Transaction fails
- [ ] Try verifying non-existent certificate → "Not found" shown
- [ ] Try issuing duplicate certificate ID → Transaction fails

## Production Deployment (Frontend)

### 16. Build for Production
```bash
npm run build
```
- [ ] Build completes successfully
- [ ] `dist/` folder created
- [ ] No build errors

### 17. Deploy to Hosting
Choose one:

**Vercel:**
```bash
npm install -g vercel
vercel
```

**Netlify:**
```bash
npm install -g netlify-cli
netlify deploy
```

**GitHub Pages:**
- Push to GitHub
- Enable GitHub Pages in repo settings

- [ ] Frontend deployed
- [ ] URL accessible
- [ ] App loads correctly
- [ ] MetaMask connection works

### 18. Test Production Deployment
- [ ] Visit production URL
- [ ] Connect wallet
- [ ] Issue test certificate
- [ ] Verify test certificate
- [ ] All features working

## Security Checklist

### 19. Security Review
- [ ] `.env` file not committed to git
- [ ] Private keys not exposed in code
- [ ] Contract verified on Etherscan
- [ ] Only authorized addresses can issue
- [ ] Admin functions protected
- [ ] No hardcoded sensitive data

### 20. Documentation
- [ ] Update README with production URLs
- [ ] Document contract address
- [ ] Document authorized universities
- [ ] Create user guide
- [ ] Document admin procedures

## Monitoring & Maintenance

### 21. Set Up Monitoring
- [ ] Monitor contract on Etherscan
- [ ] Set up transaction alerts
- [ ] Monitor gas prices
- [ ] Track certificate issuance

### 22. Backup & Recovery
- [ ] Backup wallet seed phrase (offline)
- [ ] Backup private keys (encrypted)
- [ ] Document contract address
- [ ] Save deployment transaction hash
- [ ] Document authorized addresses

## Post-Deployment

### 23. User Onboarding
- [ ] Create user documentation
- [ ] Create video tutorials
- [ ] Set up support channel
- [ ] Train university staff
- [ ] Prepare FAQ

### 24. Announce Launch
- [ ] Notify stakeholders
- [ ] Update website
- [ ] Social media announcement
- [ ] Press release (if applicable)

## Mainnet Deployment (When Ready)

### 25. Pre-Mainnet Checklist
- [ ] Thorough testing on testnet (minimum 2 weeks)
- [ ] Security audit completed
- [ ] Legal review completed
- [ ] Gas cost analysis done
- [ ] Budget for gas fees allocated
- [ ] Hardware wallet for admin functions
- [ ] Multisig wallet considered
- [ ] Emergency procedures documented
- [ ] Insurance considered

### 26. Mainnet Deployment
- [ ] Deploy to mainnet
- [ ] Verify contract
- [ ] Authorize universities
- [ ] Update frontend config
- [ ] Test on mainnet
- [ ] Monitor closely for 48 hours

## Troubleshooting

### Common Issues

**Deployment fails:**
- Check you have enough ETH for gas
- Verify RPC URL is correct
- Check network is Sepolia

**Transaction pending forever:**
- Check Sepolia network status
- Increase gas price
- Check wallet has ETH

**Verification fails:**
- Ensure contract is deployed
- Check contract address is correct
- Verify you're on correct network

**Wallet won't connect:**
- Refresh page
- Check MetaMask is unlocked
- Switch to correct network

## Support Resources

- Hardhat Docs: https://hardhat.org/docs
- Ethers.js Docs: https://docs.ethers.org/
- Sepolia Faucet: https://sepoliafaucet.com/
- Sepolia Explorer: https://sepolia.etherscan.io/
- MetaMask Support: https://metamask.io/faqs/

## Notes

- Keep this checklist updated as you deploy
- Document any issues and solutions
- Share learnings with team
- Update documentation based on experience

---

**Deployment Date**: _______________
**Contract Address**: _______________
**Network**: _______________
**Deployer Address**: _______________
**Status**: _______________
