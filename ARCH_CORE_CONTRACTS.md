# Arch Protocol — Core Smart Contracts

## The Problem

Today, gaining diversified exposure to crypto markets is painful. An investor who wants exposure to, say, the top 10 DeFi tokens must open accounts on multiple exchanges, execute dozens of trades, manually track each position, rebalance periodically, and manage the security of each individual asset. This is the equivalent of asking someone to buy 500 individual stocks just to get the returns of an S&P 500 index fund.

In traditional finance, this problem was solved decades ago: index funds and ETFs package diversified exposure into a single, simple instrument. In crypto, that infrastructure doesn't exist yet — at least not in a way that is truly decentralized, transparent, and trustless.

**Arch builds that infrastructure.**

---

## What Arch Does

Arch creates **tokenized index products** — single tokens that represent diversified portfolios of crypto assets. We call them **Chambers**.

When you hold a Chamber token, you hold a claim on a precise basket of underlying assets. Not a synthetic derivative. Not a promise from a company. The actual assets, sitting in a smart contract on the blockchain, verifiable by anyone in real time.

Think of it as a crypto ETF that runs itself — no fund administrator, no custodian bank, no back-office operations. Just code enforcing the rules that traditional finance needs entire institutions to guarantee.

---

## How Chambers Work

A Chamber is a smart contract that serves a dual purpose: it is both the **fund** (holding the underlying assets) and the **share** (a tradeable token representing ownership in that fund). These two functions — custody and representation — live in the same contract, eliminating the layers of intermediaries that exist in traditional finance.

```
  ┌─────────────────────────────────────────────────────┐
  │                                                     │
  │                    CHAMBER                           │
  │              "ARCH DeFi Index"                       │
  │                                                     │
  │   ┌───────────────────────────────────────────┐     │
  │   │           TOKEN LAYER (ERC20)             │     │
  │   │                                           │     │
  │   │  Tradeable on any exchange                │     │
  │   │  Held in any wallet                       │     │
  │   │  Composable with all of DeFi              │     │
  │   └───────────────────────────────────────────┘     │
  │                                                     │
  │   ┌───────────────────────────────────────────┐     │
  │   │            VAULT LAYER                    │     │
  │   │                                           │     │
  │   │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐     │     │
  │   │  │ ETH  │ │ AAVE │ │ UNI  │ │ LINK │     │     │
  │   │  │ 30%  │ │ 25%  │ │ 25%  │ │ 20%  │     │     │
  │   │  └──────┘ └──────┘ └──────┘ └──────┘     │     │
  │   │                                           │     │
  │   │  Every token in circulation is backed     │     │
  │   │  by exactly these proportions             │     │
  │   └───────────────────────────────────────────┘     │
  │                                                     │
  └─────────────────────────────────────────────────────┘
```

This is fundamentally different from how traditional funds work. In a traditional ETF, the shares trade on an exchange, the assets sit in a custodian bank, the fund administrator tracks the NAV, an authorized participant handles creation and redemption, and an auditor verifies everything quarterly. Each of these entities adds cost, delay, and — critically — a point of trust that can fail.

In a Chamber, **the smart contract is all of these entities at once**. The assets are always where they should be because the code makes it mathematically impossible for them to be anywhere else.

---

## Protocol Architecture

Arch's smart contracts follow a **modular, permission-layered architecture**. At the top sits the **ChamberGod** — the protocol registry that creates new Chambers and acts as the first line of defense by approving which operational contracts and external protocols are trusted. Below it, each **Chamber** operates as an independent, self-custodying vault with its own access control layer. The Chambers are operated by **Wizards** — specialized contracts with narrowly scoped permissions that perform specific operations.

