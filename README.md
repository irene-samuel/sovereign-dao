# 🟧 **SovereignDAO – Decentralized Governance for Bitcoin Layer 2**

### **Overview**

**SovereignDAO** is a decentralized, on-chain governance framework designed for the **Stacks** blockchain, enabling **Bitcoin holders** to participate in secure, transparent, and democratic decision-making. The protocol introduces a robust model for **proposal voting, fund management, and return distribution**, ensuring alignment with Bitcoin’s core principles of **decentralization, transparency, and censorship resistance**.

Built in **Clarity**, the SovereignDAO smart contract establishes an autonomous governance layer atop Stacks — allowing community members to collectively decide how Bitcoin-secured assets are allocated, managed, and grown over time.

---

## ⚙️ **System Overview**

The **SovereignDAO** protocol facilitates:

* **On-chain governance** for Bitcoin-aligned projects using STX-based voting.
* **Decentralized treasury management**, ensuring transparent fund use.
* **Member representation** via direct voting or delegated participation.
* **Secure proposal lifecycle**, from creation to time-locked execution.
* **Resilient operations** through multi-signature emergency controls.

The system is composed of modular, clearly defined data structures and governance primitives, all enforced through immutable Clarity logic.

---

## 🧩 **Core Capabilities**

| Feature                                | Description                                                                                        |
| -------------------------------------- | -------------------------------------------------------------------------------------------------- |
| **STX-backed Voting**                  | Members vote using their registered voting power, weighted proportionally to their contribution.   |
| **Vote Delegation**                    | Members can delegate voting power to trusted representatives for a fixed duration.                 |
| **Multi-Signature Emergency Controls** | DAO admins can assign emergency operators to pause or resume protocol operations.                  |
| **Configurable Governance Parameters** | All governance parameters (quorum, voting period, fee, etc.) are configurable by DAO consensus.    |
| **Return Distribution**                | Proportional STX returns can be distributed to members based on voting power and proposal success. |
| **Time-Locked Execution**              | Successful proposals are queued for a delay period before funds can be executed.                   |
| **Transparent On-Chain Audits**        | All actions and decisions are permanently recorded on-chain for full traceability.                 |

---

## 🧱 **Contract Architecture**

### **1. Core Contract Variables**

| Variable           | Description                                                      |
| ------------------ | ---------------------------------------------------------------- |
| `dao-admin`        | Principal with top-level administrative privileges.              |
| `treasury-balance` | Current DAO treasury in STX.                                     |
| `emergency-state`  | Boolean flag controlling system pause/resume during emergencies. |
| `dao-parameters`   | Struct defining all governance configuration values.             |

### **2. Key Maps (Data Storage)**

| Map                | Description                                                                          |
| ------------------ | ------------------------------------------------------------------------------------ |
| `members`          | Registry of DAO participants with their voting power, contributions, and timestamps. |
| `proposals`        | Stores all proposals, their metadata, status, and voting tallies.                    |
| `votes`            | Records each member’s individual vote (amount and stance).                           |
| `delegations`      | Tracks vote delegations between members.                                             |
| `return-pools`     | Records proposal-linked return distributions for proportional payouts.               |
| `member-claims`    | Tracks whether members have claimed returns from a specific pool.                    |
| `emergency-admins` | Registry of authorized emergency controllers.                                        |

---

## 🔄 **Lifecycle & Data Flow**

### **1. Member Onboarding**

* Members are registered in the `members` map with assigned `voting-power`.
* This voting power determines their influence on DAO proposals.

### **2. Proposal Creation**

* Any registered member can call `create-proposal`.
* Validation ensures:

  * Proposal amount is within allowed limits.
  * DAO treasury has sufficient funds.
  * Submission fee is paid.

### **3. Voting Phase**

* Begins after a configurable delay (`voting-delay`).
* Members (or their delegates) cast votes directly on-chain.
* Votes are recorded in the `votes` map, weighted by voting power.

### **4. Proposal Execution**

* If quorum and super-majority thresholds are reached:

  * Proposal transitions to “executed” after a time-lock period.
  * Funds are transferred to the specified target address.

### **5. Return Distribution**

* DAO admin can create a `return-pool` linked to a successful proposal.
* Members claim proportional returns based on their voting power using `claim-returns`.
* The contract ensures that each claim is unique and auditable.

### **6. Emergency Controls**

* Emergency admins can toggle the system’s active state using `set-emergency-state`.
* This protects the DAO against unexpected behaviors or malicious proposals.

---

## 🧮 **Key Functions**

| Function                                      | Type      | Description                                         |
| --------------------------------------------- | --------- | --------------------------------------------------- |
| `create-proposal`                             | Public    | Submits a new governance proposal.                  |
| `delegate-votes`                              | Public    | Delegates voting power to another member.           |
| `set-emergency-state`                         | Public    | Activates or deactivates emergency mode.            |
| `create-return-pool`                          | Public    | Initializes a new rewards distribution pool.        |
| `claim-returns`                               | Public    | Allows members to claim their proportional rewards. |
| `update-dao-parameters`                       | Public    | Updates governance parameters (admin-only).         |
| `get-member-info`, `get-proposal-by-id`, etc. | Read-only | Accessor functions for all key data entities.       |

---

## 🧠 **Governance Parameters**

| Parameter             | Default                 | Description                         |
| --------------------- | ----------------------- | ----------------------------------- |
| `proposal-fee`        | `0.1 STX`               | Cost to submit a proposal.          |
| `min-proposal-amount` | `1 STX`                 | Minimum STX request allowed.        |
| `max-proposal-amount` | `1000 STX`              | Maximum STX request allowed.        |
| `voting-delay`        | `100 blocks`            | Blocks to wait before voting opens. |
| `voting-period`       | `144 blocks (~1 day)`   | Duration of voting window.          |
| `timelock-period`     | `72 blocks (~12 hours)` | Delay before execution post-vote.   |
| `quorum-threshold`    | `50%`                   | Minimum participation required.     |
| `super-majority`      | `66.7%`                 | Approval rate required for passage. |

---

## 🛡️ **Security & Audit Principles**

* **Immutable Logic:** Governance actions are recorded and enforced entirely on-chain.
* **Permission Minimization:** Only essential admin and emergency roles exist.
* **Parameter Validation:** All critical updates undergo rigorous validation before application.
* **Delegation Transparency:** Delegated voting power is explicitly visible in `delegations`.
* **Double-Claim Prevention:** Each member’s return claim is individually verified.

---

## 🪙 **Treasury Management**

The DAO treasury represents the collective financial reserve of SovereignDAO.
Funds are:

* Used for **executing approved proposals**.
* Replenished through **proposal fees and investment returns**.
* Distributed **proportionally** through return pools after successful investment cycles.

---

## 🧭 **Design Philosophy**

SovereignDAO is guided by three core principles:

1. **Sovereignty** – Empowering Bitcoin holders with true, on-chain governance rights.
2. **Transparency** – Every proposal, vote, and transaction is permanently verifiable.
3. **Resilience** – Modular governance logic ensures adaptability without compromising decentralization.

---

## 🧾 **License**

This project is licensed under the **MIT License**.
Use, modification, and distribution are permitted with attribution.
