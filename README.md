# On-Chain Governance DApp

This repository contains a full-stack decentralized governance application built using **Hardhat (Solidity)** and **Next.js**.
The platform demonstrates on-chain decision-making using both **linear (1 Token = 1 Vote)** and **quadratic voting** models.

---

## Repository Layout

* **`contracts/`** – Solidity smart contracts including `GovernanceToken.sol` and the Governor implementation
* **`frontend/`** – Next.js frontend with Tailwind CSS styling
* **`scripts/`** – Deployment and setup scripts
* **`test/`** – Smart contract unit tests

---

## Core Functionality

* **Governance Token**
  * ERC-20 token extended with voting, delegation, and snapshot support

* **Multiple Voting Models**
  * **Standard Voting**: Voting weight is proportional to token balance
  * **Quadratic Voting**: Voting influence grows sub-linearly with token commitment

* **Web Interface**
  * Wallet connection
  * Proposal creation with selectable voting type
  * Real-time proposal status and voting actions

---

## Requirements

* Docker and Docker Compose  
  **OR**
* Node.js v18 or higher for manual execution

---

## Running with Docker (Recommended)

The project is fully containerized and can be started with a single command:

```bash
docker-compose up --build
````

Once running:

* Frontend available at **[http://localhost:3000](http://localhost:3000)**
* Local blockchain node at **[http://localhost:8545](http://localhost:8545)**

---

## Manual Setup (Without Docker)

### Backend Setup

```bash
npm install
npx hardhat node
```

In a new terminal, deploy the contracts:

```bash
npx hardhat run scripts/deploy.js --network localhost
```

---

### Frontend Setup

After deployment, update the contract addresses in `frontend/config.ts`.

```bash
cd frontend
npm install
npm run dev
```

---

## Common Issues

* **Dependency build failures**: Verify that required system build tools are installed
* **Docker not responding**: Ensure Docker Desktop is running before executing the command

---

## Summary

This project showcases a practical implementation of decentralized governance using modern Web3 tools.
By combining ERC-20 based voting, snapshot mechanisms, and both standard and quadratic voting models, it demonstrates how transparent and fair on-chain decision-making systems can be designed and deployed efficiently.