```mermaid
graph TB
    subgraph Protocol Registry
        CG["<b>ChamberGod</b><br/>Creates Chambers<br/>Approves Wizards globally<br/>Maintains trusted protocol allowlist"]
    end

    subgraph Chambers
        CA["<b>Chamber A</b><br/>ERC20 Token + Vault<br/>Independent access control"]
        CB["<b>Chamber B</b><br/>ERC20 Token + Vault<br/>Independent access control"]
    end

    subgraph Wizards
        IW["<b>Issuer Wizard</b><br/><i>The Teller</i><br/>Mint & Redeem tokens<br/>Cannot move assets to<br/>arbitrary addresses"]
        RW["<b>Rebalance Wizard</b><br/><i>The Trader</i><br/>Swap constituents through<br/>approved exchanges<br/>Cannot send assets to<br/>arbitrary addresses"]
        SW["<b>Streaming Fee Wizard</b><br/><i>The Accountant</i><br/>Collect transparent fees<br/>over time<br/>Cannot move assets to<br/>arbitrary addresses"]
    end

    subgraph External Protocols
        DEX["<b>Decentralized Exchanges & DeFi Protocols</b><br/>Only protocols passing BOTH gates:<br/>1. ChamberGod approval<br/>2. Chamber-level approval"]
    end

    CG -->|"validates & registers"| CA
    CG -->|"validates & registers"| CB
    IW -->|"mint / burn / lock"| CA
    RW -->|"trade / rebalance"| CA
    SW -->|"collect fees"| CA
    IW -->|"mint / burn / lock"| CB
    RW -->|"trade / rebalance"| CB
    SW -->|"collect fees"| CB
    RW -->|"executes trades through<br/>approved protocols"| DEX

    style CG fill:#1a1a2e,stroke:#e94560,color:#fff
    style CA fill:#16213e,stroke:#0f3460,color:#fff
    style CB fill:#16213e,stroke:#0f3460,color:#fff
    style IW fill:#0f3460,stroke:#53354a,color:#fff
    style RW fill:#0f3460,stroke:#53354a,color:#fff
    style SW fill:#0f3460,stroke:#53354a,color:#fff
    style DEX fill:#2c2c54,stroke:#474787,color:#fff
```

The critical insight is what Wizards **cannot** do. The Rebalance Wizard can swap ETH for AAVE through an approved exchange — but it cannot send ETH to someone's personal wallet. The Issuer Wizard can mint tokens to a user who deposited assets — but it cannot mint tokens out of thin air. The Fee Wizard can collect a management fee — but only up to a hard-coded maximum that can never be raised.

These constraints are not policies. They are mathematical guarantees enforced by the smart contract code. A rogue manager cannot override them any more than they can override the laws of arithmetic.

---

## End-to-End Flow

The following diagram shows the complete lifecycle of a Chamber token — from creation to minting, rebalancing, fee collection, and redemption. Every arrow represents an on-chain transaction enforced by smart contract logic.

