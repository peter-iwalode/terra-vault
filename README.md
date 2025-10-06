# TerraVault Protocol

**Bitcoin-Native Decentralized Carbon Sequestration Registry**

---

### 🪴 Summary

**TerraVault** is a **Bitcoin-secured carbon credit protocol** built on the **Stacks blockchain**.
It enables verified land restoration projects to mint **tokenized carbon credits**, creating a transparent, tamper-proof carbon economy anchored to Bitcoin’s finality and immutability.

Through **authorized oracle verification** and **on-chain insurance mechanisms**, TerraVault ensures that every tokenized credit corresponds to **real, measurable, and insured environmental impact**.

---

## 🌍 System Overview

### Objectives

* **Tokenize verified carbon sequestration** data into fungible, tradeable credits.
* **Anchor environmental integrity** to Bitcoin’s finality via Stacks.
* **Incentivize ecosystem restoration** through verifiable and insurable credit issuance.
* **Protect investors and stewards** via automatic reversal and compensation logic.

### Core Principles

| Principle                      | Description                                                                    |
| ------------------------------ | ------------------------------------------------------------------------------ |
| **Verification Integrity**     | Authorized oracles report verified carbon sequestration or reversal events.    |
| **Transparency**               | All projects, credits, and insurance events are immutably recorded on-chain.   |
| **Insurance-Backed Stability** | Built-in STX-funded insurance pools mitigate carbon reversal losses.           |
| **Bitcoin Anchoring**          | Every state change is ultimately settled to Bitcoin through Stacks’ consensus. |

---

## ⚙️ Contract Architecture

### 1. **Traits**

* `oracle-trait` defines the required interface for verification and reversal reporting oracles.

### 2. **Fungible Token**

* `carbon-credit`: fungible token representing verified tons of CO₂ sequestered (1 ton = 1,000,000 micro-credits).

### 3. **Global Parameters**

| Parameter          | Value     | Description                           |
| ------------------ | --------- | ------------------------------------- |
| `MIN_PROJECT_SIZE` | 1,000 m²  | Minimum eligible land area.           |
| `INSURANCE_RATE`   | 10%       | Insurance coverage ratio per project. |
| `CREDITS_PER_TON`  | 1,000,000 | Credit units per ton of CO₂.          |

---

## 🧩 Contract Components

### 1. **Project Registry**

Tracks all registered sequestration projects and their metadata:

* Geographic coordinates (`lat-min`, `lat-max`, `lon-min`, `lon-max`)
* Ecosystem type (`forest`, `wetland`, etc.)
* Area and status
* Credits minted and insurance coverage

### 2. **Authorized Oracles**

Maintains a whitelist of principals permitted to verify sequestration data or report reversals.
Only the **contract admin** can authorize or revoke oracles.

### 3. **Insurance Pools**

Each project has its own **STX-based insurance pool**, funded by contributors.
This pool:

* Accumulates STX contributions
* Tracks total coverage and contributors
* Pays compensation on verified reversal events

### 4. **Reversal Mechanism**

When an oracle reports a **carbon reversal event** (e.g., wildfire, illegal logging):

* Credits are burned from circulation.
* Insurance pool compensates the project owner.
* Reversal is recorded immutably for transparency.

---

## 🔄 Data Flow Overview

1. **Project Registration**
   Land steward submits project metadata → Contract assigns new `project-id` and stores coordinates and parameters.

2. **Oracle Verification**
   Authorized oracle validates satellite or sensor data → Invokes `verify-and-mint()` to issue new `carbon-credit` tokens to the project owner.

3. **Credit Lifecycle**

   * Credits are **transferable** between principals.
   * Owners can **trade, retire, or stake** credits off-chain in DeFi systems.

4. **Insurance Contribution**
   Contributors deposit STX into project insurance pools → Coverage amount updated and stored on-chain.

5. **Reversal Handling**
   Oracle reports reversal → Credits burned, pool disburses compensation, and event logged in `reversal-events`.

---

## 📜 Key Public Functions

| Function                                          | Purpose                                              |
| ------------------------------------------------- | ---------------------------------------------------- |
| `register-project(...)`                           | Registers a new sequestration project.               |
| `verify-and-mint(project-id, carbon-tons)`        | Mints verified credits after oracle approval.        |
| `transfer-credits(amount, recipient)`             | Transfers credits between principals.                |
| `contribute-to-insurance(project-id, stx-amount)` | Adds STX to a project’s insurance pool.              |
| `report-reversal(project-id, carbon-tons-lost)`   | Reports carbon loss event and triggers compensation. |
| `authorize-oracle(oracle)`                        | Grants verification privileges.                      |
| `revoke-oracle(oracle)`                           | Removes oracle from authorized list.                 |

---

## 📊 Read-Only Views

| Function                                 | Output                                                            |
| ---------------------------------------- | ----------------------------------------------------------------- |
| `get-project(project-id)`                | Returns project details.                                          |
| `get-user-balance(user)`                 | Returns total carbon credits held by user.                        |
| `get-project-credits(project-id, owner)` | Returns user’s credits for a specific project.                    |
| `get-insurance-pool(project-id)`         | Returns insurance pool data.                                      |
| `get-reversal-event(project-id)`         | Returns details of any recorded reversal event.                   |
| `get-contract-stats()`                   | Returns global protocol metrics (projects, credits, pool totals). |

---

## 🧱 Contract Roles

| Role                      | Privileges                                                           |
| ------------------------- | -------------------------------------------------------------------- |
| **Contract Admin**        | Authorize/revoke oracles, update global parameters.                  |
| **Land Steward**          | Register projects, receive minted credits, and manage project state. |
| **Oracle**                | Verify sequestration or reversal events.                             |
| **Insurance Contributor** | Fund insurance pools for risk coverage and stability.                |

---

## 🔐 Security Considerations

* **Admin Lockdown:** Only the contract admin can authorize oracles.
* **Immutable Records:** All verifications and reversals are stored permanently.
* **Insurance Integrity:** Coverage and reversal claims are single-use, preventing double-compensation.
* **Bitcoin Settlement:** All Stacks transactions settle to Bitcoin, ensuring irreversibility.

---

## 🧭 Future Extensions

* **Oracle DAO Governance:** Decentralized oracle management through staking and slashing.
* **Dynamic Risk Pricing:** Machine learning-based premium adjustments.
* **DeFi Integration:** Collateralization of carbon credits in on-chain markets.
* **Cross-Chain Bridging:** ERC-20 or BRC-20 representations for broader liquidity.

---

## 🧪 Deployment Notes

**Suggested Test Parameters:**

* Localnet testing with mock oracles.
* Validate coordinate range enforcement using `validate-coordinates`.
* Simulate reversal compensation via controlled insurance pool values.

---

### License

This project is licensed under the **MIT License**.
Use, modify, and build upon it freely with attribution.
