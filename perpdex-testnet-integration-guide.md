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

- **Off-chain:** TypeScript SDK, API, protection pricing, quote signing, transaction preparation, settlement automation, event indexing, and off-chain storage.
- **On-chain:** Quote and position verification, capital management, settlement, and payouts.

#### System Architecture Diagram

```mermaid
flowchart TB
    subgraph OFF["Off-chain Layer"]
        direction LR
        subgraph Partner["Partner"]
            UI["Trading UI<br/>Trade & Protect"]
            Wallet["Trader Wallet"]
            SDK["TypeScript SDK<br/>@tosbi/sdk"]
            UI <-->|Transaction signing| Wallet
            UI --> SDK
        end
        subgraph Worker["TOSBI Worker"]
            API["Worker API / Indexer API"]
            Pricer["Pricer"]
            Keeper["Keeper"]
            Indexer["Indexer"]
            KV["Cloudflare KV"]
            DB["Cloudflare D1"]
            API <--> Pricer
            Pricer --> KV
            Keeper --> KV
            Keeper --> DB
            Indexer --> DB
            API -->|History and metrics| DB
        end
        SDK <-->|1. HTTP API| API
    end

    RPC["Stellar Testnet RPC<br/>Read / Simulate / Submit / Events"]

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
    Indexer -->|Read events| RPC
    SDK -.->|Direct contract reads| RPC
    UI -->|Trading transactions| RPC
    RPC --> Positions
    RPC --> PI
    RPC --> Vault

    classDef partner fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef tosbi fill:#ccfbf1,stroke:#0d9488,color:#134e4a
    classDef external fill:#f1f5f9,stroke:#94a3b8,color:#334155
    class UI,Positions,PI partner
    class SDK,API,Pricer,Keeper,Indexer,Vault tosbi
    class Wallet,RPC,Oracle,USDC,KV,DB external
```

*Figure 1. Partner PerpDEX Testnet Integration Architecture.*

#### System Components

| Component | Description |
|---|---|
| Partner Trading UI | Allows traders to purchase and monitor protection. |
| Trader Wallet | Signs and authorizes trader transactions. |
| TypeScript SDK (`@tosbi/sdk`) | Supports quote requests, transaction submission, and protection queries. |
| TOSBI API | Handles quote requests, transaction preparation, submission, and protection queries. |
| Pricer | Calculates premiums using position data, protection parameters, market data, and vault risk conditions. Signs quotes for on-chain verification. |
| Keeper | Monitors active protections and submits settlement transactions when applicable. |
| Indexer | Synchronizes protection and settlement data from the blockchain. |
| Cloudflare KV | Stores pricing and risk data and Keeper cursors. |
| Cloudflare D1 | Stores Keeper logs, protection history, and settlement data. |
| Stellar RPC | Provides blockchain data access, transaction simulation, and submission. |
| PerpDEX Contract | Manages trading positions and their lifecycle. |
| Position Interface | Exposes trading position data through a read-only interface. |
| Protection Vault | Verifies quotes and positions, reserves capital, stores protection records, and executes settlement and payouts. |
| Reflector Oracle | Provides price data for settlement. |
| tUSDC Contract | Handles premium payments, vault funding, and payouts on Testnet. |

#### Integration Points

**Off-chain Integration**

The partner's trading interface uses `@tosbi/sdk` to connect to the Worker API, read contract data through Stellar RPC, and query the Indexer API. The integration supports:

- Request protection quotes.
- Receive unsigned purchase transactions.
- Submit signed transactions.
- Retrieve protection status, history, and settlement results.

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
| Price Verification | Verifies the protection start price against Reflector Oracle data. |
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

#### Partner Trading UI

The partner integrates protection features into its trading interface using the TOSBI SDK.

The trading interface includes:

- A Protect action on open positions.
- Protection duration and coverage range selectors.
- Premium, fee, maximum payout, and quote expiration countdown.
- Transaction signing and submission.
- A Protected badge showing expiry and maximum payout.
- Settlement results, payout amounts, and transaction links.
- Error messages for each rejection reason.

#### Trader Wallet

The trader reviews and signs the unsigned protection purchase transaction using their wallet before submitting it through the TOSBI API.

The SDK and API do not store trader private keys or sign transactions on behalf of traders.

#### TypeScript SDK

`@tosbi/sdk` is a TypeScript package for browsers and Node.js. It handles API requests and contract encoding through the Worker API, Stellar Contract Bindings, and Indexer API.

