# Hello FHEVM: Your First Confidential Gaming Score dApp

Welcome to the world of Fully Homomorphic Encryption (FHE) on blockchain! This comprehensive tutorial will guide you through building your first confidential dApp using FHEVM - a privacy-preserving gaming score system.

## 📚 What You'll Learn

By the end of this tutorial, you'll understand:
- How to write FHE-enabled smart contracts
- Working with encrypted data on-chain
- Building a frontend that interacts with confidential smart contracts
- Implementing privacy-preserving gaming scores

## 🎯 Prerequisites

- Basic Solidity knowledge (ability to write simple smart contracts)
- Familiarity with standard Ethereum tools (Hardhat, MetaMask, React)
- **No FHE or cryptography background required!**

## 🚀 Tutorial Overview

We'll build a **Confidential Gaming Score System** where:
- Players can submit encrypted gaming scores
- Scores remain private while enabling leaderboard functionality
- No one (including contract owner) can see individual scores
- Only aggregate data and rankings are revealed

## 📋 Table of Contents

1. [Understanding FHE Basics](#understanding-fhe-basics)
2. [Setting Up Your Development Environment](#setting-up-development-environment)
3. [Writing Your First FHE Smart Contract](#writing-fhe-smart-contract)
4. [Testing FHE Contracts](#testing-fhe-contracts)
5. [Building the Frontend](#building-frontend)
6. [Integrating FHE Client Library](#integrating-fhe-client)
7. [Deployment and Testing](#deployment-testing)
8. [Advanced Features](#advanced-features)

---

## 1. Understanding FHE Basics

### What is Fully Homomorphic Encryption?

FHE allows you to perform computations on encrypted data without ever decrypting it. In our gaming context:

```
Traditional Approach:
Player Score (100) → Smart Contract → Public on blockchain ❌

FHE Approach:
Player Score (100) → Encrypt → Smart Contract → Encrypted result ✅
```

### Key Benefits for Gaming

- **Privacy**: Individual scores remain secret
- **Competition**: Players can compete without revealing performance
- **Analytics**: Aggregate statistics without exposing individual data
- **Trust**: No central authority can access private scores

### FHEVM Data Types

FHEVM provides encrypted equivalents of standard Solidity types:

```solidity
// Traditional Solidity
uint256 public score;

// FHEVM Encrypted
euint32 private encryptedScore;
```

Common FHE types:
- `euint8`, `euint16`, `euint32`, `euint64` - Encrypted unsigned integers
- `ebool` - Encrypted boolean
- `eaddress` - Encrypted address

---

## 2. Setting Up Development Environment

### Step 1: Initialize Your Project

```bash
mkdir anonymous-gaming-score
cd anonymous-gaming-score
npm init -y
```

### Step 2: Install Dependencies

```bash
# Core dependencies
npm install --save-dev hardhat @nomicfoundation/hardhat-toolbox

# FHEVM dependencies
npm install fhevm fhevmjs

# Frontend dependencies
npm install react react-dom ethers
```

### Step 3: Initialize Hardhat

```bash
npx hardhat init
```

Select "Create a TypeScript project" when prompted.

### Step 4: Configure Hardhat for FHEVM

Update `hardhat.config.ts`:

```typescript
import { HardhatUserConfig } from "hardhat/config";
import "@nomicfoundation/hardhat-toolbox";

const config: HardhatUserConfig = {
  solidity: "0.8.24",
  networks: {
    zama: {
      url: "https://devnet.zama.ai/",
      accounts: process.env.PRIVATE_KEY ? [process.env.PRIVATE_KEY] : [],
      chainId: 8009,
    },
  },
};

export default config;
```

### Step 5: Environment Setup

Create `.env` file:

```bash
PRIVATE_KEY=your_private_key_here
```

---

## 3. Writing Your First FHE Smart Contract

### Understanding the Gaming Score Contract

Our contract will manage encrypted gaming scores with these features:
- Submit encrypted scores
- Calculate encrypted leaderboards
- Reveal only rankings, not actual scores

### Step 1: Import FHEVM Library

Create `contracts/GamingScore.sol`:

```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.24;

import "fhevm/lib/TFHE.sol";
import "fhevm/gateway/GatewayCaller.sol";

contract GamingScore is GatewayCaller {
    // Player data structure
    struct Player {
        euint32 encryptedScore;
        bool hasScore;
        uint256 lastUpdateTime;
    }

    // State variables
    mapping(address => Player) private players;
    address[] public playerList;
    mapping(address => bool) public isRegistered;

    // Events
    event ScoreSubmitted(address indexed player, uint256 timestamp);
    event PlayerRegistered(address indexed player);

    constructor() {
        // Initialize TFHE library
        TFHE.setFHEVM(FHEVMConfig.defaultConfig());
    }
}
```

### Step 2: Implement Core Functions

Add these functions to your contract:

```solidity
// Register a new player
function registerPlayer() external {
    require(!isRegistered[msg.sender], "Player already registered");

    isRegistered[msg.sender] = true;
    playerList.push(msg.sender);

    emit PlayerRegistered(msg.sender);
}

// Submit encrypted gaming score
function submitScore(inEuint32 calldata encryptedInput) external {
    require(isRegistered[msg.sender], "Player not registered");

    // Convert input to encrypted uint32
    euint32 score = TFHE.asEuint32(encryptedInput);

    // Store encrypted score
    players[msg.sender].encryptedScore = score;
    players[msg.sender].hasScore = true;
    players[msg.sender].lastUpdateTime = block.timestamp;

    emit ScoreSubmitted(msg.sender, block.timestamp);
}

// Get player count (public information)
function getPlayerCount() external view returns (uint256) {
    return playerList.length;
}

// Check if player has submitted a score (public)
function hasPlayerScore(address player) external view returns (bool) {
    return players[player].hasScore;
}
```

### Step 3: Implement Comparison Logic

Add encrypted comparison functionality:

```solidity
// Compare two players' scores (returns encrypted result)
function compareScores(address player1, address player2)
    external
    view
    returns (ebool)
{
    require(players[player1].hasScore && players[player2].hasScore,
            "Both players must have scores");

    // FHE comparison: player1 > player2
    return TFHE.gt(
        players[player1].encryptedScore,
        players[player2].encryptedScore
    );
}

// Get encrypted score for authorized access
function getMyEncryptedScore() external view returns (euint32) {
    require(players[msg.sender].hasScore, "No score submitted");
    return players[msg.sender].encryptedScore;
}
```

### Step 4: Add Leaderboard Functionality

```solidity
// Calculate position in leaderboard (encrypted)
function getMyPosition() external view returns (euint32) {
    require(players[msg.sender].hasScore, "No score submitted");

    euint32 position = TFHE.asEuint32(1); // Start at position 1
    euint32 myScore = players[msg.sender].encryptedScore;

    // Count how many players have higher scores
    for (uint256 i = 0; i < playerList.length; i++) {
        address otherPlayer = playerList[i];

        if (otherPlayer != msg.sender && players[otherPlayer].hasScore) {
            // If other player's score > my score, increment position
            ebool isHigher = TFHE.gt(
                players[otherPlayer].encryptedScore,
                myScore
            );
            position = TFHE.add(position, TFHE.select(isHigher, TFHE.asEuint32(1), TFHE.asEuint32(0)));
        }
    }

    return position;
}
```

---

## 4. Testing FHE Contracts

### Step 1: Create Test File

Create `test/GamingScore.test.ts`:

```typescript
import { expect } from "chai";
import { ethers } from "hardhat";
import { GamingScore } from "../typechain-types";
import { createInstance } from "fhevmjs";

describe("GamingScore", function () {
  let gamingScore: GamingScore;
  let owner: any;
  let player1: any;
  let player2: any;
  let fhevm: any;

  beforeEach(async function () {
    // Get signers
    [owner, player1, player2] = await ethers.getSigners();

    // Deploy contract
    const GamingScoreFactory = await ethers.getContractFactory("GamingScore");
    gamingScore = await GamingScoreFactory.deploy();
    await gamingScore.waitForDeployment();

    // Initialize FHEVM instance
    fhevm = await createInstance({
      chainId: 31337, // Hardhat chain ID
      networkUrl: "http://localhost:8545",
    });
  });

  it("Should register players successfully", async function () {
    await gamingScore.connect(player1).registerPlayer();
    expect(await gamingScore.isRegistered(player1.address)).to.be.true;
    expect(await gamingScore.getPlayerCount()).to.equal(1);
  });

  it("Should submit encrypted scores", async function () {
    // Register player
    await gamingScore.connect(player1).registerPlayer();

    // Encrypt score of 100
    const encryptedScore = fhevm.encrypt32(100);

    // Submit score
    await gamingScore.connect(player1).submitScore(encryptedScore);

    // Verify score was submitted
    expect(await gamingScore.hasPlayerScore(player1.address)).to.be.true;
  });
});
```

### Step 2: Run Tests

```bash
npx hardhat test
```

---

## 5. Building the Frontend

### Step 1: Create React App Structure

```bash
mkdir frontend
cd frontend
npx create-react-app . --template typescript
cd ..
```

### Step 2: Install Frontend Dependencies

```bash
cd frontend
npm install ethers fhevmjs
```

### Step 3: Create FHEVM Hook

Create `frontend/src/hooks/useFHEVM.ts`:

```typescript
import { useState, useEffect } from 'react';
import { createInstance } from 'fhevmjs';

export const useFHEVM = () => {
  const [fhevm, setFhevm] = useState<any>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const initFHEVM = async () => {
      try {
        const instance = await createInstance({
          chainId: 8009, // Zama devnet
          networkUrl: "https://devnet.zama.ai/",
        });
        setFhevm(instance);
      } catch (error) {
        console.error('Failed to initialize FHEVM:', error);
      } finally {
        setLoading(false);
      }
    };

    initFHEVM();
  }, []);

  return { fhevm, loading };
};
```

### Step 4: Create Main App Component

Update `frontend/src/App.tsx`:

```typescript
import React, { useState, useEffect } from 'react';
import { ethers } from 'ethers';
import { useFHEVM } from './hooks/useFHEVM';
import './App.css';

// Contract ABI (simplified)
const CONTRACT_ABI = [
  "function registerPlayer() external",
  "function submitScore(bytes calldata encryptedInput) external",
  "function isRegistered(address) external view returns (bool)",
  "function hasPlayerScore(address) external view returns (bool)",
  "function getPlayerCount() external view returns (uint256)"
];

const CONTRACT_ADDRESS = "YOUR_CONTRACT_ADDRESS_HERE";

function App() {
  const { fhevm, loading: fhevmLoading } = useFHEVM();
  const [provider, setProvider] = useState<any>(null);
  const [signer, setSigner] = useState<any>(null);
  const [contract, setContract] = useState<any>(null);
  const [account, setAccount] = useState<string>('');
  const [isRegistered, setIsRegistered] = useState(false);
  const [hasScore, setHasScore] = useState(false);
  const [score, setScore] = useState('');
  const [playerCount, setPlayerCount] = useState(0);

  // Initialize Web3 connection
  useEffect(() => {
    const initWeb3 = async () => {
      if (window.ethereum) {
        const web3Provider = new ethers.BrowserProvider(window.ethereum);
        setProvider(web3Provider);

        const accounts = await web3Provider.send("eth_requestAccounts", []);
        if (accounts.length > 0) {
          setAccount(accounts[0]);
          const web3Signer = await web3Provider.getSigner();
          setSigner(web3Signer);

          const gameContract = new ethers.Contract(
            CONTRACT_ADDRESS,
            CONTRACT_ABI,
            web3Signer
          );
          setContract(gameContract);
        }
      }
    };

    initWeb3();
  }, []);

  // Load player status
  useEffect(() => {
    if (contract && account) {
      loadPlayerStatus();
    }
  }, [contract, account]);

  const loadPlayerStatus = async () => {
    try {
      const registered = await contract.isRegistered(account);
      setIsRegistered(registered);

      if (registered) {
        const scoreSubmitted = await contract.hasPlayerScore(account);
        setHasScore(scoreSubmitted);
      }

      const count = await contract.getPlayerCount();
      setPlayerCount(Number(count));
    } catch (error) {
      console.error('Error loading player status:', error);
    }
  };

  const registerPlayer = async () => {
    try {
      const tx = await contract.registerPlayer();
      await tx.wait();
      setIsRegistered(true);
      await loadPlayerStatus();
    } catch (error) {
      console.error('Error registering player:', error);
    }
  };

  const submitScore = async () => {
    if (!fhevm || !score) return;

    try {
      // Encrypt the score
      const encryptedScore = fhevm.encrypt32(parseInt(score));

      // Submit to contract
      const tx = await contract.submitScore(encryptedScore);
      await tx.wait();

      setHasScore(true);
      setScore('');
      await loadPlayerStatus();
    } catch (error) {
      console.error('Error submitting score:', error);
    }
  };

  if (fhevmLoading) {
    return <div>Loading FHEVM...</div>;
  }

  return (
    <div className="App">
      <header className="App-header">
        <h1>🎮 Anonymous Gaming Score</h1>
        <p>Privacy-preserving gaming scores with FHE</p>

        {account ? (
          <div className="player-info">
            <p>Connected: {account.slice(0, 6)}...{account.slice(-4)}</p>
            <p>Total Players: {playerCount}</p>

            {!isRegistered ? (
              <div>
                <h3>Welcome! Register to start playing</h3>
                <button onClick={registerPlayer}>Register Player</button>
              </div>
            ) : (
              <div>
                <h3>Submit Your Gaming Score</h3>
                {!hasScore ? (
                  <div>
                    <input
                      type="number"
                      placeholder="Enter your score"
                      value={score}
                      onChange={(e) => setScore(e.target.value)}
                    />
                    <button
                      onClick={submitScore}
                      disabled={!score}
                    >
                      Submit Encrypted Score
                    </button>
                  </div>
                ) : (
                  <p>✅ Your encrypted score has been submitted!</p>
                )}
              </div>
            )}
          </div>
        ) : (
          <button onClick={() => window.ethereum?.request({method: 'eth_requestAccounts'})}>
            Connect Wallet
          </button>
        )}
      </header>
    </div>
  );
}

export default App;
```

---

## 6. Integrating FHE Client Library

### Understanding FHE Client Operations

The FHEVM client library handles:
- **Encryption**: Converting plaintext to encrypted data
- **Reencryption**: Allowing authorized access to encrypted results
- **Key Management**: Handling FHE keys automatically

### Step 1: Advanced Encryption Examples

Create `frontend/src/utils/fheOperations.ts`:

```typescript
export class FHEOperations {
  private fhevm: any;

  constructor(fhevmInstance: any) {
    this.fhevm = fhevmInstance;
  }

  // Encrypt different data types
  encryptScore(score: number) {
    return this.fhevm.encrypt32(score);
  }

  encryptBoolean(value: boolean) {
    return this.fhevm.encryptBool(value);
  }

  // Batch encrypt multiple scores
  encryptMultipleScores(scores: number[]) {
    return scores.map(score => this.fhevm.encrypt32(score));
  }

  // Generate reencryption key for reading results
  async generateReencryptionKey(contractAddress: string, userAddress: string) {
    return this.fhevm.generatePublicKey({
      verifyingContract: contractAddress,
      userAddress: userAddress,
    });
  }

  // Decrypt result (requires reencryption)
  async decryptResult(encryptedResult: string, reencryptionKey: string) {
    return this.fhevm.decrypt(encryptedResult, reencryptionKey);
  }
}
```

### Step 2: Implement Result Viewing

Add to your React component:

```typescript
const [myPosition, setMyPosition] = useState<number | null>(null);

const viewMyPosition = async () => {
  if (!fhevm || !contract) return;

  try {
    // Generate reencryption key
    const publicKey = await fhevm.generatePublicKey({
      verifyingContract: CONTRACT_ADDRESS,
      userAddress: account,
    });

    // Get encrypted position from contract
    const encryptedPosition = await contract.getMyPosition();

    // Reencrypt for client access
    const reencryptedPosition = await contract.reencrypt(
      encryptedPosition,
      publicKey.publicKey,
      publicKey.signature
    );

    // Decrypt the result
    const position = fhevm.decrypt(reencryptedPosition, publicKey.privateKey);
    setMyPosition(position);
  } catch (error) {
    console.error('Error viewing position:', error);
  }
};
```

---

## 7. Deployment and Testing

### Step 1: Deploy to Zama Devnet

Create deployment script `scripts/deploy.ts`:

```typescript
import { ethers } from "hardhat";

async function main() {
  console.log("Deploying GamingScore contract...");

  const GamingScore = await ethers.getContractFactory("GamingScore");
  const gamingScore = await GamingScore.deploy();

  await gamingScore.waitForDeployment();
  const address = await gamingScore.getAddress();

  console.log(`GamingScore deployed to: ${address}`);

  // Verify deployment
  console.log("Verifying deployment...");
  const playerCount = await gamingScore.getPlayerCount();
  console.log(`Initial player count: ${playerCount}`);
}

main().catch((error) => {
  console.error(error);
  process.exitCode = 1;
});
```

Deploy:

```bash
npx hardhat run scripts/deploy.ts --network zama
```

### Step 2: Update Frontend Configuration

Update your frontend with the deployed contract address:

```typescript
const CONTRACT_ADDRESS = "0x..."; // Your deployed contract address
```

### Step 3: Test End-to-End Flow

1. **Connect Wallet**: Use MetaMask with Zama devnet
2. **Register Player**: Submit registration transaction
3. **Submit Score**: Encrypt and submit a gaming score
4. **View Results**: Check your encrypted position

---

## 8. Advanced Features

### Multi-Game Support

Extend the contract for multiple games:

```solidity
mapping(uint256 => mapping(address => euint32)) gameScores;
mapping(uint256 => string) gameNames;

function submitGameScore(uint256 gameId, inEuint32 calldata score) external {
    gameScores[gameId][msg.sender] = TFHE.asEuint32(score);
}
```

### Time-Based Competitions

Add tournament functionality:

```solidity
struct Tournament {
    uint256 startTime;
    uint256 endTime;
    euint32 prizePool;
    bool active;
}

mapping(uint256 => Tournament) tournaments;
```

### Achievement System

Implement encrypted achievements:

```solidity
mapping(address => mapping(uint256 => ebool)) achievements;

function unlockAchievement(uint256 achievementId, inEbool calldata proof) external {
    achievements[msg.sender][achievementId] = TFHE.asEbool(proof);
}
```

---

## 🎉 Congratulations!

You've successfully built your first confidential gaming score dApp using FHEVM! You now understand:

- ✅ FHE smart contract development
- ✅ Encrypted data handling
- ✅ Privacy-preserving computations
- ✅ Frontend integration with FHE
- ✅ Real-world dApp deployment

## 🚀 Next Steps

1. **Explore More FHE Operations**: Addition, multiplication, conditional logic
2. **Implement Complex Game Logic**: Multi-player tournaments, team scores
3. **Add Advanced Privacy Features**: Zero-knowledge proofs, privacy pools
4. **Scale Your dApp**: Gas optimization, batch operations

## 📚 Additional Resources

- [FHEVM Documentation](https://docs.zama.ai/fhevm)
- [Zama Developer Hub](https://github.com/zama-ai)
- [FHE Community Discord](https://discord.gg/fhe-org)

---

*Happy building with FHE! 🔐*