```mermaid
flowchart TD
    START(["🏗️ <b>CHAMBER CREATION</b><br/>ChamberGod deploys a new Chamber<br/>with initial constituents, quantities,<br/>approved Wizards, and Managers"])
    START --> LIVE["Chamber is live on-chain<br/>Ready to accept deposits"]

    LIVE --> MINT_START

    subgraph MINT ["<b>MINTING — User enters the index</b>"]
        direction TB
        MINT_START["User wants to acquire<br/>Chamber tokens"]
        MINT_CALC["IssuerWizard calculates exact<br/>amounts of each constituent needed<br/><i>(rounded up to protect the vault)</i>"]
        MINT_LOCK["Chamber LOCKS<br/><i>No other operations allowed</i>"]
        MINT_TOKENS["Chamber mints new tokens<br/>directly to the user's wallet"]
        MINT_TRANSFER["Each constituent asset is<br/>transferred from the user<br/>into the Chamber vault"]
        MINT_UNLOCK["Chamber UNLOCKS"]
        MINT_DONE["✅ User holds Chamber tokens<br/>Vault holds the backing assets"]

        MINT_START --> MINT_CALC --> MINT_LOCK --> MINT_TOKENS --> MINT_TRANSFER --> MINT_UNLOCK --> MINT_DONE
    end

    MINT_DONE --> HOLD["User holds Chamber tokens<br/>Freely tradeable, transferable,<br/>composable with all of DeFi"]

    HOLD --> REBALANCE_START
    HOLD --> FEE_START
    HOLD --> REDEEM_START

    subgraph REBALANCE ["<b>REBALANCING — Manager adjusts the portfolio</b>"]
        direction TB
        REBALANCE_START["Manager submits a batch<br/>of trade instructions"]
        REBALANCE_VALIDATE["For each trade:<br/>✓ Caller is an authorized Manager<br/>✓ Sell token is a current constituent<br/>✓ Chamber has sufficient balance<br/>✓ Minimum output is specified"]
        REBALANCE_GATE["Double-gate check:<br/>Target exchange must be approved<br/>by BOTH ChamberGod AND Chamber"]
        REBALANCE_TRADE["Chamber executes the swap<br/>through the approved exchange"]
        REBALANCE_VERIFY["Post-trade verification:<br/>✓ Received amount ≥ minimum<br/>✓ Leftover approvals cleared<br/>✓ New constituent added if needed<br/>✓ Depleted constituent removed"]
        REBALANCE_UPDATE["Chamber recalculates all<br/>per-token quantities based<br/>on new balances"]
        REBALANCE_DONE["✅ Portfolio rebalanced<br/>All holders benefit automatically"]

        REBALANCE_START --> REBALANCE_VALIDATE --> REBALANCE_GATE --> REBALANCE_TRADE --> REBALANCE_VERIFY --> REBALANCE_UPDATE --> REBALANCE_DONE
    end

    subgraph FEES ["<b>FEE COLLECTION — Transparent management fee</b>"]
        direction TB
        FEE_START["Anyone triggers<br/>fee collection"]
        FEE_CALC["StreamingFeeWizard calculates<br/>accrued fee since last collection<br/><i>annualized % × time elapsed</i>"]
        FEE_MINT["New Chamber tokens minted<br/>to the fee recipient<br/><i>(proportional dilution,<br/>same as traditional fund fees)</i>"]
        FEE_UPDATE["Chamber recalculates<br/>per-token quantities"]
        FEE_DONE["✅ Fee collected<br/>Fully transparent on-chain"]

        FEE_START --> FEE_CALC --> FEE_MINT --> FEE_UPDATE --> FEE_DONE
    end

    subgraph REDEEM ["<b>REDEMPTION — User exits the index</b>"]
        direction TB
        REDEEM_START["User wants to exit<br/>and recover underlying assets"]
        REDEEM_LOCK["Chamber LOCKS"]
        REDEEM_BURN["Chamber tokens burned<br/>from the user's wallet"]
        REDEEM_CALC["Proportional share of each<br/>constituent calculated<br/><i>(rounded down to protect the vault)</i>"]
        REDEEM_TRANSFER["Each constituent asset<br/>transferred from the Chamber<br/>vault to the user's wallet"]
        REDEEM_UNLOCK["Chamber UNLOCKS"]
        REDEEM_DONE["✅ User receives underlying assets<br/>No approval needed, no waiting period"]

        REDEEM_START --> REDEEM_LOCK --> REDEEM_BURN --> REDEEM_CALC --> REDEEM_TRANSFER --> REDEEM_UNLOCK --> REDEEM_DONE
    end

    style START fill:#e94560,stroke:#1a1a2e,color:#fff
    style LIVE fill:#1a1a2e,stroke:#e94560,color:#fff
    style HOLD fill:#1a1a2e,stroke:#0f3460,color:#fff
    style MINT_DONE fill:#2d6a4f,stroke:#1b4332,color:#fff
    style REBALANCE_DONE fill:#2d6a4f,stroke:#1b4332,color:#fff
    style FEE_DONE fill:#2d6a4f,stroke:#1b4332,color:#fff
    style REDEEM_DONE fill:#2d6a4f,stroke:#1b4332,color:#fff
```

Every single step in this flow is **atomic** — it either completes fully or doesn't happen at all. There is no intermediate state where user funds are in limbo or the vault is partially collateralized.

---

## Inside a Rebalance Trade

The rebalancing process deserves a closer look because it is where the protocol's security model faces its most demanding test: the Chamber must send assets to an external protocol and trust that it gets something back. Arch handles this through a tightly controlled sequence where the Chamber never gives up more control than absolutely necessary, and verifies every outcome before committing.

Imagine a scenario where the portfolio manager decides to reduce the ETH allocation and increase AAVE exposure. Here is exactly what happens on-chain:

