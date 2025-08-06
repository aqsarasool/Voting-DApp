# 🗳️ Blockchain Voting DApp

A decentralized voting application built with **Solidity**, **Ethers.js**, and **Bootstrap 5**. Voters can securely cast votes for candidates, and the results are stored on the **Ethereum blockchain** (Sepolia testnet). Admins can add candidates and control the election.

## 🚀 Features

- ✅ Connect wallet using MetaMask
- ✅ Add candidates (admin only)
- ✅ Vote for candidates (one vote per wallet)
- ✅ View live vote count
- ✅ Show election winner
- ✅ Responsive, Instagram-style UI using Bootstrap 5

---

## 🛠️ Tech Stack

- **Frontend:** HTML, CSS, JavaScript, Bootstrap 5
- **Blockchain:** Solidity (Smart Contract on Sepolia)
- **Wallet:** MetaMask (Ethereum browser extension)
- **Library:** Ethers.js for smart contract interaction

---


👑 Admin Functionality
Only the wallet address that deployed the contract will be recognized as admin. Admin can:

Add new candidates

Start or end the election 

🛡️ Security Notes
All votes are stored on-chain

Each wallet can vote only once

Contract checks msg.sender to validate admin/voter roles



Let me know if you'd like me to:

- Generate a full ZIP (`index.html`, `app.js`, `style.css`, `README.md`)
- Add GitHub deploy steps
- Write the smart contract source (`Voting.sol`) to include in the repo

Happy to do it.
