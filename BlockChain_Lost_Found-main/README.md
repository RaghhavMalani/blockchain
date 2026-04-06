# BlockFind — Blockchain Lost & Found Ledger

A decentralized, transparent lost-and-found system for university campuses. Every item report, ownership claim, and physical return is recorded as an immutable blockchain transaction, eliminating the possibility of tampering, silent edits, or ownership disputes.

---

## Problem Statement

Traditional lost-and-found systems rely on paper registers or centralized databases that can be silently edited, offering no audit trail. Ownership disputes arise because there is no verifiable, timestamped record of when items were reported or who legitimately claimed them. This project solves that by recording every interaction on an Ethereum-compatible blockchain.

---

## Architecture

### State Machine

The smart contract enforces a strict, linear state machine. Only valid forward transitions are permitted — no state can be skipped or reversed:

```
Reported  -->  Found  -->  Claimed  -->  Returned
```

| Transition         | What Happens                                                                 | Who Can Trigger   |
|--------------------|------------------------------------------------------------------------------|-------------------|
| --> Reported       | A user reports a found item with a description and secret feature hashes     | Anyone            |
| Reported --> Found | Admin verifies and confirms physical custody of the item                     | Admin only        |
| Found --> Claimed  | Claimant submits plaintext features; contract hashes and validates on-chain  | Anyone (verified) |
| Claimed --> Returned | Admin confirms the physical handover to the verified owner               | Admin only        |

Invalid transitions (e.g., Reported directly to Claimed) are rejected by the contract with explicit error messages.

### Unique On-Chain Identifiers

Each item receives a cryptographic `bytes32` identifier generated via:

```
keccak256(abi.encodePacked(block.timestamp, msg.sender, nonce))
```

This prevents duplicate records and enables precise tracking of every item across the ledger. Unlike sequential integer IDs, these identifiers are collision-resistant and unpredictable.

### Cryptographic Claim Verification

The claim workflow uses a commit-reveal pattern:

1. **Reporting (Commit Phase):** The finder describes secret identifying features (e.g., "torn zipper", "math notebook inside"). The frontend hashes each feature using `keccak256` before submitting to the contract — the plaintext is never stored on-chain.

2. **Claiming (Reveal Phase):** The true owner submits the same features as plaintext strings. The smart contract hashes them on-chain using the same `keccak256(abi.encodePacked(...))` function and compares against the stored hashes. If the number of matching hashes meets the pre-set threshold, ownership is verified trustlessly.

This ensures that only someone who knows the actual features can claim the item — the hashes on the blockchain reveal nothing about the plaintext.

### Immutability Guarantees

- Once an item is reported, its creation record (reporter address, timestamp, feature hashes, description) **cannot be altered**. Only the status field can advance through authorized transitions.
- Every claim attempt (successful or failed) is permanently stored in the `claimHistory` array with the claimant's address, match count, and timestamp.
- All state transitions emit indexed events for efficient off-chain querying and full audit trail reconstruction.

### Role-Based Access Control

