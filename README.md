# Resonance Merit SBT 🏆

A **Soulbound Token (SBT)** implementation for tracking contributor skills and achievements in the Resonance ecosystem. Each contributor receives a unique, non-transferable NFT that visualizes their skill progression across multiple categories through an on-chain generated SVG skill tree.

## 📋 Overview

**MeritSBT** is an ERC-721 based soulbound token that:
- Issues **one token per address** (non-transferable)
- Tracks **skill points** across multiple categories
- Calculates **skill levels** (1-10) based on accumulated points
- Generates **dynamic on-chain SVG** metadata that visualizes the skill tree
- Integrates with authorized **WaveRegistry** contracts for merit distribution

## ✨ Key Features

### 🔒 Soulbound Mechanics
- **Non-transferable**: Tokens cannot be transferred after minting
- **One per address**: Each contributor can only hold one merit token
- **Auto-minting**: Tokens are automatically minted on first merit award

### 📊 Skill Progression System
- **Category-based**: Track skills across unlimited categories (e.g., "SEC", "UX", "DEV")
- **Point accumulation**: Skills grow as points are awarded
- **Level calculation**: `Level = floor(sqrt(points / 10)) + 1`, capped at level 10
- **Visual feedback**: SVG bars change color based on skill level

### 🎨 On-Chain Metadata
- **Dynamic SVG generation**: Skill tree rendered entirely on-chain
- **Base64 encoded**: No external dependencies or IPFS
- **Color-coded levels**: Visual progression from blue (beginner) to gold (master)

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                      MeritSBT Contract                       │
│  (ERC-721 + Ownable)                                        │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  State Management                                   │    │
│  │  • tokenOf: address → tokenId                      │    │
│  │  • skillPoints: address → category → points        │    │
│  │  • isRegistry: address → bool                      │    │
│  └────────────────────────────────────────────────────┘    │
│                                                              │
│  ┌────────────────────────────────────────────────────┐    │
│  │  Core Functions                                     │    │
│  │  • mint(contributor)                               │    │
│  │  • updateMerit(contributor, category, points)      │    │
│  │  • getSkillLevel(contributor, category)            │    │
│  │  • tokenURI(tokenId) → SVG metadata                │    │
│  └────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────┘
                            ▲
                            │ updateMerit()
                            │
┌───────────────────────────┴─────────────────────────────────┐
│                   WaveRegistry Contracts                     │
│  (Authorized merit distributors)                            │
│                                                              │
│  • Award points based on contributions                      │
│  • Must be enabled by contract owner                        │
│  • Implement IWaveRegistry interface                        │
└─────────────────────────────────────────────────────────────┘
```

## 🚀 Getting Started

### Prerequisites

- Node.js v16+
- npm or yarn
- Hardhat

### Installation

```bash
# Clone the repository
git clone <repository-url>
cd merit-sbt

# Install dependencies
npm install
```

### Compile Contracts

```bash
npm run compile
```

### Run Tests

```bash
npm run test
```

### Deploy

```bash
# Deploy to local network
npm run deploy:local

# Deploy to other networks (configure hardhat.config.js first)
npx hardhat run scripts/deploy.js --network <network-name>
```

## 💻 Usage Examples

### Deploying the Contract

```javascript
const { ethers } = require("hardhat");

async function main() {
  const [deployer] = await ethers.getSigners();
  
  // Deploy MeritSBT with deployer as initial owner
  const MeritSBT = await ethers.getContractFactory("MeritSBT");
  const sbt = await MeritSBT.deploy(deployer.address);
  await sbt.waitForDeployment();
  
  console.log("MeritSBT deployed to:", await sbt.getAddress());
}
```

### Setting Up a Registry

```javascript
// Enable a WaveRegistry contract to award merit
await meritSBT.setRegistry(waveRegistryAddress, true);

// Disable a registry
await meritSBT.setRegistry(waveRegistryAddress, false);
```

### Awarding Merit Points

```javascript
// From an authorized registry contract
const category = ethers.encodeBytes32String("SECURITY");
const points = 100;

