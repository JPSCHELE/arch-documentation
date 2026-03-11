# Arch Protocol — Smart Contracts

# Part I: Core Contracts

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

---

# Part II: Peripheral Contracts

## The Onboarding Problem

The Core Contracts define how Chambers work — minting, redeeming, rebalancing, and fee collection. But they impose a strict requirement: to mint Chamber tokens, a user must deliver the exact basket of constituent assets in the exact proportions. If a Chamber holds four tokens at specific weights, the user must show up with all four, in the right amounts, already in their wallet.

In practice, users hold a single asset — USDC, ETH, or the native chain token. Asking them to manually acquire five different tokens, calculate the precise quantities, approve each one, and then call the IssuerWizard is not a realistic onboarding path. It transforms a simple investment decision into a multi-step trading operation that most users will abandon.

The same friction exists on the way out. Redeeming Chamber tokens returns the raw constituent basket — a handful of different tokens that the user then needs to individually swap back into the asset they actually want.

**The Peripheral Contracts eliminate this friction.** They sit between the user and the Core, transforming a single-token intent into the multi-token reality that the protocol requires.

---

## What the Peripherals Do

Arch's peripheral layer provides two contracts that serve distinct but complementary roles:

**TradeIssuerV2** is the primary entry and exit point for Chamber tokens. It accepts a single base token from the user, swaps it into every constituent the Chamber requires, mints the Chamber tokens, and delivers them — all in one atomic transaction. On the way out, it does the reverse: burns the Chamber tokens, receives the constituent basket, swaps everything back into the user's preferred token, and returns it. The user never touches the individual constituents.

**ArchNexus** is a general-purpose swap router. It chains arbitrary token swaps through whitelisted DEXs and Archemist contracts, handling multi-hop routes and native token wrapping. While TradeIssuerV2 is Chamber-aware, ArchNexus is protocol-agnostic — it can route any token to any other token, making it useful for broader integrations across the Arch ecosystem, including entry and exit flows through Archemist vaults.

```
  ┌─────────────────────────────────────────────────────────────┐
  │                     USER PERSPECTIVE                        │
  │                                                             │
  │   "I have USDC. I want the Arch DeFi Index."               │
  │                                                             │
  │   ┌──────────┐    ┌────────────────┐    ┌──────────────┐   │
  │   │          │    │                │    │              │   │
  │   │   USDC   │───>│ TradeIssuerV2  │───>│  ARCH DeFi   │   │
  │   │          │    │                │    │  Index Token  │   │
  │   └──────────┘    │  Swaps USDC    │    └──────────────┘   │
  │                   │  into ETH,     │                       │
  │                   │  AAVE, UNI,    │                       │
  │                   │  LINK...       │                       │
  │                   │  then mints    │                       │
  │                   └────────────────┘                       │
  │                                                             │
  │   One transaction. One approval. One token in, one out.     │
  └─────────────────────────────────────────────────────────────┘
```

Together, these two contracts turn the Core's precise, constituent-level operations into a seamless single-asset experience.

---

## How They Work

### TradeIssuerV2 — The Chamber Gateway

TradeIssuerV2 orchestrates the entire mint and redeem lifecycle in a single atomic transaction. The caller provides a set of **ContractCallInstructions** — a sequence of swap operations, each targeting a whitelisted DEX — along with the Chamber address, the IssuerWizard, and slippage parameters.

```mermaid
sequenceDiagram
    participant U as User
    participant TI as TradeIssuerV2
    participant DEX as Whitelisted DEXs
    participant IW as IssuerWizard
    participant C as Chamber

    Note over U,C: MINT FLOW — User enters with a single token

    U->>TI: mintChamberFromToken()<br/>(USDC, swap instructions,<br/>max pay amount)

    Note over TI: Record USDC balance before

    loop For each swap instruction
        TI->>TI: Validate target is whitelisted
        TI->>DEX: Execute swap (e.g. USDC → ETH)
        DEX-->>TI: Constituent tokens arrive
        TI->>TI: Verify received ≥ minBuyAmount
    end

    Note over TI: All constituents acquired

    TI->>IW: getConstituentsQuantitiesForIssuance()
    IW-->>TI: Required amounts for each constituent
    TI->>TI: Validate balances ≥ required amounts
    TI->>TI: Approve constituents to IssuerWizard

    TI->>IW: issue(chamber, mintAmount)
    IW->>C: Mint tokens + transfer constituents
    C-->>U: Chamber tokens delivered

    Note over TI: Record USDC balance after
    TI->>TI: Calculate USDC consumed
    TI->>TI: Verify consumed ≤ maxPayAmount
    TI-->>U: Return unused USDC

    Note over U,C: One transaction. Atomic.
```

The redeem flow mirrors this exactly in reverse:

```mermaid
sequenceDiagram
    participant U as User
    participant TI as TradeIssuerV2
    participant IW as IssuerWizard
    participant C as Chamber
    participant DEX as Whitelisted DEXs

    Note over U,C: REDEEM FLOW — User exits to a single token

    U->>TI: redeemChamberToToken()<br/>(Chamber tokens, swap instructions,<br/>min receive amount)

    TI->>IW: redeem(chamber, redeemAmount)
    IW->>C: Burn tokens
    C-->>TI: Constituent basket delivered

    loop For each swap instruction
        TI->>TI: Validate target is whitelisted
        TI->>DEX: Execute swap (e.g. ETH → USDC)
        DEX-->>TI: Base token accumulates
        TI->>TI: Verify received ≥ minBuyAmount
    end

    TI->>TI: Verify total USDC ≥ minReceiveAmount
    TI-->>U: Deliver USDC

    Note over U,C: One transaction. Atomic.
```

Both mint and redeem functions have native token variants (`mintChamberFromNativeToken`, `redeemChamberToNativeToken`) that automatically wrap incoming ETH to WETH before execution and unwrap leftover WETH back to ETH before returning it to the user.

### ArchNexus — The Universal Swap Router

ArchNexus provides a simpler but more general capability: chain any sequence of token swaps through whitelisted targets, without any knowledge of Chambers or constituent baskets.

```mermaid
flowchart TD
    START["User calls executeCalls()<br/>with base token + instructions"]

    START --> VALIDATE["Validate inputs<br/>baseAmount > 0<br/>baseToken ≠ finalToken<br/>instructions not empty"]

    VALIDATE --> TRANSFER["Transfer base token<br/>from user"]

    TRANSFER --> LOOP

    subgraph LOOP ["Execute instruction chain"]
        direction TB
        I1["Instruction 1<br/>WETH → AEDY<br/><i>via Archemist</i>"]
        I2["Instruction 2<br/>AEDY → ADDY<br/><i>via Archemist</i>"]
        I3["Instruction N<br/>..."]

        I1 --> I2 --> I3
    end

    LOOP --> CHECK{"isNativeToken?"}
    CHECK -->|"Yes"| UNWRAP["Unwrap WETH → ETH<br/>Send to user"]
    CHECK -->|"No"| SEND["Transfer final token<br/>to user"]

    UNWRAP --> DONE["Verify ≥ minFinalAmount"]
    SEND --> DONE

    style START fill:#1a1a2e,stroke:#e94560,color:#fff
    style VALIDATE fill:#16213e,stroke:#0f3460,color:#fff
    style TRANSFER fill:#16213e,stroke:#0f3460,color:#fff
    style CHECK fill:#0f3460,stroke:#53354a,color:#fff
    style UNWRAP fill:#2d6a4f,stroke:#1b4332,color:#fff
    style SEND fill:#2d6a4f,stroke:#1b4332,color:#fff
    style DONE fill:#2d6a4f,stroke:#1b4332,color:#fff
```