```mermaid
sequenceDiagram
    participant M as Portfolio Manager
    participant RW as Rebalance Wizard
    participant C as Chamber Vault
    participant DEX as Approved DEX

    Note over M,DEX: Manager initiates a rebalance: sell ETH, buy AAVE

    M->>RW: Submit trade instructions<br/>(sell 10 ETH, buy AAVE,<br/>minimum 320 AAVE)

    Note over RW: VALIDATION PHASE
    RW->>RW: ✓ Caller is authorized Manager
    RW->>RW: ✓ ETH is a current constituent
    RW->>RW: ✓ Chamber holds ≥ 10 ETH
    RW->>RW: ✓ Sell ≠ Buy token
    RW->>RW: ✓ Min buy quantity > 0

    alt AAVE is not yet a constituent
        RW->>C: Add AAVE as new constituent
    end

    Note over RW,C: EXECUTION PHASE
    RW->>C: Execute trade

    Note over C: DOUBLE-GATE CHECK
    C->>C: ✓ DEX is allowed in ChamberGod
    C->>C: ✓ DEX is allowed in this Chamber
    C->>C: ✓ Target is not the Chamber itself

    C->>C: Record AAVE balance before trade
    C->>DEX: Approve exactly 10 ETH
    C->>DEX: Execute swap (low-level call)
    DEX-->>C: AAVE tokens arrive

    Note over C: VERIFICATION PHASE
    C->>C: Record AAVE balance after trade
    C->>C: ✓ Received ≥ 320 AAVE (minimum)
    C->>C: Revoke any leftover ETH approval

    alt ETH fully depleted
        RW->>C: Remove ETH from constituents
    end

    Note over C: QUANTITY UPDATE
    RW->>C: Recalculate all per-token quantities
    C->>C: For each constituent:<br/>new quantity = balance / total supply

    Note over M,DEX: ✅ Rebalance complete — all holders<br/>now have updated exposure automatically
```

Three things make this flow fundamentally secure:

**The Chamber controls the money, not the Wizard.** The Rebalance Wizard tells the Chamber *what* to trade, but the Chamber itself executes the swap, checks the result, and manages approvals. The Wizard never holds or touches user assets directly.

**Approvals are surgical and temporary.** The Chamber approves exactly the amount needed for the trade — not a penny more — and revokes any unused approval immediately after. There is no window where a malicious exchange could drain additional funds through a lingering allowance.

**Verification is non-negotiable.** The Chamber compares its token balance before and after the trade. If the received amount falls short of the specified minimum — for any reason — the entire transaction reverts. The manager sets this minimum based on current market prices, creating a hard floor that protects against slippage, front-running, and exchange manipulation.

---

## Security as Architecture

Arch does not treat security as a checklist of best practices. It is built into the structural design of every contract interaction. The core philosophy is **defense in depth** — multiple independent layers that each provide protection, so that no single failure can compromise user funds.

### The Double-Gate System

Every external protocol that touches user assets must be approved twice, by two independent authorities:

```mermaid
flowchart LR
    REQ["External protocol<br/>requests access"] --> G1{"<b>GATE 1</b><br/>ChamberGod<br/>approval?"}
    G1 -->|"No"| DENY1["❌ Rejected"]
    G1 -->|"Yes"| G2{"<b>GATE 2</b><br/>Chamber-level<br/>approval?"}
    G2 -->|"No"| DENY2["❌ Rejected"]
    G2 -->|"Yes"| ALLOW["✅ Interaction<br/>allowed"]

    style DENY1 fill:#c0392b,stroke:#922b21,color:#fff
    style DENY2 fill:#c0392b,stroke:#922b21,color:#fff
    style ALLOW fill:#27ae60,stroke:#1e8449,color:#fff
    style G1 fill:#2c3e50,stroke:#1a252f,color:#fff
    style G2 fill:#2c3e50,stroke:#1a252f,color:#fff
```

This means that even if a manager's keys are compromised, the attacker can only interact with contracts that were already approved at the protocol level. And if the protocol-level registry is somehow compromised, individual Chambers still maintain their own independent allowlists.

### Permission Hierarchy

The protocol enforces a strict hierarchy where each role has narrowly scoped capabilities and no single role can unilaterally compromise the system:

```mermaid
graph TD
    OWNER["<b>OWNER</b><br/>Protocol Governance<br/><i>Can appoint / remove Managers</i>"]
    MANAGER["<b>MANAGERS</b><br/>Portfolio Operations<br/><i>Can attach/detach Wizards (must be pre-approved)<br/>Can allowlist external protocols (must be pre-approved)<br/>Can execute rebalances (swap-only, no withdrawals)<br/>Can adjust fee parameters (within hard caps)</i>"]
    WIZARD["<b>WIZARDS</b><br/>Automated Contracts<br/><i>Can mint/burn tokens (only through defined flows)<br/>Can add/remove constituents (only during rebalances)<br/>Can execute trades (only to allowlisted targets)<br/>Can lock/unlock Chambers (reentrancy protection)</i>"]

    OWNER --> MANAGER --> WIZARD

    style OWNER fill:#1a1a2e,stroke:#e94560,color:#fff
    style MANAGER fill:#16213e,stroke:#0f3460,color:#fff
    style WIZARD fill:#0f3460,stroke:#53354a,color:#fff
```

Managers cannot withdraw funds. Wizards cannot change permissions. Even the Owner cannot directly move assets held inside a Chamber.