| Function | Returns | Data Source |
|---|---|---|
| `getQuote({ positionId, duration, amount, rangeBps })` | Signed quote, price breakdown, unsigned `buy_protection` transaction, or typed rejection. | Worker API |
| `submit(signedXdr)` | Transaction receipt. | Worker API |
| `getProtection(id)` | `Protection` | Protection Vault |
| `listProtections(trader)` | `Protection[]` | Indexer API |
| `vaultState()` | Capital, reserved, locked, and caps headroom. | Protection Vault |

The SDK defines one typed error class per contract error name. Transaction signing remains the responsibility of the trader's wallet.

See Section 8 for SDK configuration, data types, and usage.

#### TOSBI API

The API runs on Cloudflare Workers and handles:

- Protection quote requests.
- Unsigned transaction preparation.
- Signed transaction submission.
- Protection and vault state queries.
- Protection history and metrics queries.

The API reads contract data, simulates transactions, and submits transactions through Stellar RPC.

See Section 8 for API endpoints, requests, and responses.

#### Pricer

The Pricer calculates protection premiums using:

- Position data from the Position Interface.
- Protection parameters selected by the trader.
- Vault capital and exposure.
- Volatility tables.
- Market depth and volatility shock.

The Pricer calculates the premium, fee, coverage range, and maximum payout, then signs the quote using its Ed25519 key.

Quotes expire after 30 seconds.

The Protection Vault verifies the quote signature, quote validity, position eligibility, and capital limits before creating a protection record.

#### Keeper

The Keeper runs every minute on Cloudflare Workers. It checks active protections and position status, then submits `settle` or `settle_early` transactions when applicable.

Each run and settlement attempt is recorded in Cloudflare D1. Failed settlements are logged and retried in subsequent runs when applicable.

The Keeper account pays transaction fees in XLM.

Settlement is permissionless. Any Stellar account can call `settle` or `settle_early` if the contract conditions are met.

The Protection Vault calculates payouts, releases reserved capital, and prevents duplicate payouts.

#### Indexer

The Indexer reads Protection Vault events through Stellar RPC and stores protection data in Cloudflare D1.

| Event | Operation |
|---|---|
| `Minted` | Records new protection purchases. |
| `Settled` | Updates settlement status, settlement price, payout, and transaction details. |

The Indexer runs every minute and resumes synchronization from the saved ledger cursor.

The Indexer provides protection history and metrics through the Indexer API. See Section 2.4 for the available metrics.

The Protection Vault is the source of truth for protection status. Indexed data may lag behind the blockchain.

Use `listProtections(trader)` to retrieve protection history and `getProtection(id)` to read the current contract state.

#### Off-chain Storage

| Storage | Stored Data |
|---|---|
| Cloudflare KV | Volatility tables, market depth, volatility shock, and Keeper cursors. |
| Cloudflare D1 | Keeper logs, protection records, settlement data, and Indexer cursor. |

Financial amounts are stored in D1 as decimal strings.

Protection capital and financial state remain on-chain in the Protection Vault.

#### External Services

| Service | Description |
|---|---|
| Stellar RPC | Contract reads, transaction simulation, transaction submission, and event retrieval. |
| Market Data Providers | Historical price and liquidity data used for pricing and risk management. |
| Cloudflare | Worker runtime, scheduled tasks, and off-chain storage. |

Market data is used for protection pricing. Settlement prices are determined by the Protection Vault using Reflector Oracle data.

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

#### Protection Quote

The trader requests a protection quote for an open position on the partner PerpDEX. No premium is collected, capital reserved, or protection created during this process.

**Sequence Diagram**

```mermaid
sequenceDiagram
    participant UI as Partner UI
    participant SDK as @tosbi/sdk
    participant API as Worker API
    participant P as Pricer
    participant KV as Cloudflare KV
    participant RPC as Stellar RPC

    UI->>SDK: getQuote(params)
    SDK->>API: POST /api/quote
    API->>P: Request quote
    P->>RPC: Read position, vault state, and exposure
    RPC-->>P: Contract data
    P->>KV: Read pricing and risk data
    KV-->>P: Volatility tables, depth, and shock
    P->>P: Calculate premium, fee, and maximum payout
    P->>P: Sign quote
    P-->>API: Signed quote and price breakdown
    API->>RPC: Simulate buy_protection
    RPC-->>API: Simulation result

    alt Simulation successful
        API-->>SDK: Signed quote and unsigned transaction
        SDK-->>UI: Quote and transaction
    else Contract rejection
        API-->>SDK: Rejection details
        SDK-->>UI: Typed rejection
    end
```