await meritSBT.updateMerit(contributorAddress, category, points);
// This will auto-mint a token if the contributor doesn't have one
```

### Checking Skill Levels

```javascript
const category = ethers.encodeBytes32String("SECURITY");

// Get accumulated points
const points = await meritSBT.skillPoints(contributorAddress, category);

// Get calculated skill level (1-10)
const level = await meritSBT.getSkillLevel(contributorAddress, category);

console.log(`Contributor has ${points} points and is level ${level} in SECURITY`);
```

### Viewing Token Metadata

```javascript
const tokenId = await meritSBT.tokenOf(contributorAddress);
const uri = await meritSBT.tokenURI(tokenId);

// Decode the base64 data URI
const json = JSON.parse(
  Buffer.from(uri.split(",")[1], "base64").toString()
);

console.log("Token name:", json.name);
console.log("Token description:", json.description);
console.log("SVG image:", json.image);
```

## 📐 Skill Level Formula

The skill level is calculated using a square root progression system:

```
Level = floor(sqrt(points / 10)) + 1
```

**Capped at level 10**

### Level Progression Table

| Level | Points Required | Color    |
|-------|----------------|----------|
| 1     | 0-9            | Blue     |
| 2     | 10-39          | Blue     |
| 3     | 40-89          | Purple   |
| 4     | 90-159         | Purple   |
| 5     | 160-249        | Pink     |
| 6     | 250-359        | Pink     |
| 7     | 360-489        | Orange   |
| 8     | 490-639        | Orange   |
| 9     | 640-809        | Gold     |
| 10    | 810+           | Gold     |

## 🎨 SVG Visualization

The token generates a dynamic SVG that displays:
- **Header**: "Resonance Merit" title
- **Address**: Contributor's wallet address
- **Skill bars**: One bar per category showing:
  - Category name
  - Visual bar (width = level × 18px)
  - Level indicator (Lv1-Lv10)
  - Color-coded by skill level

Example output:
```
┌─────────────────────────────────────┐
│ Resonance Merit                     │
│ 0x742d35Cc6634C0532925a3b844Bc9e7595f │
│                                     │
│ SECURITY  ████████████ Lv7          │
│ UX        ██████ Lv4                │
│ DEV       ███████████████ Lv9       │
└─────────────────────────────────────┘
```

## 🔐 Security Features

- **Access Control**: Only owner can authorize registries
- **Transfer Lock**: Implements `_update` override to prevent transfers
- **Zero Address Checks**: Validates addresses in critical functions
- **Custom Errors**: Gas-efficient error handling
- **OpenZeppelin**: Built on audited OpenZeppelin contracts

## 🧪 Testing

The test suite covers:
- ✅ Access control (registry authorization)
- ✅ Minting mechanics (auto-mint, duplicate prevention)
- ✅ Skill point accumulation
- ✅ Level calculation accuracy
- ✅ Transfer prohibition (SBT enforcement)
- ✅ Metadata generation

Run tests with:
```bash
npm run test
```

## 📦 Contract Details

- **Solidity Version**: ^0.8.28
- **License**: MIT
- **Dependencies**: 
  - OpenZeppelin Contracts v5.0.2
  - Hardhat v2.22.3

### Main Contract: `MeritSBT.sol`

**Inherits**: ERC721, Ownable

**Key Functions**:
- `setRegistry(address, bool)` - Authorize/deauthorize registries (owner only)
- `mint(address)` - Manually mint a token to an address
- `updateMerit(address, bytes32, uint256)` - Award skill points (registry only)
- `getSkillLevel(address, bytes32)` - Calculate skill level from points
- `tokenURI(uint256)` - Generate on-chain SVG metadata

### Interface: `IWaveRegistry.sol`

Defines the interface that authorized registry contracts must implement.

## 🛣️ Roadmap

- [ ] Multi-chain deployment
- [ ] Achievement badges system
- [ ] Skill decay mechanics
- [ ] Governance integration
- [ ] Analytics dashboard

## 📄 License

This project is licensed under the MIT License.

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📞 Support

For questions and support, please open an issue in the repository.

---

**Built with ❤️ for the Resonance community**
