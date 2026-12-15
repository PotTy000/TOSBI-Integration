# TOSBI — Partner PerpDEX Testnet Integration Guide

> **Status:** Draft for Technical Review

## 1. Overview

### 1.1. About TOSBI

TOSBI is a position protection layer for perpetual decentralized exchanges (PerpDEXs) on Stellar. Traders can purchase protection against adverse price movements on their LONG and SHORT positions.

Each protection contract is linked to a specific trading position with a defined protected quantity, coverage range, duration, and maximum payout.

TOSBI handles protection pricing, position verification, capital reservation, oracle-based settlement, and payouts. PerpDEX partners can integrate position protection into their existing trading platforms without building their own protection infrastructure.

### 1.2. Purpose of This Guide

This guide describes the technical requirements, interfaces, integration procedures, and acceptance criteria for integrating TOSBI with a partner PerpDEX on Stellar Testnet.

It provides a technical reference for both teams to implement and test the complete position protection lifecycle.

### 1.3. Integration Scope

The Testnet integration includes:

- Position Interface integration and position verification.
- Protection quotes and purchases.
- Position protection features within the partner's trading interface.
- Protection status tracking.
- Oracle-based settlement at expiry.
- Early settlement for position closure, liquidation, and partial position reduction.
- Capped payouts in testnet USDC (tUSDC).
- End-to-end integration testing.

Early settlement rules will be defined in Section 6 (Position Lifecycle).

The integration is limited to Stellar Testnet and excludes real-value capital and commercial arrangements.

## 2. Integration Architecture

> **Status:** Draft for Technical Review — pending approval.

### 2.1. System Architecture

TOSBI integrates with the partner PerpDEX as a separate position protection layer on Stellar Testnet.

The partner retains control of its trading infrastructure and position lifecycle. TOSBI accesses position data through a standardized read-only Position Interface and manages protection pricing, purchase verification, capital reservation, settlement, and payouts.

The integration consists of on-chain smart contracts and off-chain services. The Protection Vault enforces protection rules and executes financial operations on-chain.

```mermaid
flowchart TB
    subgraph OFF["Off-chain"]
        UI["Partner Trading UI"]
        Wallet["Trader Wallet"]
        subgraph Worker["TOSBI Worker"]
            API["API"]
            Pricer["Pricer"]
            Keeper["Keeper"]
        end
        UI <-->|"Transaction signing"| Wallet
        UI <-->|"Quotes, submission, status"| API
        API <--> Pricer
    end
    subgraph ON["On-chain — Stellar Testnet"]
        DEX["Partner PerpDEX"]
        PI["Position Interface: native or adapter"]
        Vault["TOSBI Protection Vault"]
        Oracle["Reflector Oracle"]
        USDC["tUSDC Contract"]
        PI --- DEX
        Vault -->|"get_position"| PI
        Vault -->|"Read prices"| Oracle
        Vault -->|"Token transfers"| USDC
    end
    UI -->|"Trading operations"| DEX
    Pricer -->|"Read position"| PI
    Pricer -->|"Read vault state"| Vault
    API -->|"Relay signed transactions, read status"| Vault
    Keeper -->|"Read protection, trigger settlement"| Vault
    Keeper -->|"Read position before expiry"| PI
    classDef partner fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef tosbi fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    class UI,DEX,PI partner
    class API,Pricer,Keeper,Vault tosbi
```

*Proposed Partner Testnet Integration Architecture. The Position Interface represents either a native function or a separate adapter, not a mandatory additional contract. The diagram does not represent a verified partner deployment.*

### 2.2. On-chain Components

| Component | Description |
|---|---|
| Partner PerpDEX | Manages trading positions and their lifecycle. |
| Position Interface | Exposes position data through the `get_position` function, either directly from the partner contract or through an adapter contract. |
| TOSBI Protection Vault | Verifies signed quotes and position data, reserves protection capital, manages protection records, calculates settlement payouts, and executes token transfers. |
| Reflector Oracle | Provides SEP-40 price data for oracle-based settlement. |
| tUSDC Contract | Handles testnet token transfers for protection purchases, vault funding, and payouts. |

The Protection Vault reads position data from the partner's Position Interface. The partner's trading contract is not required to invoke the Protection Vault during normal trading operations.

### 2.3. Off-chain Components

| Component | Description |
|---|---|
| Partner Trading UI | Provides protection purchase and status tracking within the partner's trading interface. |
| Trader Wallet | Authorizes and signs trader transactions. |
| TOSBI API | Provides access to protection quotes, transaction preparation, submission, and protection data. |
| TOSBI Pricer | Calculates protection premiums and generates cryptographically signed quotes using position and vault data. |
| TOSBI Keeper | Monitors active protections and submits settlement transactions when applicable. |

The TOSBI API does not sign transactions on behalf of traders. Settlement rules and payout calculations are enforced by the Protection Vault rather than the Keeper.

The TypeScript SDK and dedicated protection indexer are planned integration components. Their implementation and availability for partner testing remain Unverified.

The current Worker configuration uses a single PerpDEX contract address for position reads during quoting. The partner-specific Testnet configuration is TBD.

### 2.4. Integration Data Flow

1. The trader opens a position through the partner PerpDEX.
2. The partner trading interface requests a protection quote from the TOSBI API.
3. The Pricer reads position and vault data, calculates the premium, and generates a signed quote. The API prepares an unsigned protection purchase transaction.
4. The trader authorizes and signs the protection purchase transaction. The signed transaction is submitted through the TOSBI API.
5. The Protection Vault verifies the quote and position, reserves the maximum payout, and creates the protection record.
6. The Keeper monitors active protections and triggers applicable settlement transactions.
7. The Protection Vault determines settlement prices using oracle data, executes any applicable capped tUSDC payout, and updates the protection record.
8. The partner trading interface retrieves the protection status and settlement result.

Early settlement behavior remains subject to the rules defined in Section 6 (Position Lifecycle). The final partial-close settlement rules are TBD.