**Request Parameters**

| Parameter | Description |
|---|---|
| `positionId` | Trading position ID. |
| `duration` | Protection duration. |
| `amount` | Protected amount. |
| `rangeBps` | Coverage range in basis points. |

**Flow**

1. The trader selects an open position and enters the protection parameters.
2. The partner UI calls `getQuote()` through `@tosbi/sdk`.
3. The SDK sends a request to `POST /api/quote`.
4. The Pricer reads position data, vault state, and exposure through Stellar RPC, and retrieves pricing and risk data from Cloudflare KV.
5. The Pricer calculates the premium, fee, coverage range, and maximum payout, then signs the quote using its Ed25519 key.
6. The Worker API prepares and simulates the `buy_protection` transaction.
7. The SDK returns the result to the partner UI.
8. The UI displays the premium, fee, maximum payout, and quote expiration countdown.

**Response**

| Field | Description |
|---|---|
| Quote | Protection parameters. |
| Signature | Pricer's Ed25519 signature. |
| Price breakdown | Pricing details. |
| Unsigned transaction | Purchase transaction for wallet signing. |
| Typed rejection | Contract rejection details. |

**Quote Rules**

- Quotes are valid for 30 seconds from `quoted_at`.
- The Pricer signs the quote, not the purchase transaction.
- Transaction simulation does not change on-chain state.
- Expired quotes require a new quote request.
- A successful simulation does not guarantee purchase success. Position and vault state may change before transaction execution.

#### Protection Purchase

The trader purchases protection using the signed quote and unsigned transaction returned by the Protection Quote flow.

**Sequence Diagram**

```mermaid
sequenceDiagram
    actor T as Trader
    participant UI as Partner UI
    participant W as Trader Wallet
    participant SDK as @tosbi/sdk
    participant API as Worker API
    participant RPC as Stellar RPC
    participant V as Protection Vault
    participant PI as Position Interface
    participant O as Reflector Oracle
    participant USDC as tUSDC Contract

    T->>UI: Confirm purchase
    UI->>W: Unsigned transaction
    W-->>UI: Signed XDR
    UI->>SDK: submit(signedXdr)
    SDK->>API: POST /api/submit
    API->>RPC: Submit transaction
    RPC->>V: buy_protection(quote, sig)
    V->>V: Verify authorization and quote
    V->>V: Check capital and risk limits
    V->>PI: get_position(positionId)
    PI-->>V: Position data
    V->>V: Verify position
    V->>O: Read oracle price
    O-->>V: Price and timestamp
    V->>V: Verify start price
    V->>V: Reserve capital and create protection
    V->>USDC: Transfer premium and fee
    V->>V: Emit Minted event
    V-->>RPC: Protection ID
    RPC-->>API: Transaction result
    API-->>SDK: Receipt
    SDK-->>UI: Receipt
    UI-->>T: Purchase result
```

**Flow**

1. The trader reviews the premium, fee, duration, and maximum payout.
2. The partner UI sends the unsigned transaction to the trader's wallet for signing.
3. The partner UI calls `submit(signedXdr)` through `@tosbi/sdk`.
4. The SDK sends the signed transaction to `POST /api/submit`.
5. The Worker API submits the transaction through Stellar RPC.
6. The Protection Vault executes `buy_protection` and verifies the quote, capital limits, and position.
7. The Vault reserves capital equal to `max_payout`, updates exposure and wallet reserves, and creates the protection record.
8. The Vault transfers the premium and fee through the tUSDC Contract.
9. The Vault emits a `Minted` event and returns the protection ID.
10. The Worker API returns the transaction receipt through the SDK.

**On-chain Verification**

| Check | Description |
|---|---|
| Authorization | Trader authorization. |
| Quote Signature | Pricer's Ed25519 signature. |
| Quote Validity | Expiration, parameters, nonce, and purchase conditions. |
| Capital and Risk Limits | Available capital and risk limits. |
| Position | Ownership, status, and eligibility through `get_position`. |
| Start Price | Validates the protection start price against Reflector Oracle data. |

**Premium and Fee Transfers**

```mermaid
flowchart TD
    T["Trader Wallet"]
    V["Protection Vault"]
    O["Vault Owner"]
    R["Treasury"]

    T -->|Premium| V
    T -->|Owner fee share| O
    T -->|Treasury fee share| R
```

