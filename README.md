<p align="center">
  <img src="assets/meditrust-banner.svg" alt="MediTrust Banner" width="700" />
</p>

<p align="center">
  <img src="assets/meditrust-logo.svg" alt="MediTrust Logo" width="80" />
</p>

<h1 align="center">MediTrust</h1>
<p align="center">
  <em>Decentralized Medical Escrow powered by Stellar Soroban Smart Contracts</em>
</p>

<p align="center">
  <a href="https://opensource.org/licenses/Apache-2.0"><img src="https://img.shields.io/badge/License-Apache_2.0-7c3aed?style=for-the-badge&logo=apache&logoColor=white" alt="License" /></a>&nbsp;
  <a href="https://stellar.org"><img src="https://img.shields.io/badge/Stellar-Testnet-06b6d4?style=for-the-badge&logo=stellar&logoColor=white" alt="Stellar" /></a>&nbsp;
  <a href="https://soroban.stellar.org"><img src="https://img.shields.io/badge/Soroban-Rust_SDK-f97316?style=for-the-badge&logo=rust&logoColor=white" alt="Soroban" /></a>&nbsp;
  <a href="https://react.dev"><img src="https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" /></a>&nbsp;
  <a href="https://www.npmjs.com/package/@stellar/stellar-sdk"><img src="https://img.shields.io/badge/SDK-v16.0.1-a78bfa?style=for-the-badge&logo=npm&logoColor=white" alt="SDK" /></a>&nbsp;
  <a href="https://vercel.com/crusheerr/medi-trust-on-chain-medical-escrow-on-stellar-testnet"><img src="https://img.shields.io/badge/Deployed_on-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" /></a>
</p>

<br/>

<p align="center">
  <a href="https://vercel.com/crusheerr/medi-trust-on-chain-medical-escrow-on-stellar-testnet">
    <img src="https://img.shields.io/badge/🌐_LIVE_DEMO-Click_to_Open_App-7c3aed?style=for-the-badge&labelColor=0a0a1a" alt="Live Demo" />
  </a>
</p>

<p align="center">
  <a href="#-quickstart">Quickstart</a> •
  <a href="#-live-demo--deployed-contracts">Live Demo</a> •
  <a href="#-screenshots">Screenshots</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-smart-contracts">Smart Contracts</a> •
  <a href="#-testing">Testing</a> •
  <a href="#-roadmap">Roadmap</a>
</p>

---

<br/>

> **🏆 Rise In Builder Track — Level 1 (White Belt)** &nbsp;|&nbsp; Zero TODOs &nbsp;|&nbsp; Fully compiled, linted & verified on-chain

<br/>

## 💡 The Problem

In traditional healthcare systems, three critical pain points create friction between patients and providers:

| Pain Point | Impact |
|:---|:---|
| **💰 Billing Disputes** | Patients receive unexpected charges after treatment; providers struggle to collect |
| **⏳ Insurance Delays** | Claim processing takes weeks or months, leaving providers unpaid and patients stressed |
| **😰 Prepayment Anxiety** | Patients fear paying upfront with no guarantee of quality care delivery |

These problems persist because the healthcare payment system relies on **trust between strangers** — and trust is fragile.

<br/>

## ✨ The Solution

**MediTrust** eliminates the need for blind trust by locking treatment costs inside **Stellar Soroban smart escrows** — creating a trustless, transparent, and auditable payment pipeline:

<table>
<tr>
<td align="center" width="33%">

### 🛡️
### Trustless Escrow
Patients deposit funds into individual, locked smart contracts. Hospitals are **guaranteed payment** — patients are **guaranteed control**.

</td>
<td align="center" width="33%">

### ⚖️
### On-Chain Arbitration
If a dispute arises, funds are frozen automatically. A neutral **arbiter** resolves it on-chain — no lawyers, no delays.

</td>
<td align="center" width="33%">

### 🌐
### Multi-Wallet Access
Connect via **Freighter**, **xBull**, or **Albedo** — seamless integration through Stellar Wallets Kit.

</td>
</tr>
</table>

<br/>

## 🔑 Key Features

<table>
<tr><td>