ArchNexus is particularly useful for routing through **Archemist** contracts — Arch's standalone swap primitives that handle deposit/withdraw operations for specific token pairs. By chaining multiple Archemist hops, ArchNexus can build complex routes that bridge across different Arch products.

---

## How the Peripherals Connect to the Core

The peripheral contracts are consumers of the Core's public interfaces. They do not hold special privileges — they interact with Chambers and Wizards exactly the same way any external contract would.

```mermaid
graph TB
    subgraph User Layer
        USER["User"]
    end

    subgraph Peripheral Contracts
        TI["<b>TradeIssuerV2</b><br/>Chamber mint/redeem<br/>from single token"]
        AN["<b>ArchNexus</b><br/>General-purpose<br/>swap routing"]
    end

    subgraph Core Contracts
        IW["<b>IssuerWizard</b><br/>issue() / redeem()<br/>getConstituentsQuantities<br/>ForIssuance()"]
        C["<b>Chamber</b><br/>ERC20 + Vault<br/>getConstituentsAddresses()<br/>getQuantities()"]
        CG["<b>ChamberGod</b><br/>Protocol Registry"]
    end

    subgraph External
        DEX["<b>Whitelisted DEXs</b><br/>& Archemist Contracts"]
    end

    USER -->|"single token"| TI
    USER -->|"any token"| AN
    TI -->|"issue() / redeem()"| IW
    IW -->|"mint / burn / transfer"| C
    TI -->|"swap instructions"| DEX
    AN -->|"swap instructions"| DEX
    C -.->|"registered in"| CG

    style USER fill:#e94560,stroke:#1a1a2e,color:#fff
    style TI fill:#0f3460,stroke:#53354a,color:#fff
    style AN fill:#0f3460,stroke:#53354a,color:#fff
    style IW fill:#16213e,stroke:#0f3460,color:#fff
    style C fill:#16213e,stroke:#0f3460,color:#fff
    style CG fill:#1a1a2e,stroke:#e94560,color:#fff
    style DEX fill:#2c2c54,stroke:#474787,color:#fff
```

The key integration points:

| Peripheral | Core Interface | Purpose |
|---|---|---|
| TradeIssuerV2 | `IIssuerWizard.issue()` | Mint Chamber tokens after assembling constituents |
| TradeIssuerV2 | `IIssuerWizard.redeem()` | Burn Chamber tokens to receive constituent basket |
| TradeIssuerV2 | `IIssuerWizard.getConstituentsQuantitiesForIssuance()` | Calculate exact constituent amounts needed |
| ArchNexus | *(none — protocol-agnostic)* | Routes through Archemist and DEXs independently |

TradeIssuerV2 relies on the Core's guarantees: the IssuerWizard's atomic mint/burn, the Chamber's locking mechanism, and the constituent quantity calculations with directional rounding. It does not replicate any of this logic — it delegates entirely to the Core and focuses solely on the swap orchestration layer.

---

## Security at the Peripheral Layer

The peripherals operate in a fundamentally different threat environment than the Core. They hold user funds transiently — only for the duration of a single transaction — but during that window, they must prevent loss from malicious swap targets, sandwich attacks, and reentrancy.

### The Target Allowlist

Both contracts maintain an owner-controlled allowlist of approved swap targets. Every low-level call goes through a validation gate before execution:

```mermaid
flowchart LR
    CALL["Swap instruction<br/>targets DEX X"] --> CHECK{"Is DEX X in<br/>the allowlist?"}
    CHECK -->|"No"| REVERT["Revert:<br/>InvalidTarget"]
    CHECK -->|"Yes"| EXEC["Execute swap<br/>via low-level call"]
    EXEC --> VERIFY["Verify received<br/>≥ minBuyAmount"]
    VERIFY -->|"No"| REVERT2["Revert:<br/>UnderboughtAsset"]
    VERIFY -->|"Yes"| NEXT["Continue to<br/>next instruction"]

    style REVERT fill:#c0392b,stroke:#922b21,color:#fff
    style REVERT2 fill:#c0392b,stroke:#922b21,color:#fff
    style NEXT fill:#27ae60,stroke:#1e8449,color:#fff
    style CHECK fill:#2c3e50,stroke:#1a252f,color:#fff
```

This is conceptually similar to the Core's double-gate system, but operates at the peripheral level. The allowlist prevents callers from routing trades through malicious contracts that could steal funds mid-transaction.

### Slippage Protection

Every swap instruction carries a `_minBuyAmount` parameter. After each DEX call, the contract checks that the received token amount meets this floor. At the transaction level, TradeIssuerV2 enforces an additional global constraint: `_maxPayAmount` on mints (caps total cost) and `_minReceiveAmount` on redeems (guarantees minimum proceeds). This layered approach — per-swap minimums plus a transaction-level bound — provides defense against both individual swap manipulation and aggregate slippage.

### Reentrancy Protection

Both contracts use OpenZeppelin's `ReentrancyGuard` on all public entry points. Since these contracts make low-level calls to external DEXs with arbitrary calldata, reentrancy protection is essential to prevent callback-based exploits during the swap execution loop.

### Transient Custody

The peripherals never hold user funds beyond a single transaction. Tokens flow in at the start, get swapped and routed during execution, and flow out at the end — all atomically. If any step fails, the entire transaction reverts and the user's original tokens remain untouched. As a safety net, owner-only `transferERC20ToOwner` and `transferEthToOwner` functions exist to recover tokens that might get stuck due to edge cases in external DEX interactions.

---

## Integration Points

> The on-chain infrastructure — Core and Peripheral Contracts together — forms a complete, self-contained system for creating, managing, and investing in tokenized index products. The **Backend** sits above this infrastructure as the orchestration layer: it prepares the swap instructions that the peripherals execute, schedules rebalances that the Core enforces, and monitors the health of every Chamber in real time. The **Frontend** translates all of this into a simple "invest with one click" experience. Each of these layers is documented in its own companion section — together, they form the complete picture of how Arch operates end-to-end.

---

# Part III: Gasworks — Gasless User Operations

## The Last Mile Problem

The Peripheral Contracts solved the complexity problem — a user no longer needs to manually assemble a basket of constituent tokens. TradeIssuerV2 handles that. But a subtler friction remains: **every interaction still requires the user to submit at least two on-chain transactions**.

Before a user can mint Chamber tokens through TradeIssuerV2, they must first call `approve()` on their input token — a separate transaction that costs gas, takes time, and breaks the flow. On some chains, this approval alone can cost several dollars. Multiply that by every swap, mint, and redeem operation, and the UX cost compounds quickly.

Worse, this approval pattern creates a security liability. Most dApps request unlimited approvals (`type(uint256).max`) to avoid asking repeatedly — but this leaves a permanent, uncapped permission that can be exploited if the approved contract is ever compromised.

**Gasworks eliminates both problems.** It replaces the approval transaction with a cryptographic signature, and — through its meta-transaction infrastructure — enables a model where users don't need to hold native tokens for gas at all.

---

## What Gasworks Does

Gasworks is a smart contract that sits between users and the Peripheral layer, adding two capabilities:

**Signature-based authorization.** Instead of submitting a separate `approve()` transaction, the user signs an off-chain message (using EIP-2612 or Uniswap's Permit2 standard) that authorizes Gasworks to spend their tokens. This signature is submitted alongside the operation itself — swap, mint, or redeem — in a single atomic transaction. One signature, one transaction, done.

**Meta-transaction support.** Gasworks inherits from `ERC2771Recipient`, which means a trusted relayer can submit transactions on behalf of users. The user signs their intent, the relayer pays for gas and submits the transaction, and Gasworks extracts the real user address from the forwarded call. The user never interacts with the blockchain directly — they sign a message, and the operation happens.

```
  ┌───────────────────────────────────────────────────────────────┐
  │                    WITHOUT GASWORKS                           │
  │                                                               │
  │   TX 1: USDC.approve(TradeIssuer, amount)     ← costs gas    │
  │   TX 2: TradeIssuer.mintChamberFromToken(...)  ← costs gas    │
  │                                                               │
  │   Two transactions. Two gas payments. Approval persists.      │
  ├───────────────────────────────────────────────────────────────┤
  │                     WITH GASWORKS                             │
  │                                                               │
  │   SIGN: Permit message (off-chain, free)                      │
  │   TX 1: Gasworks.mintWithPermit2(permit, sig, mintData)       │
  │                                                               │
  │   One signature. One transaction. No lingering approval.      │
  ├───────────────────────────────────────────────────────────────┤
  │                  WITH GASWORKS + RELAYER                      │
  │                                                               │
  │   SIGN: Permit + intent (off-chain, free)                     │
  │   Relayer submits TX on user's behalf                         │
  │                                                               │
  │   Zero transactions from the user. Fully gasless.             │
  └───────────────────────────────────────────────────────────────┘
```

---

## How Gasworks Works

Gasworks supports two permit standards and three operation types, covering every user action in the protocol:

| Operation | Permit1 (EIP-2612) | Permit2 (Uniswap) |
|---|---|---|
| **Swap** (token → token) | `swapWithPermit1()` | `swapWithPermit2()` |
| **Mint** (token → Chamber) | `mintWithPermit1()` | `mintWithPermit2()` |
| **Redeem** (Chamber → token) | — | `redeemWithPermit2()` |

### The Permit1 Flow (EIP-2612)

For tokens that natively support EIP-2612, the user signs a standard permit message containing the spender, amount, deadline, and nonce. Gasworks calls the token's `permit()` function to set the allowance, then immediately executes the operation.

### The Permit2 Flow (Uniswap)

For tokens that don't support native permits — which is most of them — Gasworks uses Uniswap's Permit2 contract. This is more powerful: the user signs a `PermitWitnessTransferFrom` message where the **witness** is the operation data itself (swap parameters, mint instructions, or redeem details). This binds the signature to the exact operation, preventing any modification after signing.

```mermaid
sequenceDiagram
    participant U as User
    participant R as Relayer (optional)
    participant GW as Gasworks
    participant P2 as Permit2
    participant TI as TradeIssuerV2
    participant C as Chamber

    Note over U,C: GASLESS MINT — User signs, relayer executes

    U->>U: Sign Permit2 message<br/>(token, amount, nonce, deadline<br/>+ MintData as EIP-712 witness)

    alt Direct submission
        U->>GW: mintWithPermit2(permit, signature, mintData)
    else Via relayer (ERC2771)
        U->>R: Send signed intent
        R->>GW: Forward call (user pays nothing)
    end

    Note over GW: PERMIT VERIFICATION
    GW->>GW: Hash MintData + SwapCallInstructions<br/>into EIP-712 witness
    GW->>P2: permitWitnessTransferFrom()<br/>(permit, transferDetails, owner,<br/>witness, witnessTypeString, signature)
    P2->>P2: Verify signature covers<br/>permit data + witness
    P2->>GW: Transfer input tokens

    Note over GW: MINT EXECUTION
    GW->>GW: Approve TradeIssuerV2
    GW->>TI: mintChamberFromToken()<br/>(swap instructions, chamber,<br/>issuer, amounts)
    TI->>TI: Execute swaps → acquire constituents
    TI->>C: issue() → mint Chamber tokens
    C-->>GW: Chamber tokens delivered

    Note over GW: SETTLEMENT
    GW-->>U: Transfer Chamber tokens to user
    GW-->>U: Return unused input tokens

    style U fill:#e94560,stroke:#1a1a2e,color:#fff
    style R fill:#2c2c54,stroke:#474787,color:#fff
    style GW fill:#1a1a2e,stroke:#e94560,color:#fff
    style P2 fill:#16213e,stroke:#0f3460,color:#fff
    style TI fill:#0f3460,stroke:#53354a,color:#fff
    style C fill:#16213e,stroke:#0f3460,color:#fff
```

The EIP-712 witness pattern is critical for security. When a user signs a mint operation, the signature mathematically commits to every detail: which Chamber, how many tokens, which input token, the maximum cost, the exact swap route, and every intermediate step. If any parameter is altered after signing, the signature verification fails and the transaction reverts. The user knows exactly what they are authorizing.

---

## How Gasworks Connects to the Stack

Gasworks does not replace the Peripheral layer — it wraps it. All swap, mint, and redeem logic still flows through TradeIssuerV2 and the Core contracts. Gasworks handles only the authorization and token transfer layer.

```mermaid
graph TB
    subgraph User Layer
        USER["User"]
    end

    subgraph Gasless Layer
        GW["<b>Gasworks</b><br/>Permit1 / Permit2 authorization<br/>ERC2771 meta-transaction support<br/>Token whitelist"]
        RELAY["<b>Trusted Relayer</b><br/>Submits TX on user's behalf<br/>Pays gas upfront"]
    end

    subgraph Peripheral Contracts
        TI["<b>TradeIssuerV2</b><br/>Chamber mint/redeem<br/>from single token"]
    end

    subgraph Core Contracts
        IW["<b>IssuerWizard</b>"]
        C["<b>Chamber</b>"]
    end

    subgraph External
        P2["<b>Permit2</b><br/>Uniswap signature<br/>transfer protocol"]
        DEX["<b>Whitelisted DEXs</b>"]
    end

    USER -->|"sign permit + intent"| GW
    USER -.->|"or via relayer"| RELAY
    RELAY -->|"forward call (ERC2771)"| GW
    GW -->|"verify & transfer tokens"| P2
    GW -->|"mint / redeem"| TI
    GW -->|"direct swaps"| DEX
    TI -->|"issue / redeem"| IW
    IW -->|"mint / burn"| C

    style USER fill:#e94560,stroke:#1a1a2e,color:#fff
    style GW fill:#1a1a2e,stroke:#e94560,color:#fff
    style RELAY fill:#2c2c54,stroke:#474787,color:#fff
    style TI fill:#0f3460,stroke:#53354a,color:#fff
    style IW fill:#16213e,stroke:#0f3460,color:#fff
    style C fill:#16213e,stroke:#0f3460,color:#fff
    style P2 fill:#2c2c54,stroke:#474787,color:#fff
    style DEX fill:#2c2c54,stroke:#474787,color:#fff
```

---

## Security at the Gasless Layer

Gasworks introduces its own security mechanisms on top of the protections already provided by the Peripheral and Core layers:

### Token Whitelist

Only pre-approved tokens can be used as inputs or outputs. Every operation validates both sides of the trade against an owner-managed allowlist before executing. This prevents users — or attackers — from routing through malicious token contracts.

### Witness Integrity

The Permit2 witness pattern binds the user's signature to the complete operation payload. The EIP-712 typed data hash covers every field of the `MintData`, `RedeemData`, or `SwapData` structure, including nested `SwapCallInstruction` arrays. Any modification to the operation after the user signs — changing the Chamber, adjusting amounts, swapping the DEX route — invalidates the signature.

### Approval Hygiene

Gasworks approves exact amounts before each operation and revokes unused allowances immediately after. No lingering approvals persist between transactions. This eliminates the attack surface that unlimited approvals create in traditional dApp interactions.

### Transient Custody

Like the Peripheral contracts, Gasworks never holds user funds beyond a single transaction. Tokens arrive via permit, flow through the operation, and settle to the user — all atomically. Any failure at any step reverts the entire transaction.

---

# Part IV: Backend — The Orchestration Layer

## The Gap Between Contracts and Users

The smart contracts described in Parts I–III form a complete on-chain system: Chambers hold assets, Wizards enforce rules, TradeIssuerV2 assembles trades, and Gasworks removes gas friction. But smart contracts are reactive — they execute when called, and they return raw blockchain data. They don't know what a fair price is. They don't know which DEX offers the best route for a given swap. They can't monitor whether a transaction confirmed, retry it if it didn't, or notify the user either way.

Between a user who wants to "invest $500 in the DeFi index" and the on-chain transaction that makes it happen, there is an entire layer of computation: sourcing prices, computing optimal swap routes, preparing transaction payloads, managing authentication, handling fiat conversion, and tracking everything after submission.

**The Backend is that layer.** It is the orchestration engine that translates user intent into contract-ready instructions — and manages everything that happens before, during, and after on-chain execution.

---

## What the Backend Does

The Backend serves five fundamental roles within the Arch stack:

**It prepares what the contracts execute.** When a user wants to mint a Chamber token, the Backend queries current prices across multiple sources, computes the optimal swap route through available DEXs, calculates exact constituent amounts by calling `IssuerWizard.getConstituentsQuantitiesForIssuance()`, assembles the full set of `SwapCallInstructions`, and returns a transaction payload ready for the user to sign. The contracts handle execution and enforcement — the Backend handles the intelligence that makes execution possible.

**It bridges fiat and crypto.** Users arrive with pesos, dollars, or euros — not USDC. The Backend integrates with multiple fiat ramp providers to convert local currency into on-chain assets, managing the complete lifecycle from quote to settlement. This is what makes Arch accessible to users who have never held crypto before.

**It eliminates gas complexity.** Through its gasless transaction infrastructure, the Backend sponsors gas on behalf of users, coordinates with the Gasworks contract's Permit2 flow, and submits transactions through trusted relayers. The user signs an intent; the Backend handles everything else.

**It automates recurring operations.** Dollar-cost averaging, portfolio composition updates, fee collection, and on-chain monitoring all run as scheduled processes — executing, retrying, and reporting without manual intervention.

**It tracks and reports.** Every transaction, price movement, and portfolio change is recorded, indexed, and made available for real-time dashboards, historical performance charts, and downloadable account statements.

---

## How the Backend Connects to the Protocol

The Backend is the primary off-chain consumer of the smart contract interfaces defined in Parts I–III. It reads state from Chambers, computes parameters for Wizards, and prepares payloads for the Peripheral and Gasless layers.

```mermaid
graph TB
    subgraph Users
        WEB["Web / Mobile Client"]
    end

    subgraph Backend ["Backend — Orchestration Layer"]
        QE["<b>Quote Engine</b><br/>Price aggregation<br/>Swap route optimization<br/>TX payload assembly"]
        RAMP["<b>Fiat Ramp</b><br/>On/off-ramp orchestration<br/>Multi-provider routing"]
        GLS["<b>Gasless Service</b><br/>Gas sponsorship<br/>Relayer coordination"]
        DCA["<b>DCA Engine</b><br/>Recurring investment<br/>scheduling & execution"]
        OBS["<b>On-Chain Observer</b><br/>TX confirmation tracking<br/>Wallet monitoring"]
        PORT["<b>Portfolio Engine</b><br/>Composition sync<br/>Performance tracking<br/>Historical data"]
    end

    subgraph Smart Contracts ["On-Chain — Smart Contracts"]
        GW["<b>Gasworks</b><br/>Permit2 authorization<br/>Meta-transactions"]
        TI["<b>TradeIssuerV2</b><br/>Atomic mint/redeem"]
        AN["<b>ArchNexus</b><br/>Swap routing"]
        IW["<b>IssuerWizard</b>"]
        CH["<b>Chambers</b>"]
    end

    subgraph External ["External Services"]
        PRICE["<b>Price Feeds</b><br/>CoinGecko, Alchemy<br/>Orionx, CryptoMKT"]
        DEX["<b>DEX Protocols</b><br/>Uniswap V3<br/>Approved exchanges"]
        FIAT["<b>Fiat Providers</b><br/>Koywe, Fintoc<br/>Vita Wallet"]
        SIM["<b>Simulation</b><br/>Tenderly"]
    end

    WEB -->|"user intent"| QE
    WEB -->|"fiat deposit"| RAMP
    WEB -->|"sign & submit"| GLS

    QE -->|"getConstituentsQuantities"| IW
    QE -->|"getQuantities / getConstituentsAddresses"| CH
    QE -->|"pool data & quotes"| DEX
    QE -->|"token prices"| PRICE
    QE -->|"simulate TX"| SIM

    GLS -->|"mintWithPermit2 / swapWithPermit2"| GW
    GW -->|"mintChamberFromToken"| TI
    GW -->|"executeCalls"| AN
    TI -->|"issue / redeem"| IW
    IW -->|"mint / burn"| CH

    RAMP -->|"fiat conversion"| FIAT
    DCA -->|"scheduled orders"| QE
    OBS -->|"monitor TXs"| CH
    PORT -->|"read composition"| CH

    style WEB fill:#e94560,stroke:#1a1a2e,color:#fff
    style QE fill:#1a1a2e,stroke:#e94560,color:#fff
    style RAMP fill:#1a1a2e,stroke:#e94560,color:#fff
    style GLS fill:#1a1a2e,stroke:#e94560,color:#fff
    style DCA fill:#1a1a2e,stroke:#e94560,color:#fff
    style OBS fill:#1a1a2e,stroke:#e94560,color:#fff
    style PORT fill:#1a1a2e,stroke:#e94560,color:#fff
    style GW fill:#0f3460,stroke:#53354a,color:#fff
    style TI fill:#0f3460,stroke:#53354a,color:#fff
    style AN fill:#0f3460,stroke:#53354a,color:#fff
    style IW fill:#16213e,stroke:#0f3460,color:#fff
    style CH fill:#16213e,stroke:#0f3460,color:#fff
    style PRICE fill:#2c2c54,stroke:#474787,color:#fff
    style DEX fill:#2c2c54,stroke:#474787,color:#fff
    style FIAT fill:#2c2c54,stroke:#474787,color:#fff
    style SIM fill:#2c2c54,stroke:#474787,color:#fff
```

---

## Core Operations

### Quoting and Trade Preparation

Every user-facing operation — swapping tokens, minting an index, redeeming a position — starts with a quote. The Backend aggregates pricing data from multiple sources (CoinGecko, Alchemy, on-chain oracles), queries DEX liquidity (Uniswap V3 pools), and computes the optimal execution path. It then calls the relevant contract read functions — `Chamber.getConstituentsAddresses()`, `Chamber.getQuantities()`, `IssuerWizard.getConstituentsQuantitiesForIssuance()` — to determine exactly what the on-chain transaction needs. The output is a fully assembled transaction payload: swap instructions, slippage bounds, permit data, and contract calldata — ready for the user to sign in the frontend.

### Fiat On-Ramp and Off-Ramp

Arch targets users in Latin America and emerging markets where fiat-to-crypto is the primary barrier to entry. The Backend integrates three fiat ramp providers — **Koywe** (on-ramp and off-ramp across multiple LATAM countries), **Fintoc** (direct bank connections in Chile), and **Vita Wallet** (mobile wallet on-ramp) — plus a **CEX ramp** path that routes through centralized exchanges for users who prefer that flow.

Each provider has its own API, webhook lifecycle, and settlement timeline. The Backend normalizes all of them into a unified flow: get a fiat quote, initiate payment, monitor status via webhooks, and — once funds settle on-chain — trigger the downstream crypto operation (swap, mint, or portfolio allocation). The user sees one experience regardless of which provider handles the conversion.

### Gasless Transaction Sponsorship

The Backend is the off-chain counterpart to the Gasworks contract. When a user requests a gasless operation, the Backend prepares the Permit2 signature payload, coordinates with the relayer infrastructure, submits the meta-transaction to Gasworks, and monitors confirmation. It also manages the **Machine Gun** service — a gas subsidy system that sponsors specific operations like token migrations, Permit2 approvals, and promotional faucet campaigns.

### Dollar-Cost Averaging (DCA)

Users can configure recurring investments — for example, "buy $100 of the DeFi Index every Monday." The Backend's DCA engine manages the full lifecycle: scheduling orders based on user preferences, generating quotes at execution time, submitting transactions, monitoring confirmations, retrying on failure, and tracking cumulative performance. The entire process runs autonomously through an event-driven queue system — once configured, no further user action is required.

### Portfolio Tracking and Reporting

The Backend continuously synchronizes on-chain state into its data layer. It reads Chamber compositions, tracks token balances across user wallets, computes historical performance, and generates downloadable account statements and transaction reports. This includes not just Arch products (indices, portfolios, leverage strategies, LP strategies) but also non-Arch tokens held in the user's wallet — providing a unified portfolio view.

### On-Chain Observation

Three observer services monitor blockchain state in real time. The **Wallet Observer** watches for transactions involving Arch assets across user wallets. The **Transaction Hash Observer** tracks pending transactions to confirm settlement or detect failures. The **Native Token Observer** monitors ETH and MATIC transfers. Together, they ensure that every on-chain event is captured, recorded, and — when necessary — triggers downstream actions like analytics events, portfolio updates, or user notifications.

---

## Product Coverage

The Backend manages four categories of tokenized products, each backed by Arch's Chamber infrastructure:

| Product Type | What It Represents | Example |
|---|---|---|
| **Tokenized Indices** | Diversified baskets tracking a market segment | DeFi Top 10, Layer 2 Index |
| **Tokenized Portfolios** | Curated multi-asset allocations | Stablecoin Yield Portfolio |
| **Leverage Strategies** | Amplified exposure to specific assets | 2x ETH Strategy |
| **LP Strategies** | Liquidity provision positions packaged as tokens | Concentrated USDC/ETH LP |

For each product type, the Backend maintains composition data, total supply, historical pricing, performance statistics, and simulation models — all synchronized with on-chain state through scheduled processes.

---

## Architecture at a Glance

The Backend runs as ~44 serverless microservices on AWS Lambda, orchestrated through event-driven queues (SQS) and scheduled jobs (cron). Each service owns a narrow responsibility and communicates asynchronously.

```mermaid
flowchart LR
    subgraph Entry ["User-Facing APIs"]
        A1["Quotes"]
        A2["On-Ramp"]
        A3["Gasless"]
        A4["Portfolios"]
        A5["Auth / Profiles"]
    end

    subgraph Processing ["Event-Driven Processing"]
        B1["DCA Engine"]
        B2["TX Observers"]
        B3["Composition Sync"]
        B4["Analytics Pipeline"]
    end

    subgraph Infra ["Operational"]
        C1["Fee Collection"]
        C2["Wallet Monitoring"]
        C3["Reporting"]
    end

    A1 --> B1
    A2 --> B4
    A3 --> B2
    A4 --> B3
    B1 --> B2
    B2 --> B4
    B3 --> C1
    C2 --> B4

    style A1 fill:#e94560,stroke:#1a1a2e,color:#fff
    style A2 fill:#e94560,stroke:#1a1a2e,color:#fff
    style A3 fill:#e94560,stroke:#1a1a2e,color:#fff
    style A4 fill:#e94560,stroke:#1a1a2e,color:#fff
    style A5 fill:#e94560,stroke:#1a1a2e,color:#fff
    style B1 fill:#1a1a2e,stroke:#0f3460,color:#fff
    style B2 fill:#1a1a2e,stroke:#0f3460,color:#fff
    style B3 fill:#1a1a2e,stroke:#0f3460,color:#fff
    style B4 fill:#1a1a2e,stroke:#0f3460,color:#fff
    style C1 fill:#0f3460,stroke:#53354a,color:#fff
    style C2 fill:#0f3460,stroke:#53354a,color:#fff
    style C3 fill:#0f3460,stroke:#53354a,color:#fff
```

This event-driven design means that no single operation blocks the system. A fiat deposit triggers a webhook, which enqueues a processing job, which — once settled — triggers the crypto operation, which enqueues a transaction observer, which — once confirmed — updates the portfolio and fires an analytics event. Each step is independent, retriable, and auditable.

---

## Integration Points

> The Backend sits between the **Frontend** (documented in Part V) and the **Smart Contracts** (Parts I–III). It never holds user funds — it prepares instructions that the contracts execute and monitors the results. The Frontend provides the user interface; the Backend provides the intelligence; the contracts provide the guarantees. Together, they form a system where a user in Santiago can open the app, deposit pesos, and hold a diversified crypto index — without ever managing a private key, paying for gas, or understanding what a smart contract is.

---

# Part V: Frontend — The User Interface

## Why a Frontend Matters

A user in Bogotá opens her phone, taps "Invest," enters 200,000 COP, and two minutes later holds a diversified DeFi index. She never typed a contract address, never approved a gas fee, never decoded a hex transaction. From her perspective, the experience was indistinguishable from buying a mutual fund on a banking app.

Behind that experience, the smart contracts (Parts I–III) enforce custody and settlement, and the Backend (Part IV) orchestrates quotes, fiat conversion, and transaction submission. But neither of those layers has an opinion about what the user sees, what she taps, or how she recovers from a mistake. That responsibility belongs to the Frontend — a React single-page application that translates the full complexity of the Arch stack into a product that feels simple.

The Frontend owns the entire surface area between Arch and its users: wallet connection, product discovery, portfolio tracking, trading, fiat payments, withdrawals, recurring investments, identity verification, and settings. It never holds private keys. It never custodies funds. Its job is to construct the right instruction, get the user's signature, and hand everything else to the Backend or the blockchain.

---

## What the User Sees

Arch ships as a **Progressive Web App** — installable on mobile, accessible from any browser, with offline caching and push notification support. The interface is bilingual (English and Spanish), mobile-first, and designed around a small set of core screens.

```
┌─────────────────────────────────────────────────────────────┐
│                         ARCH APP                            │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  DASHBOARD   │  │   DISCOVER   │  │   SETTINGS   │      │
│  │              │  │              │  │              │       │
│  │  Portfolio   │  │  Browse all  │  │  Profile     │      │
│  │  balance     │  │  tokenized   │  │  Language    │      │
│  │  Performance │  │  products    │  │  Network     │      │
│  │  chart       │  │  Invest in   │  │  Security    │      │
│  │  Asset list  │  │  any product │  │  Wallet      │      │
│  │  DCA status  │  │  with fiat   │  │              │      │
│  │  Transactions│  │  or crypto   │  │              │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│                                                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   TRADER     │  │   SEND       │  │  WITHDRAW    │      │
│  │              │  │              │  │  TO FIAT     │      │
│  │  Swap any    │  │  Transfer    │  │              │      │
│  │  token pair  │  │  tokens to   │  │  Sell crypto │      │
│  │  Gasless on  │  │  any address │  │  Receive     │      │
│  │  Polygon     │  │              │  │  local       │      │
│  │              │  │              │  │  currency    │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

**Dashboard** is the home screen. It shows the user's total portfolio value denominated in their local fiat currency, a performance chart across multiple timeframes (1D through ALL), a breakdown of every held token — both Arch products and external assets — and the status of any active DCA configurations.

**Discover** is the product catalog. Users browse four categories of tokenized products — indices, portfolios, leverage strategies, and LP strategies — each showing composition, historical performance, risk profile, and fees. Every product page includes a direct "Invest" entry point.

**Trader** handles crypto-to-crypto swaps. The user picks a source token from their wallet, a destination token, enters an amount, and receives a real-time quote from the Backend. On Polygon, the entire transaction executes gaslessly through **Gasworks** — the user signs a Permit2 message and pays nothing for gas.

**Send**, **Withdraw to Fiat**, and **DCA** round out the core flows — transferring tokens to other wallets, converting crypto to local currency via fiat ramp providers, and configuring recurring investments that the Backend executes autonomously.

---

## How It Connects to the Stack

The Frontend consumes the Backend's API surface exclusively — it does not call smart contracts for business logic. The only direct on-chain interactions are wallet-level operations: signing messages, sending transactions, and reading token approvals. Everything else — quotes, product data, portfolio balances, fiat conversion, DCA scheduling — comes from the ~17 Backend microservices documented in Part IV.

```mermaid
graph TB
    subgraph Frontend ["Frontend — User Interface"]
        UI["<b>React SPA</b><br/>Pages, Components,<br/>Layouts"]
        CTX["<b>Context Layer</b><br/>Auth, Products, Trader,<br/>User, Network"]
        INT["<b>Integration Layer</b><br/>17 backend service clients<br/>JWT-signed requests"]
        W3["<b>Web3 Layer</b><br/>Wagmi + Viem<br/>Wallet connectors"]
    end

    subgraph Backend ["Backend — Orchestration Layer"]
        QE["<b>Quote Engine</b>"]
        AUTH["<b>Auth Service</b>"]
        RAMP["<b>Fiat Ramp</b>"]
        GLS["<b>Gasless Service</b>"]
        PROF["<b>Profiles</b>"]
        PROD["<b>Product APIs</b>"]
    end

    subgraph Blockchain ["On-Chain — Smart Contracts"]
        GW["<b>Gasworks</b>"]
        TI["<b>TradeIssuerV2</b>"]
        CH["<b>Chambers</b>"]
    end

    UI --> CTX
    CTX --> INT
    CTX --> W3
    INT -->|"JWT-signed HTTP"| QE
    INT -->|"session mgmt"| AUTH
    INT -->|"fiat orders"| RAMP
    INT -->|"gasless submit"| GLS
    INT -->|"user data"| PROF
    INT -->|"product data"| PROD
    W3 -->|"sign & send TX"| GW
    GLS -->|"relay TX"| GW
    GW -->|"mint / redeem"| TI
    TI -->|"issue / burn"| CH

    style UI fill:#e94560,stroke:#1a1a2e,color:#fff
    style CTX fill:#e94560,stroke:#1a1a2e,color:#fff
    style INT fill:#e94560,stroke:#1a1a2e,color:#fff
    style W3 fill:#e94560,stroke:#1a1a2e,color:#fff
    style QE fill:#1a1a2e,stroke:#e94560,color:#fff
    style AUTH fill:#1a1a2e,stroke:#e94560,color:#fff
    style RAMP fill:#1a1a2e,stroke:#e94560,color:#fff
    style GLS fill:#1a1a2e,stroke:#e94560,color:#fff
    style PROF fill:#1a1a2e,stroke:#e94560,color:#fff
    style PROD fill:#1a1a2e,stroke:#e94560,color:#fff
    style GW fill:#0f3460,stroke:#53354a,color:#fff
    style TI fill:#0f3460,stroke:#53354a,color:#fff
    style CH fill:#16213e,stroke:#0f3460,color:#fff
```

The integration layer follows a consistent pattern: each Backend service has a dedicated client module with typed endpoints, request/response shapes, and test factories. Every authenticated request is signed with a JWT payload using JOSE, and every response is typed end-to-end from API to component.

---

## Application Bootstrap

Before any route renders, the app runs through a blocking initialization sequence. A full-page loader holds the screen while four operations complete in order:

1. **Remote Config** — Firebase feature flags are fetched to determine which flows, providers, and experiments are active for this session.
2. **Wallet Reconnect** — If the user connected a wallet in a previous session, the app attempts to restore that connection silently using the saved connector type.
3. **Session Refresh** — The auth service issues a fresh JWT access token, establishing the authenticated session that all subsequent API calls rely on.
4. **Product Load** — The full catalog of tokenized products (indices, portfolios, leverage strategies, LP strategies) is fetched and cached in context.

Only after all four complete does the router mount and the user sees their Dashboard or the onboarding flow.

---

## Core Flows

### Wallet Connection and Authentication

Arch supports three entry paths, designed to meet users where they are — from crypto-native to first-time.

**Browser wallet** — MetaMask, WalletConnect, Coinbase Wallet, and other injected providers, all surfaced through RainbowKit. The user selects a wallet, approves the connection, and signs a nonce-based message that the Backend verifies to issue a JWT.

**Email login** — Magic.link's passwordless OTP flow. The user enters an email, receives a one-time code, and verifies it. Magic provisions a non-custodial wallet behind the scenes — the user gets a blockchain address without ever seeing a seed phrase.

**Social login** — Google OAuth routed through Magic.link. Same wallet provisioning, different entry point.

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend
    participant MG as Magic.link
    participant BE as Auth Service
    participant BC as Blockchain

    rect rgb(26, 26, 46)
    Note over U,BC: Path A — Browser Wallet
    U->>FE: Select wallet (MetaMask, etc.)
    FE->>BC: Request accounts
    BC-->>FE: Wallet address
    FE->>BE: Request nonce
    BE-->>FE: Random nonce
    FE->>U: Sign nonce message
    U-->>FE: Signature
    FE->>BE: Verify signature
    BE-->>FE: JWT access token
    end

    rect rgb(15, 52, 96)
    Note over U,BC: Path B — Email (Magic.link)
    U->>FE: Enter email address
    FE->>MG: loginWithEmailOTP(email)
    MG-->>U: Send OTP to inbox
    U->>FE: Enter OTP code
    FE->>MG: Verify OTP
    MG-->>FE: Wallet address + session
    FE->>BE: Refresh session
    BE-->>FE: JWT access token
    end
```

All three paths converge to the same state: a connected wallet address and a valid JWT. From that point forward, the user experience is identical regardless of how they connected.

### The Trading Flow

Trading is the Frontend's most complex interaction — the path from "I want to swap Token A for Token B" to a confirmed on-chain transaction. The flow changes depending on whether the trade qualifies for gasless execution.

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend
    participant QS as Quote Service
    participant GS as Gasless Service
    participant GW as Gasworks
    participant BC as Blockchain

    U->>FE: Select tokens + amount
    FE->>QS: Request quote (fromToken, toToken, amount)
    QS-->>FE: CryptoQuote + Permit2Data (if eligible)

    alt Gasless (Permit2 eligible, Polygon)
        FE->>FE: Build EIP-712 typed data
        FE->>U: Sign Permit2 message
        U-->>FE: Permit2 signature
        FE->>FE: Encode Gasworks calldata
        FE->>GS: Submit gasless TX (calldata + signature)
        GS->>GW: Relay meta-transaction
        GW->>BC: Execute swap/mint/redeem
        GS-->>FE: Transaction hash
    else Direct (Ethereum or non-permit2 token)
        FE->>FE: Check ERC-20 allowance
        opt Insufficient allowance
            FE->>U: Sign approval TX
            U-->>BC: Approve spender
        end
        FE->>U: Sign trade TX
        U-->>BC: Send transaction
        BC-->>FE: Transaction hash
    end

    FE->>FE: Monitor via TX Observer
    FE-->>U: Success screen
```

The Frontend determines the execution path based on three conditions: the token must be in the Permit2 whitelist, the network must be Polygon, and the Backend must return `permit2Data` in the quote response. When all three hold, the user signs a single EIP-712 message — no gas, no approval transaction, no blockchain interaction from their wallet. When any condition fails, the Frontend falls back to standard ERC-20 approval + direct transaction submission.

### Gasless Execution in Detail

The gasless flow is worth unpacking because it is where the Frontend interacts most directly with the contract architecture described in Part III.

When the Backend returns a quote with `permit2Data`, the Frontend:

1. **Constructs the Permit2 message** — using Uniswap's Permit2 SDK to build EIP-712 typed data. The message specifies the token, amount, a random 256-bit nonce, a deadline (1000 seconds), and a **witness** that cryptographically binds the signature to the exact operation (swap target, calldata, Chamber address, issuer address — depending on whether it's a swap, mint, or redeem).

2. **Gets the user's signature** — the wallet signs the typed data. This is a message signature, not a transaction — no gas is consumed.

3. **Encodes the Gasworks calldata** — using Viem's `encodeFunctionData()` to build the exact calldata for the appropriate Gasworks function: `swapWithPermit2()`, `mintWithPermit2()`, `redeemWithPermit2()`, or `redeemAndMintWithPermit2()`.

4. **Submits to the Gasless Service** — the encoded calldata, gas estimate, and Permit2 signature are sent to the Backend's gasless endpoint. The Backend relays the transaction through **Gasworks**, which verifies the Permit2 signature, transfers tokens from the user, executes the operation, and settles the result — all in a single atomic transaction.

5. **Falls back if needed** — if the gasless service returns a rate-limit error (quota exceeded), the Frontend falls back to sending the transaction directly from the user's wallet to the Gasworks contract. The user pays gas in this case, but the operation completes.

```mermaid
flowchart TD
    Q["Quote received with permit2Data"]
    Q --> S["Construct EIP-712 typed data<br/>(token, amount, nonce, deadline, witness)"]
    S --> SIG["User signs Permit2 message<br/><i>no gas consumed</i>"]
    SIG --> ENC["Encode Gasworks calldata<br/>(swapWithPermit2 / mintWithPermit2 / redeemWithPermit2)"]
    ENC --> SUB["Submit to Gasless Service"]
    SUB --> OK{"Service accepts?"}
    OK -->|Yes| RELAY["Backend relays to Gasworks contract"]
    RELAY --> DONE["Transaction confirmed<br/>User paid zero gas"]
    OK -->|"Rate limited"| FALL["Fallback: send TX directly<br/>from user wallet"]
    FALL --> DONE2["Transaction confirmed<br/>User paid gas"]

    style Q fill:#2c2c54,stroke:#474787,color:#fff
    style S fill:#1a1a2e,stroke:#e94560,color:#fff
    style SIG fill:#e94560,stroke:#1a1a2e,color:#fff
    style ENC fill:#1a1a2e,stroke:#e94560,color:#fff
    style SUB fill:#0f3460,stroke:#53354a,color:#fff
    style OK fill:#16213e,stroke:#0f3460,color:#fff
    style RELAY fill:#0f3460,stroke:#53354a,color:#fff
    style DONE fill:#2d6a4f,stroke:#1a1a2e,color:#fff
    style FALL fill:#e94560,stroke:#1a1a2e,color:#fff
    style DONE2 fill:#2d6a4f,stroke:#1a1a2e,color:#fff
```

The witness mechanism is what makes this secure. When a user signs a swap, the signature covers the exact swap parameters. When they sign a mint, it covers the Chamber address, input token, issuer address, and every swap instruction needed to acquire the underlying constituents. Any modification after signing — changing the destination, adjusting amounts, rerouting through a different DEX — invalidates the signature and reverts the transaction.

### Fiat On-Ramp

For users arriving with local currency — Chilean pesos, Colombian pesos, Peruvian soles, Mexican pesos, US dollars — the Frontend orchestrates a multi-step flow that spans the Backend's quote engine, fiat ramp providers, and ultimately the on-chain minting infrastructure.

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Frontend
    participant QS as Quote Service
    participant BE as Ramp Service
    participant FP as Fiat Provider<br/>(Koywe / Fintoc)
    participant BC as Blockchain

    U->>FE: Select product + fiat currency + amount
    FE->>QS: getQuotes(fromCurrency, toToken, amount)
    QS-->>FE: FiatQuote (exchange rate, fees, onRampId)

    FE->>FE: Verify email + identity document
    FE->>BE: initOrder(userAddress, toToken, onRampId)
    BE-->>FE: Payment URL or widget token

    alt Koywe
        FE->>U: Redirect to Koywe payment page
        U->>FP: Complete bank transfer
    else Fintoc
        FE->>U: Open Fintoc bank widget
        U->>FP: Authorize bank connection
    end

    FP-->>BE: Webhook — payment settled
    BE->>BC: Execute mint/swap with settled funds
    BC-->>BE: Transaction confirmed
    BE-->>FE: Order complete
    FE-->>U: Success screen + portfolio updated
```

The user picks a product and enters a fiat amount. The Backend returns a quote with the exchange rate and provider routing. The Frontend then collects any missing identity information (email verification, document number — requirements vary by country and provider), initializes the order, and hands off to the fiat provider's payment interface. Once the provider confirms settlement, the Backend handles the crypto side — minting the Chamber token or executing the swap — and the Frontend polls until the order resolves, then shows the updated portfolio.

### Dollar-Cost Averaging

DCA is the simplest flow from the Frontend's perspective: the user selects a token and an allocation, and the Frontend saves that configuration to the user's profile. The Backend takes over from there — scheduling recurring orders, executing them at market prices, and tracking cumulative performance. The Frontend's role is configuration and display, not execution.

### Portfolio Tracking

The Dashboard aggregates data from multiple Backend services into a single view: token balances from the user portfolio API, historical performance from the product history endpoints, DCA status from the DCA service, and transaction history from the wallet transaction API. All values are converted to the user's local fiat currency using the Backend's pricing data. The performance chart supports seven timeframes (1D, 1W, 1M, 3M, 6M, 1Y, ALL) with a smooth, interpolated line that updates on each data fetch.

---

## Security at the Frontend Layer

The Frontend introduces its own security boundaries on top of the protections provided by the contracts and Backend.

### No Key Material in the Application

The Frontend never generates, stores, or transmits private keys. Browser wallet users manage their own keys through their wallet extension. Magic.link users have keys managed by Magic's non-custodial Delegated Key Management System. The Frontend's only interaction with cryptographic material is requesting signatures — never accessing the signing key itself.

### JWT-Signed Request Bodies

Every authenticated API request is double-protected. The HTTP `Authorization` header carries the session JWT for identity verification. The request body is independently signed using JOSE (JSON Object Signing and Encryption) with a shared secret, producing a JWS payload that the Backend verifies before processing. This prevents request body tampering even if the transport layer is compromised.

### Scoped Permit2 Signatures

When the user signs a gasless transaction, the EIP-712 typed data is scoped to the exact operation: a random 256-bit nonce (preventing replay), a tight deadline (1000 seconds), a specific spender (the **Gasworks** contract address), and a witness binding the signature to every parameter of the operation. The Frontend constructs these constraints; the contracts enforce them.

### Automatic Session Recovery

The auth layer implements a subscriber-based 401 recovery pattern. When any API call returns a 401 (expired token), the auth context queues all pending requests, refreshes the session token with the Backend, and replays the queued requests with the new token — all transparently. The user never sees an authentication error during normal usage.

### Feature Gating

Firebase Remote Config controls which flows, providers, and experimental features are active. The configuration is fetched during bootstrap and cached for the session. This allows Arch to roll out new functionality gradually, disable a fiat provider experiencing issues, or gate features behind KYC completion — all without deploying new code.

---

## The Complete Picture

```mermaid
flowchart TD
    subgraph User ["User"]
        PHONE["📱 Mobile / Browser"]
    end

    subgraph FE ["Frontend — Part V"]
        PWA["<b>Progressive Web App</b><br/>React + TypeScript<br/>Wagmi + RainbowKit"]
        SIGN["<b>Wallet Signing</b><br/>TX signatures<br/>Permit2 messages"]
    end

    subgraph BE ["Backend — Part IV"]
        API["<b>API Layer</b><br/>Quotes, Auth, Profiles<br/>Fiat Ramp, Gasless"]
        ENG["<b>Processing</b><br/>DCA, Observers<br/>Composition sync"]
    end

    subgraph SC ["Smart Contracts — Parts I–III"]
        GW["<b>Gasworks</b><br/>Gasless execution"]
        TI["<b>TradeIssuerV2</b><br/>Atomic mint/redeem"]
        IW["<b>IssuerWizard</b><br/>Issue / redeem"]
        CH["<b>Chambers</b><br/>Asset custody"]
        AN["<b>ArchNexus</b><br/>Swap routing"]
    end

    PHONE -->|"tap, scroll, input"| PWA
    PWA -->|"HTTP + JWT"| API
    PWA -->|"sign"| SIGN
    SIGN -->|"Permit2 calldata"| API
    SIGN -->|"direct TX"| GW
    API -->|"relay"| GW
    API -->|"schedule"| ENG
    ENG -->|"execute"| GW
    GW --> TI --> IW --> CH
    GW --> AN

    style PHONE fill:#e94560,stroke:#1a1a2e,color:#fff
    style PWA fill:#e94560,stroke:#1a1a2e,color:#fff
    style SIGN fill:#e94560,stroke:#1a1a2e,color:#fff
    style API fill:#1a1a2e,stroke:#e94560,color:#fff
    style ENG fill:#1a1a2e,stroke:#e94560,color:#fff
    style GW fill:#0f3460,stroke:#53354a,color:#fff
    style TI fill:#0f3460,stroke:#53354a,color:#fff
    style IW fill:#16213e,stroke:#0f3460,color:#fff
    style CH fill:#16213e,stroke:#0f3460,color:#fff
    style AN fill:#0f3460,stroke:#53354a,color:#fff
```

The Frontend is the last mile. The smart contracts guarantee that funds are safe, trades are atomic, and permissions are enforced. The Backend guarantees that quotes are accurate, transactions are monitored, and fiat flows are settled. The Frontend guarantees that none of this complexity reaches the user.

A first-time investor in Santiago opens the app, deposits pesos through Fintoc, and holds a diversified crypto index — all within minutes. A DeFi power user in New York connects MetaMask, swaps between Chamber products, and pays zero gas on Polygon. A user in Lima sets up a weekly DCA, closes the app, and checks back a month later to see her portfolio growing. Three very different users, three very different technical paths, one consistent experience — because the Frontend absorbs every difference and presents a single, coherent interface.

> The contracts are the guarantees. The Backend is the intelligence. The Frontend is the experience. Together, they are Arch.

---

<!--
COMPANION BLURB INSTRUCTIONS

This document consolidates the full Arch Protocol stack into a single brief.
When adding a new section (Backend or Frontend), follow these guidelines:

1. TONE & FORMAT: Match the narrative style — technical but accessible to
   non-crypto-native readers (VC audience). Use Mermaid diagrams (flowchart, sequence, graph)
   with the same dark color palette (fill:#1a1a2e, #16213e, #0f3460, #e94560, #2d6a4f).

2. CONNECT TO PREVIOUS PARTS: Reference contracts by name (ChamberGod, Chamber, IssuerWizard,
   RebalanceWizard, StreamingFeeWizard, TradeIssuerV2, ArchNexus). Show how the new layer
   calls or extends them.

3. STRUCTURE: Follow the same pattern:
   - The Problem (what gap this layer fills)
   - What It Does (narrative explanation)
   - How It Works (with diagrams)
   - Security considerations specific to this layer
   - Integration Points (connecting back and forward)

4. CORE INTERFACES TO REFERENCE:
   - User entry:     IssuerWizard.issue() / IssuerWizard.redeem()
   - Management:     RebalanceWizard.rebalance()
   - Fees:           StreamingFeeWizard.collectStreamingFee() / update*()
   - Trade exec:     Chamber.executeTrade()
   - Read-only:      Chamber.getConstituentsAddresses() / getQuantities() / getConstituentQuantity()
   - Registry:       ChamberGod.getChambers() / getWizards() / isChamber() / isWizard()
   - Peripheral:     TradeIssuerV2.mintChamberFromToken() / redeemChamberToToken()
   - Routing:        ArchNexus.executeCalls() / executeCallsWithNativeToken()
   - Gasless:        Gasworks.swapWithPermit1() / swapWithPermit2() / mintWithPermit1() / mintWithPermit2() / redeemWithPermit2()

5. DIAGRAM TYPES USED SO FAR:
   - graph TB (architecture overview, peripheral-to-core mapping)
   - flowchart TD (end-to-end flow, double-gate, ArchNexus flow)
   - flowchart LR (target allowlist validation)
   - sequenceDiagram (rebalance trade detail, TradeIssuerV2 mint/redeem)
   - ASCII art (chamber structure, user perspective)

Planned sections:
- Part IV: Backend — Off-chain orchestration, rebalance scheduling, monitoring
- Part V: Frontend — User-facing application, wallet interactions, portfolio visualization
-->