| Payment | Recipient |
|---|---|
| Premium | Protection Vault |
| Owner fee share | Vault Owner |
| Treasury fee share | Treasury |

All payments use tUSDC. Fee distribution follows the Vault configuration.

**Response**

| Field | Description |
|---|---|
| `hash` | Transaction hash. |
| `status` | Transaction status. |
| `ledger` | Transaction ledger, if available. |
| `createdAt` | Ledger close timestamp, if available. |
| `result` | Protection ID on successful purchase. |

**Purchase Rules**

- The trader authorizes and signs the purchase transaction.
- The Vault verifies the quote and position at execution time.
- Capital reservation, protection creation, and token transfers occur in the same transaction.
- Failed transactions roll back protection purchase state changes.
- The partner UI confirms the purchase only when the transaction status is `SUCCESS`.
- Protection remains subject to the activation delay after purchase.

See Section 6 for activation and lifecycle rules.

#### Protection Tracking

The partner UI retrieves protection records through `@tosbi/sdk`.

| Function | Description | Data Source |
|---|---|---|
| `getProtection(id)` | Reads the current protection state. | Protection Vault |
| `listProtections(trader)` | Retrieves protection history. | Indexer API |

**Sequence Diagram**

```mermaid
sequenceDiagram
    actor T as Trader
    participant UI as Partner UI
    participant SDK as @tosbi/sdk
    participant RPC as Stellar RPC
    participant V as Protection Vault
    participant API as Indexer API
    participant DB as Cloudflare D1

    T->>UI: View protection history
    UI->>SDK: listProtections(trader)
    SDK->>API: GET /api/protections?trader=...
    API->>DB: Query protection records
    DB-->>API: Protection records
    API-->>SDK: Protection list
    SDK-->>UI: Protection list

    T->>UI: View protection details
    UI->>SDK: getProtection(id)
    SDK->>RPC: Read contract
    RPC->>V: protection(id)
    V-->>RPC: Protection record
    RPC-->>SDK: Contract data
    SDK-->>UI: Protection details
    UI-->>T: Protection details
```

**Flow**

1. The partner UI calls `listProtections(trader)`.
2. The SDK sends a request to `GET /api/protections?trader=...`.
3. The Indexer API queries Cloudflare D1 and returns the protection list.
4. The partner UI calls `getProtection(id)` to check the current protection state.
5. The SDK calls `protection(id)` using Stellar Contract Bindings through Stellar RPC.
6. The UI displays the protection details.

**Protection Status**

| Status | Value | Description |
|---|---|---|
| `Active` | 0 | Protection has not been settled. |
| `Settled` | 1 | Protection has been settled. |

The status remains `Active` before activation and after expiry until settlement occurs.

The partner UI must consider `t_active` and `t_expire` alongside `status` when displaying protection coverage.

**Protection Information**

| Information | Data Field |
|---|---|
| Protection ID | `id` |
| Position ID | `position_id` |
| Status | `status` |
| Activation Time | `t_active` |
| Expiration Time | `t_expire` |
| Maximum Payout | `max_payout` |
| Settlement Price | `settle_price` |
| Payout | `payout` |
| Settlement Transaction | `settle_tx` from the Indexer |

The partner UI displays the Protected badge, expiration time, and maximum payout for protected positions.

After settlement, the UI displays the payout and settlement transaction link when available from the Indexer.

**Tracking Rules**

- The Protection Vault is the source of truth for protection status.
- Indexed records may lag behind on-chain data.
- Use `getProtection(id)` for current protection status.
- Use `listProtections(trader)` for protection history.
- Read operations do not require trader signatures.

See Section 6 for activation, expiry, and settlement rules.

#### Protection Settlement

TOSBI handles settlement at protection expiry or when early settlement conditions are met. The partner does not need to implement settlement logic or call the Protection Vault when closing a position.

**Sequence Diagram**