- **Admin:** Set at deployment time (the deployer's address). Can verify items (Reported -> Found), confirm returns (Claimed -> Returned), and transfer the admin role.
- **Users:** Anyone with a wallet can report items and submit ownership claims. The contract itself validates claim correctness — no human intermediary is needed.

---

## Consensus Algorithm: Proof of Stake (PoS)

### Choice

We choose **Proof of Stake** as the consensus algorithm, as used by Ethereum post-Merge (September 2022) and Layer 2 networks like Polygon PoS.

### Comparison

| Criterion              | Proof of Stake (PoS)                        | Proof of Work (PoW)                  |
|------------------------|----------------------------------------------|--------------------------------------|
| **Transaction Finality** | ~12 seconds (Ethereum) / ~2 seconds (Polygon) | ~10 minutes (Bitcoin)               |
| **Transaction Cost**   | Negligible ($0.001 - $0.01)                  | High ($1 - $50+)                     |
| **Energy Consumption** | ~99.95% less than PoW                        | Extremely high (comparable to countries) |
| **Security Model**     | Economic penalties (slashing) for dishonesty | Computational cost for dishonesty    |
| **Throughput**         | High (15-30 TPS on L1, 7000+ on L2)         | Low (~7 TPS Bitcoin, ~15 TPS PoW Eth)|
| **Hardware Required**  | Standard consumer hardware                   | Specialized ASICs / GPUs             |

### Justification for a University System

1. **Fast Finality:** When a student reports a lost item or files a claim, they need near-instant confirmation. PoS networks provide finality in seconds, not minutes. This is critical for a real-time campus application where items change hands quickly.

2. **Low Transaction Cost:** Students and staff should not bear significant transaction fees for a campus service. PoS networks (especially Layer 2 solutions like Polygon) offer sub-cent fees, making it economically viable to record every interaction on-chain without cost concerns.

3. **Energy Efficiency:** Universities are increasingly committed to environmental sustainability. PoS consumes approximately 99.95% less energy than PoW. A campus blockchain application should align with institutional values and avoid the environmental criticism associated with PoW mining.

4. **Security Through Economic Stake:** In PoS, validators lock capital (ETH) as collateral. Dishonest behavior — such as attempting to alter past transactions — results in "slashing," where the validator's staked funds are destroyed. This provides strong economic incentives for honest operation without wasteful computation. For a campus-level application with moderate value at stake, this security model is more than sufficient.

5. **Decentralization Without Mining Infrastructure:** PoS does not require specialized mining hardware or high electricity consumption. A university could operate validator nodes on existing infrastructure, or deploy on a public PoS network, without dedicated hardware investments.

### Development Network

For development and testing, we use **Hardhat Network** — a local Ethereum simulation with instant block mining and zero gas costs. This allows rapid iteration. For production deployment, the contract can be deployed to any EVM-compatible PoS network (Ethereum mainnet, Polygon, Arbitrum, etc.).

---

## Technology Stack

| Component              | Technology          |
|------------------------|---------------------|
| Smart Contract         | Solidity 0.8.20     |
| Development Framework  | Hardhat              |
| Frontend               | React 19             |
| Blockchain Interaction | ethers.js v6         |
| Wallet                 | MetaMask             |
| Local Blockchain       | Hardhat Node         |

---

## Project Structure

```
├── contracts/
│   └── LostFound.sol            # Smart contract (state machine, claim verification, events)
├── scripts/
│   └── deploy.js                # Deploys contract and syncs ABI to frontend
├── frontend/
│   ├── src/
│   │   ├── App.js               # Main React application with real-time updates
│   │   ├── App.css              # Dark theme, glass morphism, timeline stepper
│   │   └── utils/
│   │       └── contract.js      # ethers.js contract interface with human-readable ABI
│   └── public/
├── hardhat.config.js            # Hardhat configuration (Solidity 0.8.20, localhost network)
├── package.json                 # Root dependencies (Hardhat + toolbox)
└── README.md
```

---

## Setup & Running

### Prerequisites

- Node.js 18+
- MetaMask browser extension

### 1. Install Dependencies

```bash
# Root project (Hardhat)
npm install

# Frontend (React)
cd frontend
npm install
cd ..
```

### 2. Start Local Blockchain

```bash
npx hardhat node
```

This starts a local Ethereum node at `http://127.0.0.1:8545` with Chain ID `31337`. The console will display 20 test accounts with pre-funded ETH and their private keys.

### 3. Deploy the Smart Contract

In a new terminal:

```bash
npx hardhat run scripts/deploy.js --network localhost
```

The script will:
- Deploy the LostFound contract
- Print the deployed contract address and admin address
- Sync the compiled ABI to `frontend/src/utils/LostFound.json`
- Save the deployed address to `frontend/src/utils/deployedAddress.json`

### 4. Configure MetaMask

1. Open MetaMask and add a custom network:
   - **Network Name:** Hardhat Localhost
   - **RPC URL:** `http://127.0.0.1:8545`
   - **Chain ID:** `31337`
   - **Currency Symbol:** ETH

2. Import test accounts using private keys from the `npx hardhat node` output:
   - **Account #0** is the **Admin** (the deployer). Import this key to test admin functionality.
   - **Account #1, #2, etc.** are regular users. Import these to test reporting and claiming.

### 5. Start the Frontend

```bash
cd frontend
npm start
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## Usage Guide

### As Admin (Account #0)

1. Connect wallet — the **ADMIN** badge appears in the navbar.
2. **Verify items:** When a reported item has been physically received, click **"Verify & Mark as Found"** to transition it to the Found state.
3. **Confirm returns:** After handing the item to the verified claimant, click **"Confirm Physical Return"** to finalize the lifecycle.

### As a Regular User (Any other account)

1. **Report a found item:** Fill in the description, identifying features (comma-separated), and the match threshold. Click **"Submit Report to Blockchain."** The features are hashed client-side before submission — plaintext is never stored.
2. **Claim an item:** For items in the "Found" state, enter the identifying features you know and click **"Submit Ownership Claim."** The contract hashes your features on-chain and compares them against the stored hashes. You'll receive immediate feedback on whether the claim succeeded or failed, along with the match count.

### Audit Trail

- Every interaction emits a blockchain event (`ItemReported`, `ItemMarkedFound`, `ClaimSubmitted`, `ItemClaimed`, `ItemReturned`).
- The `claimHistory` array permanently stores every claim attempt with the claimant's address, item ID, success/failure status, match count, and timestamp.
- The frontend updates in real-time via event listeners — no manual refresh needed.

---

## Smart Contract Events

| Event              | Emitted When                                    | Indexed Fields           |
|--------------------|--------------------------------------------------|--------------------------|
| `ItemReported`     | A new item is registered on the ledger           | itemId, reporter         |
| `ItemMarkedFound`  | Admin confirms physical custody                  | itemId, confirmedBy      |
| `ClaimSubmitted`   | Any claim attempt (success or failure)            | itemId, claimant         |
| `ItemClaimed`      | A claim meets the threshold (ownership verified) | itemId, claimant         |
| `ItemReturned`     | Admin confirms physical handover                 | itemId, returnedTo       |
| `AdminTransferred` | Admin role is transferred to a new address       | previousAdmin, newAdmin  |

---

## License

MIT