### Operation Locking

During sensitive operations like minting or redeeming, the Chamber enters a **locked state**. While locked, no other operation can execute against the Chamber — not even from authorized Wizards. This eliminates an entire class of attacks where malicious contracts try to manipulate state during a transaction by making recursive calls back into the system.

### Precision Mathematics

Financial rounding errors, when exploited at scale, can drain funds from a protocol. Arch eliminates this attack vector entirely through **directional rounding**:

When **depositing**, the required amounts are always rounded **up** — the user deposits a fraction more than the theoretical minimum. When **withdrawing**, the received amounts are always rounded **down** — the user receives a fraction less than the theoretical maximum.

This creates a one-way ratchet where the vault always retains a microscopic surplus. Across millions of transactions, the protocol remains perpetually solvent while the per-transaction difference is negligible to the user.

### Post-Trade Verification

Every trade executed during rebalancing goes through a verification step after completion. The Chamber independently checks that the amount of tokens received meets the minimum threshold specified by the manager. If the exchange returned fewer tokens than expected — whether due to market movement, slippage, or a malicious exchange — the entire transaction reverts. Additionally, any leftover token approvals are automatically cleared after each trade, preventing residual permissions from being exploited later.

---

## Why This Matters

The combination of self-custody, permissionless access, and transparent on-chain execution means that Arch can offer something that no traditional financial product can: **a fund that requires zero trust in its operator**.

Users don't need to trust that Arch is solvent — they can verify it on-chain. They don't need to trust that fees are fair — they can read the fee parameters from the contract. They don't need to trust that their redemption will be honored — the smart contract guarantees it mathematically.

This isn't just a better version of existing crypto index products. It is a new primitive for decentralized asset management — one that can serve as the foundation for an entire ecosystem of structured financial products, from simple market-cap indices to sophisticated multi-strategy portfolios.

---

## Integration Points

> The Core Contracts expose clearly defined interfaces that the rest of the Arch stack connects to. The **Backend** orchestrates rebalancing logic and fee collection timing. The **Frontend** reads Chamber composition and guides users through minting and redemption. The **Peripheral Contracts** extend core functionality with price feeds, automated strategies, and cross-protocol integrations. Each of these layers is documented in its own companion brief — together, they form the complete picture of how Arch operates end-to-end.

---

<!--
COMPANION BLURB INSTRUCTIONS

This document is part of a series of briefs that together describe the full Arch Protocol stack.
When writing a companion blurb (Peripheral Contracts, Backend, or Frontend), follow these guidelines:

1. TONE & FORMAT: Match the narrative style of this document — technical but accessible to
   non-crypto-native readers (VC audience). Use Mermaid diagrams (flowchart, sequence, graph)
   with the same dark color palette (fill:#1a1a2e, #16213e, #0f3460, #e94560, #2d6a4f).

2. CONNECT TO CORE: Reference the core contracts by name (ChamberGod, Chamber, IssuerWizard,
   RebalanceWizard, StreamingFeeWizard). Show how the new layer calls or extends them.
   Use the Integration Points section above as the handoff.

3. STRUCTURE: Follow the same pattern:
   - The Problem (what gap this layer fills)
   - What It Does (narrative explanation)
   - How It Works (with diagrams)
   - Security considerations specific to this layer
   - Integration Points (connecting back to Core and forward to the next blurb)

4. CORE INTERFACES TO REFERENCE:
   - User entry:     IssuerWizard.issue() / IssuerWizard.redeem()
   - Management:     RebalanceWizard.rebalance()
   - Fees:           StreamingFeeWizard.collectStreamingFee() / update*()
   - Trade exec:     Chamber.executeTrade()
   - Read-only:      Chamber.getConstituentsAddresses() / getQuantities() / getConstituentQuantity()
   - Registry:       ChamberGod.getChambers() / getWizards() / isChamber() / isWizard()

5. DIAGRAM TYPES USED SO FAR:
   - graph TB (architecture overview)
   - flowchart TD (end-to-end flow, double-gate)
   - sequenceDiagram (rebalance trade detail)
   - ASCII art (chamber structure)

Planned companion briefs:
- ARCH_PERIPHERAL_CONTRACTS.md — Price feeds, trade adapters, automated strategies
- ARCH_BACKEND.md — Off-chain orchestration, rebalance scheduling, monitoring
- ARCH_FRONTEND.md — User-facing application, wallet interactions, portfolio visualization
-->
