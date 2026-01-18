# Base Workshop - Smart Contracts Deployment

Deployment hasil Series #2 Challenge untuk Base Indonesia Workshop.

## 📋 Deployed Contracts (Base Sepolia Testnet)

| Contract             | Type     | Address                                      | BaseScan                                                                                  |
| -------------------- | -------- | -------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **BasedToken**       | ERC-20   | `0x4c4A73e0e150370915940dDE2dd40c0fc98f606A` | [View ↗](https://sepolia.basescan.org/address/0x4c4A73e0e150370915940dDE2dd40c0fc98f606A) |
| **BasedCertificate** | ERC-721  | `0x933218B219FacAA336b382517c3142042CEF1014` | [View ↗](https://sepolia.basescan.org/address/0x933218B219FacAA336b382517c3142042CEF1014) |
| **BasedBadge**       | ERC-1155 | `0x02B38484eB67FF5869519b1865568948f954fd9c` | [View ↗](https://sepolia.basescan.org/address/0x02B38484eB67FF5869519b1865568948f954fd9c) |

---

## 🪙 BasedToken (ERC-20)

Token fungible dengan fitur:

- Role-based access control (Admin, Minter, Pauser)
- Pause/unpause transfers
- Blacklist mechanism
- Daily reward claim

**Initial Supply:** 1,000,000 BASED

---

## 🎓 BasedCertificate (ERC-721)

NFT sertifikat dengan fitur:

- **Soulbound** (non-transferable)
- Certificate metadata (recipient, course, issuer)
- Issue/revoke certificates
- Duplicate prevention

---

## 🏅 BasedBadge (ERC-1155)

Multi-token untuk badges dengan fitur:

- Multiple token types (Certificate, Event Badge, Achievement, Workshop)
- Role-based minting
- Batch issuance
- Badge verification with expiry
- Non-transferable options

---

## 🛠 Tech Stack

- **Framework:** Foundry
- **Network:** Base Sepolia (Chain ID: 84532)
- **Solidity:** ^0.8.26
- **OpenZeppelin:** v5.5.0

---

## 📁 Project Structure

```
├── basedtoken-contract/      # ERC-20 Token
├── basedcertificate-contract/  # ERC-721 NFT Certificate
└── basedbadge-contract/      # ERC-1155 Multi-Token Badge
```

---

## 🚀 Deployment Commands

```bash
# Deploy BasedToken
cd basedtoken-contract
PRIVATE_KEY=your_key forge script script/BasedToken.s.sol:BasedTokenScript \
  --rpc-url https://sepolia.base.org --broadcast --verify

# Deploy BasedCertificate
cd basedcertificate-contract
PRIVATE_KEY=your_key forge script script/BasedCertificate.s.sol:BasedCertificateScript \
  --rpc-url https://sepolia.base.org --broadcast --verify

# Deploy BasedBadge
cd basedbadge-contract
PRIVATE_KEY=your_key forge script script/BasedBadge.s.sol:BasedBadgeScript \
  --rpc-url https://sepolia.base.org --broadcast --verify
```

---

**Deployed on:** 2026-01-18  
**Network:** Base Sepolia Testnet