```mermaid
sequenceDiagram
    participant K as Keeper
    participant RPC as Stellar RPC
    participant V as Protection Vault
    participant PI as Position Interface
    participant O as Reflector Oracle
    participant U as tUSDC Contract

    K->>RPC: Read active protections
    RPC-->>K: Protection data

    opt Position check required
        K->>RPC: Read position data
        RPC-->>K: Position data
    end

    alt Expiry settlement
        K->>RPC: Submit settle(id)
    else Early settlement
        K->>RPC: Submit settle_early(id)
    end

    RPC->>V: Execute settlement
    alt Expiry settlement
        V->>PI: Read position data
        alt Position data available
            PI-->>V: Position data
            V->>V: Validate position data
        else Position read fails
            PI-->>V: Read failure
            V->>V: Continue expiry settlement
        end
    else Early settlement (successful position read)
        V->>PI: Read position data
        PI-->>V: Position data
        V->>V: Validate position data
    end
    V->>V: Verify settlement conditions

    opt Oracle data required
        V->>O: Read price data
        O-->>V: Oracle data
    end

    V->>V: Calculate settlement result

    opt Payout greater than zero
        V->>U: Transfer tUSDC to trader
    end

    V->>V: Update protection state
    V->>V: Emit Settled event
    V-->>RPC: Settlement result
    RPC-->>K: Transaction receipt
```

**Flow**

1. The Keeper monitors active protections.
2. The Keeper submits `settle(id)` or `settle_early(id)` when applicable.
3. The Protection Vault reads position data and validates it as required by the settlement rules.
4. The Vault determines the settlement result using position data and Reflector Oracle prices as required by the settlement rules.
5. The Vault transfers tUSDC to the trader if a payout is due.
6. The Vault updates the protection state and emits a `Settled` event upon final settlement.
7. The partner UI retrieves and displays the settlement result.

**Settlement Types**

| Type | Description |
|---|---|
| Expiry Settlement | Settlement at protection expiry. |
| Early Settlement | Settlement before expiry due to position closure, liquidation, or eligible position reduction. |

**Partner Requirements**

The partner provides position data through the Position Interface.

| Field | Description |
|---|---|
| `owner` | Position owner. |
| `asset` | Trading asset. |
| `direction` | LONG or SHORT. |
| `size` | Current position size. |
| `status` | Position status. |
| `close_ts` | Close timestamp. |
| `close_price` | Close price. |

**Settlement Rules**

- Settlement is permissionless.
- The partner is not required to trigger settlement.
- Positions closed before expiry follow the applicable close-time settlement rules.
- If position data cannot be retrieved, expiry settlement uses the expiry TWAP.
- Payouts are transferred directly to the trader.
- Use `getProtection(id)` to retrieve protection status and payout.
- Retrieve settlement transaction links from the Indexer.

See Section 5 for the Position Interface and Section 6 for position lifecycle rules.

#### Event Indexing

The Indexer reads Protection Vault events every minute and stores protection records in Cloudflare D1.

**Sequence Diagram**

```mermaid
sequenceDiagram
    participant V as Protection Vault
    participant RPC as Stellar RPC
    participant I as Indexer
    participant DB as Cloudflare D1
    participant API as Indexer API
    participant SDK as @tosbi/sdk
    participant UI as Partner UI

    V->>V: Emit Minted or Settled event

    loop Every minute
        I->>RPC: getEvents
        RPC-->>I: Contract events
        opt Additional data required
            I->>RPC: Read protection(id)
            RPC-->>I: Protection data
        end
        I->>DB: Update protection records
    end

    UI->>SDK: listProtections(trader)
    SDK->>API: GET /api/protections?trader=...
    API->>DB: Query protection records
    DB-->>API: Protection records
    API-->>SDK: Protection list
    SDK-->>UI: Protection history
```

**Flow**

1. The Protection Vault emits a `Minted` or `Settled` event.
2. The Indexer retrieves events through Stellar RPC.
3. The Indexer updates protection records in Cloudflare D1.
4. The partner queries records through the SDK or Indexer API.
5. The partner UI displays protection history and settlement results.

**Contract Events**

| Event | Description |
|---|---|
| `Minted` | Protection purchase. |
| `Settled` | Settlement result and payout. |

**Data Access**

| Interface | Description |
|---|---|
| `listProtections(trader)` | Trader protection history. |
| `GET /api/protections?trader=...` | Protection records by trader address. |
| `GET /api/metrics?from=&to=` | Metrics by time range. |

**Metrics**

| Metric | Description |
|---|---|
| `protections_sold` | Number of protection purchases. |
| `unique_traders` | Number of unique traders. |
| `repeat_traders` | Number of traders with more than one protection purchase. |
| `premium_total` | Total premiums. |
| `fees_total` | Total fees. |
| `payouts_total` | Total payouts. |
| `loss_ratio` | Loss ratio. |
| `active_reserved` | Active reserved capital. |

The partner does not need to run an Indexer. Read operations do not require trader signatures.

Indexed records may lag behind on-chain data. Use `getProtection(id)` to read the current protection status directly from the Protection Vault.

See Section 8 for API endpoints and response types.