- ✅ **Factory-Pattern Deployment** — Each escrow is an isolated smart contract clone with its own balance
- ✅ **Full State Machine** — Pending → Funded → Released/Refunded/Disputed lifecycle enforced on-chain
- ✅ **Partial Releases** — Hospital can draw down funds incrementally as care is delivered
- ✅ **Dispute Freezing** — Patient can freeze funds at any time, routing resolution to an arbiter
- ✅ **Real-Time Event Timeline** — Live Soroban event streaming populates an activity audit trail
- ✅ **Privacy-First Analytics** — All telemetry stored locally in `localStorage` — zero external tracking
- ✅ **Mobile Responsive** — Fully responsive UI verified down to 375px viewport width
- ✅ **Production Deployed** — Live on **[Vercel](https://vercel.com/crusheerr/medi-trust-on-chain-medical-escrow-on-stellar-testnet)** with contracts verified on Stellar Testnet

</td></tr>
</table>

## 🚀 Quickstart

```bash
# 1. Clone & install
git clone https://github.com/rsuru800-ux/MediTrust-On-Chain-Medical-Escrow-on-Stellar-Testnet.git
cd MediTrust-On-Chain-Medical-Escrow-on-Stellar-Testnet
npm install

# 2. Configure environment
cp .env.example .env

# 3. Launch dev server
npm run dev -- --host
```

> **Local** → http://localhost:5173 &nbsp;&nbsp;|&nbsp;&nbsp; **Network** → http://10.243.102.197:5173

<details>
<summary><strong>📱 Access from Mobile (Public Tunnel)</strong></summary>

```bash
npx cloudflared tunnel --url http://localhost:5173
```
This generates a public `https://` URL accessible from **any device globally** — no same-WiFi requirement.

</details>

<br/>

## 🌐 Live Demo & Deployed Contracts

<table>
<tr>
<td colspan="2" align="center">

### 🚀 Production Deployment

<a href="https://vercel.com/crusheerr/medi-trust-on-chain-medical-escrow-on-stellar-testnet">
  <img src="https://img.shields.io/badge/▶_Open_Live_App-vercel.com-000000?style=for-the-badge&logo=vercel&logoColor=white&labelColor=7c3aed" alt="Open Live App" />
</a>

<br/><br/>

**🔗 [https://vercel.com/crusheerr/medi-trust-on-chain-medical-escrow-on-stellar-testnet](https://vercel.com/crusheerr/medi-trust-on-chain-medical-escrow-on-stellar-testnet)**

<sub>Deployed on Vercel · Stellar Testnet · Connect with Freighter wallet to interact</sub>

</td>
</tr>
</table>

<table>
<tr>
<td width="50%">

### 📝 Deployed Contracts

| Contract | On-Chain ID |
|:---|:---|
| **EscrowFactory** | <a href="https://stellar.expert/explorer/testnet/contract/CAUCNUPYKUHM5OTSR4KJWYP4CFBWUTO5GKBQJY26UOXBUGEF6CAIIABM"><code>CAUC...IABM</code></a> |
| **TreatmentEscrow** | <a href="https://stellar.expert/explorer/testnet/wasm/94c2aa2046471e6d19f6334ac4c80306f105a3c269f7c50eb59f54093f90514d"><code>94c2...514d</code></a> |
| **Native XLM (SAC)** | <a href="https://stellar.expert/explorer/testnet/contract/CDLZFC3SYJYDZT7K67VZ75HPJVIEUVNIXF47ZG2FB2RMQQVU2HHGCYSC"><code>CDLZ...CYSC</code></a> |

</td>
<td width="50%">

### ⚡ Tech Stack

| Layer | Technology |
|:---|:---|
| **Smart Contracts** | Rust + Soroban SDK |
| **Frontend** | React 18 + TypeScript + Vite |
| **Styling** | CSS Modules (Aurora Dark Theme) |
| **Wallets** | Freighter · xBull · Albedo |
| **Hosting** | Vercel (Production) |
| **Network** | Stellar Testnet |

</td>
</tr>
</table>

<br/>

## 📸 Screenshots

> *Complete user journey — from landing to live on-chain payment.*

<table>
<tr>
<td align="center" width="50%">
  <strong>① Landing Page</strong><br/>
  <sub>Hero section with feature cards before wallet connection</sub><br/><br/>
  <img src="screenshots/01_landing_page.png" width="100%" />
</td>
<td align="center" width="50%">
  <strong>② Wallet Connection</strong><br/>
  <sub>Freighter popup → approve Testnet access for GDYE...2NVP</sub><br/><br/>
  <img src="screenshots/02_wallet_connect.png" width="100%" />
</td>
</tr>
<tr>
<td align="center" width="50%">
  <strong>③ Clinical Escrows Dashboard</strong><br/>
  <sub>10,000 XLM balance · Active Testnet · Escrow creation form</sub><br/><br/>
  <img src="screenshots/03_escrows_dashboard.png" width="100%" />
</td>
<td align="center" width="50%">
  <strong>④ Direct XLM Payment</strong><br/>
  <sub>1,000 XLM sent → ✅ success → View on Stellar Expert</sub><br/><br/>
  <img src="screenshots/04_direct_payment.png" width="100%" />
</td>
</tr>
<tr>
<td align="center" colspan="2">
  <strong>⑤ Post-Payment Dashboard</strong><br/>
  <sub>Balance updated to 9,000 XLM confirming on-chain transaction</sub><br/><br/>
  <img src="screenshots/05_after_payment.png" width="60%" />
</td>
</tr>
</table>

<br/>

## 🏗 Architecture

MediTrust uses a **factory pattern** — a master `EscrowFactory` deploys isolated `TreatmentEscrow` clones per patient-hospital treatment plan. Each escrow is independent with its own balance and access control.

### 👥 Roles

| Role | Responsibility |
|:---|:---|
| 🧑‍⚕️ **Patient** | Deposits XLM, releases funds, or files disputes |
| 🏥 **Hospital** | Requests payouts, agrees to refunds |
| 🛡️ **Insurer** | Optional co-payer on the escrow |
| ⚖️ **Arbiter** | Neutral mediator who resolves disputes on-chain |

### 🔄 Escrow State Machine

```mermaid
stateDiagram-v2
    [*] --> Pending : initialize()
    Pending --> Funded : deposit()
    Funded --> Funded : partial_release()
    Funded --> Released : release()
    Funded --> Disputed : dispute()
    Funded --> Refunded : refund()
    Disputed --> Released : resolve_dispute(→ hospital)
    Disputed --> Refunded : resolve_dispute(→ patient)
    Released --> [*]
    Refunded --> [*]
```

<br/>

## 📜 Smart Contracts

<details>
<summary><strong>🔹 TreatmentEscrow — Individual Escrow Logic</strong></summary>

| Function | Description | Auth |
|:---|:---|:---|
| `initialize(patient, hospital, insurer?, arbiter, amount, token)` | Configure escrow parameters, set status → `Pending` | — |
| `deposit()` | Transfer XLM from patient to contract, status → `Funded` | Patient |
| `partial_release(amount)` | Release portion of funds to hospital | Patient |
| `release()` | Release all funds to hospital, status → `Released` | Patient |
| `refund()` | Return all funds to patient, status → `Refunded` | Hospital |
| `dispute()` | Freeze funds, status → `Disputed` | Patient |
| `resolve_dispute(release_to_hospital)` | Route funds based on arbiter decision | Arbiter |
| `get_status()` → `u32` | Query current escrow state | — |
| `get_details()` → `EscrowDetails` | Query all config & balance info | — |

</details>

<details>
<summary><strong>🔹 EscrowFactory — Clone Deployer</strong></summary>

| Function | Description | Auth |
|:---|:---|:---|
| `set_escrow_wasm(wasm_hash)` | Set WASM hash for clone deployment | Admin |
| `create_escrow(patient, hospital, insurer?, arbiter, amount, token, salt)` → `Address` | Deploy + initialize a new escrow clone | — |
| `get_escrows()` → `Vec<Address>` | List all deployed escrow addresses | — |
| `get_escrow_status(escrow)` → `u32` | Cross-contract status query | — |

</details>

<br/>

## 🎨 Frontend

Built with **React 18 + Vite + TypeScript** using **CSS Modules** for a dark Aurora glassmorphic design.

| Feature | Implementation |
|:---|:---|
| **Multi-Wallet Support** | Stellar Wallets Kit (Freighter, xBull, Albedo) with exponential backoff retry |
| **Soroban RPC** | `rpc.Server` for contract calls + `Horizon.Server` for balances |
| **Event Streaming** | Custom `useEscrowEvents` hook parsing Soroban contract events |
| **Privacy Telemetry** | Local-only analytics via `localStorage` — zero external tracking |
| **Input Validation** | Client-side Stellar address format validation (G... and C... keys) |
| **Safety Guards** | Confirmation modals for all irreversible actions |

<br/>

## 📁 Project Structure

```
📦 MediTrust
├── 🦀 contracts/
│   ├── treatment-escrow/     # Individual escrow: state machine, auth, tests
│   ├── escrow-factory/       # Factory: deploy clones, cross-contract queries
│   ├── ARCHITECTURE.md       # System architecture documentation
│   └── SECURITY_REVIEW.md    # Security & authorization model
├── ⚛️  src/
│   ├── components/           # Dashboard, EscrowPanel, SendPayment, Claims...
│   ├── hooks/                # useWallet, useEscrowEvents
│   ├── lib/                  # sorobanClient, escrowFactory, treatmentEscrow
│   ├── tests/                # Vitest unit tests (16 tests)
│   ├── utils/                # analytics, validation, error mapping
│   └── index.css             # Aurora dark design tokens
├── 🖼️  assets/                # Logo SVGs (banner + icon)
├── 📸 screenshots/           # App walkthrough screenshots
└── ⚙️  vite.config.ts         # Build & test configuration
```

<br/>

## 🧪 Testing

<table>
<tr>
<td width="50%">

### 🦀 Smart Contract Tests
```bash
cargo test --all
```

```
✅ test_factory_deployment_and_cross_contract_call
✅ test_cannot_initialize_twice
✅ test_cannot_deposit_twice
✅ test_dispute_resolved_to_patient
✅ test_dispute_resolved_to_hospital
✅ test_escrow_full_lifecycle
✅ test_refund_path

Result: 7 passed, 0 failed
```

</td>
<td width="50%">

### ⚛️ Frontend Tests
```bash
npm run test
```

```
✅ errors.test.ts           (5 tests)
✅ useEscrowEvents.test.ts  (6 tests)
✅ components.test.tsx       (5 tests)

Result: 16 passed, 0 failed
```

### 🔨 Build Verification
```bash
npm run build
```

</td>
</tr>
</table>

<br/>

## 🛠 Deployment Guide

<details>
<summary><strong>Step-by-step contract deployment to Stellar Testnet</strong></summary>

#### 1️⃣ Compile WASM
```bash
stellar contract build
```

#### 2️⃣ Install WASM on Testnet
```bash
stellar contract install \
  --network testnet \
  --source-account <your-key> \
  --wasm target/wasm32-unknown-unknown/release/escrow_factory.wasm
```

#### 3️⃣ Deploy Factory Instance
```bash
stellar contract deploy \
  --network testnet \
  --source-account <your-key> \
  --wasm-hash <factory-wasm-hash>
```

#### 4️⃣ Link TreatmentEscrow WASM
```bash
stellar contract invoke \
  --network testnet \
  --source-account <your-key> \
  --id <factory-contract-id> \
  -- set_escrow_wasm \
  --wasm_hash <escrow-wasm-hash>
```

</details>

<br/>

## 📦 Dependencies

| Package | Version | Purpose |
|:---|:---|:---|
| `@stellar/stellar-sdk` | `^16.0.1` | Soroban RPC, XDR serialization, transactions |
| `@creit.tech/stellar-wallets-kit` | `^1.4.1` | Multi-wallet connector |
| `@stellar/freighter-api` | `^2.0.0` | Freighter extension detection |
| `react` | `^18.3.1` | UI framework |
| `vite` | `^5.3.1` | Build tool & dev server |

> **Note:** SDK upgraded from v13 → v16 to fix `Bad union switch: 4` caused by Protocol 21/22 XDR changes on Testnet.

<br/>

## 🗺 Roadmap

| Phase | Feature | Status |
|:---|:---|:---|
| 🟢 | Core escrow (deposit, release, refund, dispute) | ✅ Complete |
| 🟢 | Factory pattern clone deployment | ✅ Complete |
| 🟢 | Multi-wallet integration | ✅ Complete |
| 🟢 | Event-driven activity timeline | ✅ Complete |
| 🟡 | Multi-token collateral (USDC, EURC via SAC) | 🔜 Planned |
| 🟡 | Milestone drawdown schedules | 🔜 Planned |
| 🟡 | Encrypted evidence (IPFS/Arweave) | 🔜 Planned |
| 🟡 | Multisig dispute panels | 🔜 Planned |
| 🟡 | Webhook / email alerts | 🔜 Planned |

<br/>

## 🔍 On-Chain Verification

All transactions are independently auditable on the Stellar Testnet:

<p align="center">
  <a href="https://stellar.expert/explorer/testnet/contract/CAUCNUPYKUHM5OTSR4KJWYP4CFBWUTO5GKBQJY26UOXBUGEF6CAIIABM">
    <img src="https://img.shields.io/badge/View_on-Stellar_Expert-06b6d4?style=for-the-badge&logo=stellar&logoColor=white" alt="Stellar Expert" />
  </a>&nbsp;&nbsp;
  <a href="https://vercel.com/crusheerr/medi-trust-on-chain-medical-escrow-on-stellar-testnet">
    <img src="https://img.shields.io/badge/Live_App-Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
  </a>
</p>

<br/>

## 🤝 Contributing

Contributions are welcome! To get started:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m 'Add amazing feature'`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

<br/>

## 📄 License

This project is licensed under the **Apache License 2.0** — see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  <a href="https://vercel.com/crusheerr/medi-trust-on-chain-medical-escrow-on-stellar-testnet"><strong>🌐 Live App</strong></a> &nbsp;·&nbsp;
  <a href="https://stellar.expert/explorer/testnet/contract/CAUCNUPYKUHM5OTSR4KJWYP4CFBWUTO5GKBQJY26UOXBUGEF6CAIIABM"><strong>🔍 Explorer</strong></a> &nbsp;·&nbsp;
  <a href="https://stellar.org"><strong>⭐ Stellar</strong></a>
</p>

<p align="center">
  <sub>Built with 💜 on <strong>Stellar Soroban</strong> &nbsp;·&nbsp; Deployed on <strong>Vercel</strong> &nbsp;·&nbsp; Apache 2.0 License</sub>
</p>

