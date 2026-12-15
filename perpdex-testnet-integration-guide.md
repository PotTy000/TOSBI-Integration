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

#### Architecture Overview

TOSBI operates as a separate position protection layer on Stellar Testnet. The partner manages trading positions, while TOSBI handles protection pricing, position verification, capital reservation, settlement, and payouts.

The architecture consists of two layers:

- **Off-chain:** API, protection pricing, quote signing, transaction preparation, and settlement automation.
- **On-chain:** Quote and position verification, capital management, settlement, and payouts.

#### System Architecture Diagram

```mermaid
flowchart TB
    subgraph OFF["Off-chain Layer"]
        direction LR
        subgraph Partner["Partner"]
            UI["Trading UI<br/>Trade & Protect"]
            Wallet["Trader Wallet"]
            UI <-->|Transaction signing| Wallet
        end
        subgraph Worker["TOSBI Worker"]
            API["HTTP API<br/>Quote / TX / Status"]
            Pricer["Pricer"]
            Keeper["Keeper"]
            API <--> Pricer
        end
        UI <-->|1. HTTP API| API
    end

    RPC["Stellar Testnet RPC<br/>Read / Simulate / Submit"]

    subgraph ON["On-chain Layer — Stellar Testnet"]
        direction LR
        subgraph DEX["Partner PerpDEX"]
            Positions["Trading Positions"]
            PI["Position Interface<br/>Native or adapter"]
            PI --> Positions
        end
        Vault["Protection Vault<br/>Verification / Capital Reservation<br/>Settlement & Payout"]
        Oracle["Reflector Oracle<br/>Price Data"]
        USDC["tUSDC Contract<br/>Token Transfers"]
        Vault -->|2. get_position| PI
        Vault -->|Read prices| Oracle
        Vault -->|Token transfers| USDC
    end

    API --> RPC
    Pricer --> RPC
    Keeper --> RPC
    UI -->|Trading transactions| RPC
    RPC --> Positions
    RPC --> PI
    RPC --> Vault

    classDef partner fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef tosbi fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    classDef external fill:#f1f5f9,stroke:#94a3b8,color:#334155
    class UI,Positions,PI partner
    class API,Pricer,Keeper,Vault tosbi
    class Wallet,RPC,Oracle,USDC external
```

*Figure 1. Partner PerpDEX Testnet Integration Architecture.*

#### System Components

| Component | Description |
|---|---|
| Partner Trading UI | Allows traders to purchase and monitor protection. |
| Trader Wallet | Signs and authorizes trader transactions. |
| TOSBI API | Handles quote requests, transaction preparation, submission, and protection queries. |
| Pricer | Calculates premiums using position data, protection parameters, market data, and vault risk conditions. Signs quotes for on-chain verification. |
| Keeper | Monitors active protections and submits settlement transactions when applicable. |
| Stellar RPC | Provides blockchain data access, transaction simulation, and submission. |
| PerpDEX Contract | Manages trading positions and their lifecycle. |
| Position Interface | Exposes trading position data through a read-only interface. |
| Protection Vault | Verifies quotes and positions, reserves capital, stores protection records, and executes settlement and payouts. |
| Reflector Oracle | Provides price data for settlement. |
| tUSDC Contract | Handles premium payments, vault funding, and payouts on Testnet. |

#### Integration Points

**Off-chain Integration**

The partner's trading interface connects to the TOSBI API to:

- Request protection quotes.
- Receive unsigned purchase transactions.
- Submit signed transactions.
- Retrieve protection status and settlement results.

**On-chain Integration**

The partner exposes position data through the `get_position` function. TOSBI uses this data for pricing, purchase verification, and settlement involving position status.

The partner may implement the Position Interface directly in its smart contract or through a separate adapter contract. See Section 7 for integration options.

#### System Boundaries

TOSBI has read-only access to the partner's position data. It does not modify, close, or liquidate trading positions.

The Pricer calculates premiums and signs quotes. The Protection Vault verifies quotes and enforces settlement and payout rules.

The Keeper automates settlement but does not determine payout amounts or have exclusive settlement rights. Other callers may trigger settlement under the same contract rules.

### 2.2. On-chain Components

#### Partner PerpDEX Contract

The PerpDEX Contract manages LONG and SHORT positions, including opening, partial closure, full closure, and liquidation.

The partner retains its existing trading logic and exposes position data compatible with the TOSBI Position Interface.

The PerpDEX Contract does not need to call the Protection Vault during normal trading operations.

#### Position Interface

The Position Interface exposes position data through the `get_position` function, including owner, asset, direction, size, price, and status.

TOSBI reads this data for:

- Protection pricing.
- Position ownership and eligibility verification.
- Position status checks during settlement.

The partner can implement the interface directly in its PerpDEX Contract or through a separate adapter contract.

The contract exposing the Position Interface must be allowlisted by the Protection Vault.

See Section 5 for the interface specification.

#### Protection Vault

The Protection Vault manages protection capital and executes protection operations on-chain.

| Function | Description |
|---|---|
| Quote Verification | Checks quote signatures, expiration, and validity. |
| Position Verification | Reads position data and checks protection eligibility. |
| Capital Management | Manages vault capital and enforces risk limits. |
| Capital Reservation | Reserves capital equal to the maximum payout (`max_payout`) of each protection. |
| Protection Management | Stores protection records and updates their status. |
| Settlement | Determines settlement outcomes using oracle prices and position data when required. |
| Payout | Calculates and transfers payouts within the defined payout limit. |
| Governance | Manages contract parameters, administrative permissions, supported assets, and PerpDEX allowlists. |

The Vault enforces protection rules independently of the Pricer and Keeper. Neither service can bypass contract verification or set payout amounts directly.

#### Reflector Oracle

Reflector provides price data for price verification and settlement.

The Protection Vault retrieves prices by asset and timestamp through the SEP-40 interface. Prices are normalized to seven decimal places for on-chain calculations.

Settlement prices follow the Vault's settlement rules rather than relying solely on prices reported by the partner.

Integrated assets must be supported by both Reflector and the Protection Vault.

#### tUSDC Contract

TOSBI uses tUSDC on Stellar Testnet through a Stellar Asset Contract (SAC).

| Operation | Description |
|---|---|
| Capital Deposit | Transfers capital into the Protection Vault. |
| Premium Payment | Collects protection premiums from traders. |
| Fee Payment | Distributes fees according to the vault configuration. |
| Protection Payout | Transfers payouts from the Vault to traders. |
| Capital Withdrawal | Allows the vault owner to withdraw available capital subject to contract rules. |

All financial operations in this integration use testnet assets with no real monetary value.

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
