# Arch Protocol — Peripheral Smart Contracts

## The Problem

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

> The Peripheral Contracts serve as the user-facing transaction layer of the Arch stack. The **Backend** prepares the swap instructions — selecting DEX routes, calculating optimal quantities, and encoding the calldata that the peripherals execute. The **Frontend** presents this as a simple "invest with one click" experience, hiding the multi-swap complexity behind a clean interface. Together with the **Core Contracts** that enforce the fund mechanics, the peripherals complete the on-chain infrastructure that makes tokenized index products as simple to use as buying a single token.

---
