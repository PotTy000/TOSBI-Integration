# TOSBI — Tài liệu tích hợp PerpDEX trên Testnet

> Trạng thái: Bản nháp cấu trúc (tiếng Việt), chờ phê duyệt. Mục tiêu và nội dung chính dưới đây định hướng việc viết từng chương, không phải các thông số hay cam kết kỹ thuật đã được xác minh.

## 1. Overview

### 1.1. Introduction to TOSBI

TOSBI is a position protection layer for PerpDEXs on Stellar. Traders can purchase protection for their long or short positions to reduce losses from adverse price movements within predefined coverage limits.

Integrating TOSBI allows PerpDEXs to offer position protection directly through their trading interfaces without developing their own protection system.

### 1.2. Purpose of This Guide

This guide provides PerpDEX partners with the technical information needed to assess compatibility, integrate TOSBI, and test and verify the integration on Stellar Testnet.

### 1.3. Integration Scope

The integration covers the following capabilities:

- Position verification.
- Protection quotes and purchases for long and short positions.
- Protection status tracking.
- Settlement at expiry.
- Early settlement.
- Automated settlement through the keeper.
- Payouts in tUSDC, subject to maximum payout limits.

This guide covers Stellar Testnet only.

## 2. Integration Architecture

### 2.1. Architecture Overview

TOSBI integrates with PerpDEXs on Stellar Testnet through two interfaces:

- Worker API (off-chain): Connects the PerpDEX trading interface to TOSBI.
- Position Interface (on-chain): Allows TOSBI to read position data.

```mermaid
flowchart TB
    Wallet["Trader Wallet"]

    subgraph OFF["Off-chain"]
        UI["PerpDEX Trading Interface"]

        subgraph Worker["TOSBI Worker"]
            API["HTTP API"]
            Pricer["Pricer"]
            Keeper["Keeper"]
            API --- Pricer
        end

        RPC["Stellar RPC"]
    end

    subgraph ON["Stellar Testnet (On-chain)"]
        subgraph PDX["PerpDEX"]
            Position["Position Interface"]
        end

        subgraph TOSBI["TOSBI"]
            Vault["Protection Vault"]
        end

        subgraph EXT["External Contracts"]
            Oracle["Reflector Oracle"]
            Token["tUSDC Token Contract"]
        end
    end

    Wallet <--> UI
    UI <-->|"HTTP API"| API

    API <--> RPC
    Keeper <--> RPC

    RPC --> Position
    RPC --> Vault

    Vault --> Position
    Vault --> Oracle
    Vault --> Token
```

*Figure 1. PerpDEX and TOSBI integration architecture on Stellar Testnet.*

PerpDEX can implement the Position Interface in its own contract or in a separate adapter contract it owns.

### 2.2. Architecture Components

#### Off-chain Components

| Component | Description |
|---|---|
| PerpDEX Trading Interface | Allows traders to buy and track protection. |
| Trader Wallet | Signs trader transactions. |
| TOSBI Worker API | Provides HTTP endpoints for protection services. |
| TOSBI Pricer | Calculates and signs protection quotes. |
| TOSBI Keeper | Monitors protections and submits settlement transactions automatically. |
| Stellar RPC | Reads on-chain data, simulates and submits transactions. |

The HTTP API, Pricer, and Keeper run within the TOSBI Worker.

#### On-chain Components

| Component | Description |
|---|---|
| PerpDEX Position Contract | Stores and manages trading positions. |
| Position Interface | Provides read access to position data. |
| TOSBI Protection Vault | Verifies quotes and positions, manages protection and reserved capital, calculates payouts, and executes settlement. |
| Reflector Oracle | Provides price data through the SEP-40 interface. |
| tUSDC Token Contract | Stellar Asset Contract for premium, fee, and payout transfers. |

### 2.3. Integration Points

| Integration Point | Provider | Consumer |
|---|---|---|
| Worker API | TOSBI | PerpDEX Trading Interface |
| Position Interface | PerpDEX | TOSBI Worker, Protection Vault |

#### Worker API (Off-chain)

The PerpDEX Trading Interface uses the Worker API to:

- Request protection quotes.
- Receive unsigned purchase transactions after successful transaction preparation.
- Submit signed transactions and receive transaction results.
- Query protection data.

If transaction simulation fails, the API returns rejection details instead of an unsigned transaction.

#### Position Interface (On-chain)

| Component | Purpose |
|---|---|
| TOSBI Pricer | Reads position data for protection pricing. |
| TOSBI Protection Vault | Verifies positions during protection purchases and reads position data as needed for settlement. |
| TOSBI Keeper | Reads position states to identify early settlement conditions. |

The TOSBI Worker reads position data through Stellar RPC. The Protection Vault reads position data through contract-to-contract calls.

### 2.4. High-Level Data Flow

The diagram shows how data and assets move between PerpDEX, TOSBI, and smart contracts on Stellar Testnet.

```mermaid
flowchart TD
    UI["PerpDEX Trading Interface"]
    Wallet["Trader Wallet"]

    subgraph Worker["TOSBI Worker"]
        API["HTTP API"]
        Pricer["Pricer"]
        Keeper["Keeper"]
    end

    subgraph Stellar["Stellar Testnet"]
        Position["PerpDEX Position Interface"]
        Vault["Protection Vault"]
        Oracle["Reflector Oracle"]
        Token["tUSDC Token Contract"]
        Account["Trader Account"]
        Owner["Vault Owner"]
        Treasury["Treasury"]
    end

    UI -->|"Quote request"| API
    API -->|"Protection parameters"| Pricer
    Position -->|"Position data"| Pricer
    Vault -->|"Vault state and exposure"| Pricer
    Pricer -->|"Signed quote"| API
    API -->|"Quote response"| UI

    UI -->|"Unsigned transaction"| Wallet
    Wallet -->|"Signed transaction"| UI
    UI -->|"Signed transaction"| API
    API -->|"Purchase transaction"| Vault
    Vault -->|"Transaction result"| API

    Position -->|"Position data"| Vault
    Vault -->|"Protection state"| API
    API -->|"Protection data and transaction result"| UI

    Position -->|"Position state"| Keeper
    Vault -->|"Protection state"| Keeper
    Keeper -->|"Settlement transaction"| Vault
    Oracle -->|"Price data"| Vault

    Vault -->|"Token transfer calls"| Token

    Account -.->|"Premium"| Vault
    Account -.->|"Fee share"| Owner
    Account -.->|"Fee share"| Treasury
    Vault -.->|"Payout"| Account
```

*Figure 2. Data and asset flows between PerpDEX and TOSBI.*

Solid lines indicate data flows and contract calls. Dashed lines indicate tUSDC transfers through the Token Contract.

| Data Flow | Description |
|---|---|
| Position Data | Used for protection pricing, position verification, and settlement when needed. |
| Protection Quote | The Pricer calculates and signs the quote. The Worker API returns the quote with an unsigned transaction if preparation succeeds, or rejection details if simulation fails. |
| Purchase Transaction | The trader signs the transaction through their wallet. The Worker API submits the signed transaction to Stellar Testnet. |
| Premium and Fee | The trader pays the premium to the Protection Vault. The fee is distributed to the Vault Owner and Treasury according to the vault configuration. |
| Protection State | The Worker API reads protection data from the Protection Vault. |
| Settlement | The Keeper monitors protection expiry and position states to trigger settlement. The Protection Vault reads position and oracle data as needed and executes settlement. |
| Payout | The Protection Vault transfers tUSDC to the trader's account if a payout is due, subject to the maximum payout limit. |

The TOSBI Worker accesses smart contracts through Stellar RPC, which is not shown in the diagram.

### 2.5. System Boundaries

- PerpDEX manages trading positions. The Protection Vault stores protection state and settlement results.
- TOSBI reads position data through the Position Interface without modifying trading positions during protection operations.
- PerpDEX trading contracts do not need to implement protection pricing, settlement, or payout logic.
- Protection purchases require an allowlisted Position Interface contract.
- Protection purchases require trader authorization and a valid quote signed by the TOSBI Pricer.
- Anyone can trigger settlement if the Protection Vault conditions are met.

## 3. Responsibilities

### 3.1. TOSBI Responsibilities

- Provide and maintain the Protection Vault on Stellar Testnet.
- Provide and operate the Worker API, Pricer, and Keeper.
- Configure supported assets, the Reflector Oracle connection, and protection parameters in the Protection Vault.
- Allowlist the PerpDEX Position Interface contract and configure the Worker to connect to it.
- Provide Testnet connection details, technical documentation, a Mock PerpDEX demo, a reference implementation of the Position Interface, and tUSDC testing resources.
- Test TOSBI components and assist PerpDEX with integration issues.

### 3.2. PerpDEX Responsibilities

- Implement and maintain the Position Interface using the agreed integration approach.
- Provide accurate and up-to-date position data throughout the position lifecycle.
- Integrate the Worker API into the trading interface for protection quotes, purchases, status tracking, and settlement results.
- Connect trader wallets for transaction authorization and signing.
- Deploy the required contracts on Stellar Testnet and provide TOSBI with the connection details.
- Test and fix integration issues on the PerpDEX side.

### 3.3. Shared Responsibilities

- Check compatibility between TOSBI and PerpDEX.
- Agree on how to implement the Position Interface.
- Agree on supported assets, connection settings, Testnet resources, and protection capital for testing.
- Share technical details and resolve integration issues together.
- Run end-to-end tests covering the full protection lifecycle.
- Review test results, record on-chain transaction evidence, and confirm that the integration works as expected.

## 4. Integration Requirements

<!--
**Mục tiêu:** Giúp đối tác đánh giá khả năng tương thích và chuẩn bị các điều kiện cần thiết trước khi tích hợp.

**Nội dung chính:**
- Điều kiện về môi trường Stellar Testnet và tài nguyên cần thiết.
- Yêu cầu tương thích của position contract, dữ liệu và tài sản hỗ trợ.
- Các phương án kết nối Position Interface được xác nhận hỗ trợ.
- Thông tin kỹ thuật đối tác cần cung cấp và các điều kiện cấu hình hoặc cấp quyền cần thiết.
-->

### 4.1. Testnet Environment and Resources

- **Testnet environment:** PerpDEX contracts must be deployed on Stellar Testnet, with a trading interface available for integration and testing.
- **Testnet accounts:** Accounts must have enough testnet XLM to cover transaction fees and meet minimum balance requirements.
- **tUSDC:** Traders must have a trustline to the tUSDC asset used by TOSBI and enough tUSDC to pay the premium and fee. Payouts use the same asset.
- **Protection capital:** The Protection Vault must have enough available capital to reserve the maximum payouts for test protections. TOSBI and PerpDEX must agree on the source and amount of capital for testing.

Testnet XLM is available through Stellar Friendbot and test tUSDC through the TOSBI faucet.

### 4.2. Position Interface Compatibility

- **Position access:** TOSBI must be able to read on-chain position data without modifying the position. Position data must be readable without trader authorization. Position data must remain accessible after closure or liquidation for settlement.
- **Position ID:** Each position must have a unique ID within the Position Interface and follow the ID format required by TOSBI. Requests for unknown position IDs must fail.
- **Position ownership:** The position owner must be the trader account authorized to purchase protection.
- **Supported assets:** Asset symbols must match those supported by TOSBI and enabled in the Protection Vault. The current implementation supports XLM, BTC, and ETH.
- **Position data:** The interface must provide the correct direction (LONG or SHORT), size, entry price, mark price, and opening timestamp. The mark price must be kept up to date while the position is open.
- **Position lifecycle:** The interface must report the correct position status (Open, Closed, or Liquidated). A partial close must reduce the position size and keep the status Open. When a position is closed or liquidated, the status, close price, and close timestamp must be updated in the same transaction. A Closed or Liquidated position must not return to Open.

Position data must follow the structure, data types, and units defined in Section 5.

Protection can only be purchased for open positions owned by the trader that meet the purchase conditions of the Protection Vault.

### 4.3. Position Interface Integration Options

| Option | Description | Requirements |
|---|---|---|
| Native interface | Implement `get_position` directly in the PerpDEX Position Contract. | PerpDEX must be able to modify its existing contract. |
| Adapter contract | Deploy a separate contract owned by PerpDEX that reads and converts position data into the format required by TOSBI. | The adapter must have access to all required position data. |

The native interface has a smaller audit surface. The adapter requires additional testing and security review.

Both options must meet the compatibility requirements in Section 4.2 and the interface specification in Section 5.

TOSBI and PerpDEX must agree on the integration option before configuring the connection.

### 4.4. Worker API and Wallet Compatibility

- **API connectivity:** The PerpDEX trading interface must support HTTP requests to the TOSBI Worker API and handle JSON responses.
- **Protection interface:** Traders must be able to select a position, enter protection parameters, and view the premium, fee, maximum payout, and quote expiry before purchasing protection.
- **Wallet compatibility:** The trader's wallet must support Stellar Testnet and sign the transaction XDR returned by the Worker API. The trader must use a Stellar account with a G-address. The signing account must match the position owner. The purchase transaction must not require authorization from an address other than the trader's source account.
- **Transaction submission:** The trading interface must submit signed transaction XDR to the Worker API and handle transaction results.
- **Protection tracking:** The trading interface must display protection status, expiry, payout, and settlement transaction links when available.
- **Error handling:** The trading interface must handle API errors, transaction rejections, expired quotes, and wallet signing errors.

Direct browser requests to the Worker API from a different origin require cross-origin support.

PerpDEX can use Freighter or another compatible wallet.

### 4.5. Integration Configuration

| Provider | Required information |
|---|---|
| TOSBI | Worker API base URL, Stellar Testnet network configuration, Protection Vault contract ID, Reflector Oracle contract ID, tUSDC asset code, issuer, token contract ID, supported assets, and protection parameters. |
| PerpDEX | Position Interface contract ID, integration option, supported assets, mark price source, Position Interface documentation, and Testnet trading interface access details. |

Before integration testing:

- The Position Interface contract must be allowlisted in the Protection Vault.
- The TOSBI Worker must use the correct Position Interface and Protection Vault contract IDs.
- Selected assets must be enabled in the Protection Vault, supported by the Pricer, and have price data available from Reflector Oracle.
- All integration components must use Stellar Testnet. Protection payments and payouts must use the tUSDC asset specified by TOSBI.

Both parties must identify technical contacts for configuration, testing, and integration support.

See Section 8 for Testnet connection details and reference resources.

## 5. Technical Interfaces

<!--
**Mục tiêu:** Cung cấp đủ technical context để Developer và AI Coding Agent triển khai kết nối chính xác.

**Nội dung chính:**
- Position Interface: function signatures, required fields, data types, units và validation rules.
- API: endpoints, request/response schemas, authorization và error responses.
- SDK (nếu được xác nhận cung cấp): interface và các chức năng cần thiết.
- Smart contract interfaces, protection state và events cần thiết để tích hợp.
-->

### 5.1. Position Interface

#### 5.1.1. Function Signature and Position ID

PerpDEX must provide the following function:

```rust
fn get_position(env: Env, position_id: BytesN<32>) -> Position;
```

| Parameter | Data type | Description |
|---|---|---|
| `env` | `Env` | Soroban execution environment. |
| `position_id` | `BytesN<32>` | ID of the position to retrieve. |
| Return value | `Position` | Position data corresponding to the specified ID. |

The function must not require trader authorization or modify the trading position.

The position ID must:

- Be exactly 32 bytes in length.
- Uniquely identify a position within the Position Interface contract.
- Remain consistent throughout the position lifecycle.
- Use a 64-character lowercase hexadecimal string without the `0x` prefix when passed to the Worker API.

If a position does not exist or cannot be retrieved, the function must fail instead of returning a placeholder position. The Protection Vault uses `try_get_position` to handle Position Interface call failures.

Both the native interface and adapter contract must use the same function signature and data structure.

#### 5.1.2. Position Data Structure

The Position Interface must return the following structure:

```rust
pub struct Position {
    pub owner: Address,
    pub asset: Symbol,
    pub direction: Direction,
    pub size: i128,
    pub entry_price: i128,
    pub mark_price: i128,
    pub status: PositionStatus,
    pub open_ts: u64,
    pub close_price: Option<i128>,
    pub close_ts: Option<u64>,
}
```

| Field | Data type | Description |
|---|---|---|
| `owner` | `Address` | Position owner's address. Must be the trader's Stellar G-address for Worker API integration. |
| `asset` | `Symbol` | Underlying asset symbol. Must match an asset enabled in the Protection Vault. |
| `direction` | `Direction` | Position direction. |
| `size` | `i128` | Position size in underlying asset units, with 7 decimals. |
| `entry_price` | `i128` | Entry price in USDC per unit of the underlying asset, with 7 decimals. |
| `mark_price` | `i128` | Mark price in USDC per unit of the underlying asset, with 7 decimals. |
| `status` | `PositionStatus` | Current position status. |
| `open_ts` | `u64` | Position opening timestamp in Unix seconds. |
| `close_price` | `Option<i128>` | Closing or liquidation price in USDC per unit of the underlying asset, with 7 decimals. |
| `close_ts` | `Option<u64>` | Closing or liquidation timestamp in Unix seconds. |

Field names, data types, and enum values must match the TOSBI Soroban contract types.

**Direction**

| Value | Numeric representation |
|---|---:|
| `Long` | 0 |
| `Short` | 1 |

**PositionStatus**

| Value | Numeric representation |
|---|---:|
| `Open` | 0 |
| `Closed` | 1 |
| `Liquidated` | 2 |

Both enums use `u32` representations.

**Units and Decimal Precision**

Position sizes and prices use fixed-point integers with 7 decimals. The actual value is the on-chain value divided by 10,000,000.

| Data | Actual value | On-chain value |
|---|---:|---:|
| Position size | 5,000 XLM | `50000000000` |
| Entry price | 0.20 USDC/XLM | `2000000` |
| Mark price | 0.18 USDC/XLM | `1800000` |
| Close price | 0.175 USDC/XLM | `1750000` |

The `size` field represents the quantity of the underlying asset, not the position notional, margin, or collateral denominated in USDC.

Timestamps use Unix seconds, not milliseconds or ledger sequence numbers.

#### 5.1.3. Position Lifecycle and Validation

The Position Interface must return accurate position data throughout the position lifecycle.

| Operation | Status | Data requirements |
|---|---|---|
| Open | `Open` (0) | Set `owner`, `asset`, `direction`, `size`, `entry_price`, `mark_price`, and `open_ts`. Set `close_price` and `close_ts` to `None`. |
| Partial close | `Open` (0) | Reduce `size` to the remaining position size. |
| Close | `Closed` (1) | Set `close_price` and `close_ts` in the same transaction that closes the position. |
| Liquidation | `Liquidated` (2) | Set `close_price` and `close_ts` in the same transaction that liquidates the position. |

Position data must meet the following requirements:

- An open position must have a positive `size` and `mark_price`.
- The `mark_price` must be kept up to date while the position is open.
- The asset symbol must match an asset enabled in the Protection Vault and supported by the Pricer.
- The `open_ts` must reflect the position opening time.
- Both `close_price` and `close_ts` must have values when the position is closed or liquidated.
- A closed or liquidated position must not return to `Open`.
- Position data must remain accessible after closure or liquidation for settlement.

See Section 5.3.4 for settlement rules.

#### 5.1.4. Purchase Eligibility

The Worker uses the position owner, asset, direction, size, and mark price to generate protection quotes.

Quotes require an open position with a valid mark price. The requested protected amount must not exceed the position notional at the time of quoting.

The Protection Vault verifies position data again when executing `buy_protection`.

| Validation | Condition | Contract error |
|---|---|---|
| Supported asset | The asset is enabled in the Vault. | `AssetDisabled` (16) |
| Allowed PerpDEX | The Position Interface contract is allowlisted. | `PerpdexNotAllowed` (17) |
| Position availability | The position can be retrieved by its ID. | `PositionUnavailable` (29) |
| Position status | `position.status == Open` | `PositionNotOpen` (30) |
| Position ownership | `position.owner == quote.trader` | `PositionOwnerMismatch` (31) |
| Asset match | `position.asset == quote.asset` | `PositionAssetMismatch` (32) |
| Direction match | `position.direction == quote.direction` | `PositionDirectionMismatch` (33) |
| Sufficient size | `position.size >= quote.qty` | `PositionSizeInsufficient` (34) |
| Mark price tolerance | The mark price is within the permitted deviation from the quoted start price. | `MarkMoved` (19) |
| Minimum position age | The position meets the minimum age requirement. | `PositionTooNew` (20) |
| Existing protection | The position has no active protection. | `AlreadyCovered` (21) |

**Mark Price Tolerance**

```text
abs(mark_price - p_start) * 10000 <= p_start * mark_tol_bps
```

`p_start` is the start price in the signed quote.

A `mark_tol_bps` value of 50 allows a maximum deviation of 0.5% from `p_start`.

**Minimum Position Age**

```text
current_ledger_timestamp >= open_ts + min_position_age
```

`min_position_age` is measured in seconds. The SOW2 requirement is 60 seconds.

**Existing Protection**

Each position can have only one active protection at a time within the same Protection Vault. A position is identified by its Position Interface contract address and `position_id`.

An open position can receive new protection after its previous protection has been settled, provided that all purchase conditions are met.

Validation parameter values depend on the Protection Vault configuration.

See Sections 5.2 and 5.3 for additional quote constraints, capacity limits, and authorization requirements.

### 5.2. Worker API

#### 5.2.1. API Conventions and Data Encoding

All Worker API endpoints use the `/api` prefix. POST requests accept JSON objects. GET requests use query parameters. Responses are returned in JSON.

**Data Encoding**

| Data | JSON representation |
|---|---|
| Stellar account address | G-address string |
| Stellar contract address | C-address string |
| Position ID | 64-character lowercase hexadecimal string |
| Protection ID | Decimal string |
| On-chain `i128` | Decimal string |
| On-chain `u64` | Decimal string |
| On-chain `u32` | Number |
| Boolean | Boolean |
| Transaction XDR | Base64 string |
| Pricer signature | 128-character hexadecimal string |

Request amounts use decimal strings with up to 7 decimal places. On-chain amounts, quantities, and prices in responses use scaled integer strings with 7 decimals.

| Data | Value | Representation |
|---|---|---|
| Request amount | 500 USDC | `"500"` |
| Request amount | 12.5 USDC | `"12.5"` |
| Response amount | 500 USDC | `"5000000000"` |
| Response price | 0.20 USDC/XLM | `"2000000"` |

Use integer arithmetic or `BigInt` to preserve the precision of `i128` and `u64` values.

Timestamps use Unix seconds. Durations are measured in seconds. 10,000 basis points (bps) equals 100%.

#### 5.2.2. Available Endpoints

**Partner Integration**

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/state` | Retrieve Vault state, configuration, and wallet information. |
| GET | `/api/position` | Retrieve position data from the configured Position Interface. |
| POST | `/api/quote` | Generate a protection quote and prepare an unsigned purchase transaction. |
| POST | `/api/submit` | Submit a signed transaction and return its result. |
| GET | `/api/protection` | Retrieve a protection record by ID. |
| GET | `/api/settled-events` | Retrieve settlement events and transaction hashes. |
| POST | `/api/tx` | Prepare settlement transactions. |

**Testnet Utilities**

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/tx` with action `trust` | Prepare a tUSDC trustline transaction. |
| POST | `/api/faucet` | Provide tUSDC to a Testnet account. |

**Demo and Operational Endpoints**

| Endpoint or action | Purpose |
|---|---|
| `/api/tx`: `open`, `close`, `reduce`, `liquidate` | Mock PerpDEX position management. |
| `/api/tx`: `deposit`, `withdraw_request`, `withdraw_execute`, `pause` | Vault operations. |
| `/api/keeper/runs` | Keeper run monitoring. |
| `/api/keeper/calls` | Keeper settlement monitoring. |
| `/api/vol-tables` | Volatility data reference. |

PerpDEX manages positions through its own trading contracts, not through Mock PerpDEX actions.

The Worker uses the configured Position Interface and Protection Vault contract IDs. These IDs cannot be overridden through quote requests.

#### 5.2.3. Protection Quote

**POST /api/quote**

Generates a signed protection quote and prepares an unsigned transaction invoking `buy_protection`.

**Request**

| Field | Type | Required | Description |
|---|---|---|---|
| `positionId` | String | Yes | 64-character lowercase hexadecimal position ID without the `0x` prefix. |
| `amount` | String | Yes | Protected amount in USDC. |
| `duration` | Number | Yes | Protection duration in seconds. |
| `rangeBps` | Number | Yes | Protection range in basis points. |

Request example:

```json
{
  "positionId": "abababababababababababababababababababababababababababababababab",
  "amount": "500",
  "duration": 86400,
  "rangeBps": 2500
}
```

**Protection Parameters**

`amount` is the portion of the position notional to be protected, not the premium or maximum payout.

`duration` must be an integer matching a supported volatility bucket for the asset.

| Seconds | Duration |
|---:|---|
| 900 | 15 minutes |
| 3600 | 1 hour |
| 14400 | 4 hours |
| 43200 | 12 hours |
| 86400 | 1 day |
| 259200 | 3 days |
| 604800 | 7 days |

`rangeBps` must be an integer from 500 to 5000, representing a protection range of 5% to 50%.

The protection range covers adverse price movements below the start price for LONG positions and above the start price for SHORT positions.

For a protected amount of 500 USDC and a range of 2500 bps, the maximum payout is 125 USDC.

**Request Validation**

- `amount` must contain 1 to 9 integer digits and up to 7 decimal places.
- `amount` must be greater than 0 and must not exceed the Worker limit of 50,000 USDC.
- The protected amount must not exceed the position notional at the time of quoting.
- The position must be Open with a positive mark price.
- Volatility data must be available for the selected asset and duration.
- The quote must satisfy the Pricer's liquidity and risk constraints.

The Protection Vault validates the protected amount against `a_min` and `a_max`, along with the purchase conditions in Sections 5.1.4 and 5.3.3.

The Worker derives the trader, asset, direction, and start price from position data.

**Response**

Successful quote generation and transaction preparation return HTTP 200 with the following fields:

| Field | Type | Description |
|---|---|---|
| `quote` | Object | Protection quote. |
| `breakdown` | Object | Pricing breakdown. |
| `signature` | String | Pricer's 64-byte Ed25519 signature encoded as 128 hexadecimal characters. |
| `tx` | String | Unsigned transaction XDR encoded in Base64. |

**Quote Data Structure**

| Field | JSON type | Description |
|---|---|---|
| `vault` | String | Protection Vault contract address. |
| `perpdex` | String | Position Interface contract address. |
| `position_id` | String | Position ID in hexadecimal format. |
| `trader` | String | Position owner and protection buyer. |
| `asset` | String | Underlying asset symbol. |
| `direction` | String | `long` or `short`. |
| `amount` | String | Protected notional in USDC. |
| `qty` | String | Protected quantity in underlying asset units. |
| `p_start` | String | Mark price at the time of quoting. |
| `p_end` | String | Protection floor for LONG or ceiling for SHORT. |
| `duration` | String | Protection duration in seconds. |
| `max_payout` | String | Maximum payout in USDC. |
| `premium` | String | Protection premium in USDC. |
| `fee` | String | Protection fee in USDC. |
| `vol_bps` | Number | Volatility in basis points. |
| `quoted_at` | String | Quote creation timestamp. |
| `expires_at` | String | Quote expiration timestamp. |
| `nonce` | String | Random unsigned 64-bit integer for single-use quote validation. |

Amounts, quantities, and prices use scaled integer strings with 7 decimals. Prices are expressed in USDC per unit of the underlying asset.

The trader pays `premium + fee` when purchasing protection.

**Pricing Breakdown**

| Field | JSON type | Description |
|---|---|---|
| `fair` | Number | Fair protection value in USDC. |
| `premium` | Number | Premium in USDC before rounding up to on-chain units. |
| `fee` | Number | Fee in USDC before rounding up to on-chain units. |
| `mU` | Number | Utilization multiplier. |
| `mC` | Number | Concentration multiplier. |
| `sigma` | Number | Annualized volatility. |
| `utilization` | Number or null | Vault utilization including the quoted protection. |
| `concentration` | Number or null | Direction concentration including the quoted protection. |

Monetary values in `breakdown` use standard USDC units, not scaled integers.

Use `quote.premium`, `quote.fee`, and `quote.max_payout` to display the amounts defined in the signed quote.

**Quote Validity**

A quote is valid for 30 seconds.

```text
expires_at = quoted_at + 30
```

The trading interface uses `expires_at` to display the remaining validity period.

The quote must remain valid when the transaction executes on Stellar. Signing before expiration does not guarantee a successful purchase.

Quote generation does not reserve capital. The Protection Vault checks position data, available capital, and purchase constraints during transaction execution.

**Quote Rejection**

If transaction simulation or authorization checks fail after quote generation, the API returns HTTP 200 with `quote`, `breakdown`, and `signature`. The `rejected` object replaces `tx`.

```json
{
  "rejected": {
    "name": "AlreadyCovered",
    "needs": []
  }
}
```

A quote is ready for wallet signing only when the response contains `tx` without a rejection.

#### 5.2.4. Transaction Preparation and Submission

**Unsigned Transaction XDR**

The unsigned transaction returned by `/api/quote` contains the contract invocation, quote, Pricer signature, and transaction data prepared through Stellar RPC simulation.

The trader signs the transaction using a Stellar Testnet-compatible wallet.

Quote fields, the Pricer signature, and the contract invocation must not be modified.

The transaction builder uses a 120-second timeout, independent of the 30-second quote validity period.

**Authorization**

The purchase transaction uses the position owner as its source account.

- The trader must use a Stellar G-address.
- The wallet signing account must match `quote.trader`.
- The Worker does not sign purchase transactions on behalf of traders.
- Transaction preparation rejects transactions requiring authorization from another address.

Additional authorization requirements are returned as `AuthRequired`. The `needs` field lists the addresses requiring authorization.

The Pricer signature authenticates the quote. It does not replace the trader's wallet signature.

**POST /api/tx**

Prepares unsigned transactions for supported actions.

| Field | Type | Description |
|---|---|---|
| `action` | String | Transaction action. |
| `source` | String | Stellar G-address of the transaction source account. |
| `id` | String | Protection ID, required for settlement actions. |

Supported partner and Testnet utility actions:

| Action | Additional fields | Operation |
|---|---|---|
| `settle` | `id` | Prepare an expiry settlement transaction. |
| `settle_early` | `id` | Prepare an early settlement transaction. |
| `trust` | None | Prepare a tUSDC trustline transaction. |

Successful response:

```json
{
  "tx": "<unsigned base64 transaction XDR>"
}
```

Failed simulation or authorization checks return `rejected` instead of `tx`.

Settlement actions are optional for the trading interface because the Keeper performs automatic settlement. See Section 5.3.4 for settlement conditions.

**POST /api/submit**

Submits a signed transaction XDR to Stellar Testnet.

Request:

```json
{
  "xdr": "<signed base64 transaction XDR>"
}
```

Response fields:

| Field | Type | Description |
|---|---|---|
| `hash` | String | Transaction hash. |
| `status` | String | Stellar RPC transaction status. |
| `ledger` | Number, optional | Ledger containing the transaction. |
| `createdAt` | Number, optional | Ledger closing timestamp in Unix seconds. |
| `result` | Decoded value, optional | Contract return value, when available. |

The return value depends on the operation.

| Operation | Result |
|---|---|
| `buy_protection` | Protection ID as a decimal string. |
| `settle` | Payout as a scaled integer string with 7 decimals. |
| `settle_early` | Payout as a scaled integer string with 7 decimals. |
| `trust` | No contract return value required. |

Use the protection ID returned by a successful purchase to retrieve the protection record.

**Transaction Status**

| Status | Meaning |
|---|---|
| `SUCCESS` | Transaction executed successfully. |
| `FAILED` | Transaction recorded but execution failed. |
| `ERROR` | Transaction submission rejected by the RPC. |
| `TRY_AGAIN_LATER` | RPC requests submission to be retried later. |
| `NOT_FOUND` | Transaction result not found during polling. |

The Worker polls for transaction results when the initial submission status is `PENDING` or `DUPLICATE`.

`NOT_FOUND` does not confirm transaction failure. Check the transaction hash before attempting another purchase.

HTTP 200 does not indicate transaction success. A purchase or settlement is successful only when the transaction status is `SUCCESS`.

**POST /api/faucet**

Provides 1,000 tUSDC to the specified Testnet account.

Request:

```json
{
  "addr": "<Stellar G-address>"
}
```

The account must have a tUSDC trustline and a balance below 1,000 tUSDC.

The response contains the payment transaction receipt.

#### 5.2.5. Protection and Settlement Queries

**GET /api/state**

Returns Vault state, configuration, and wallet information.

The optional `addr` query parameter accepts a Stellar G-address.

| Field | Type | Description |
|---|---|---|
| `state` | Object | Vault capital state. |
| `config` | Object | Protection Vault configuration. |
| `wallet` | Object or null | Wallet balance and reserved exposure. |
| `asset` | Object | tUSDC asset information. |
| `vault` | String | Protection Vault contract address. |
| `perpdex` | String | Position Interface contract address. |
| `network` | String | Stellar network passphrase. |
| `paused` | Boolean | Protection Vault pause status. |
| `nextId` | String | Next protection ID. |
| `exposure` | Object | Reserved exposure by asset and direction. |

`state` object:

| Field | Type | Description |
|---|---|---|
| `capital` | String | Vault capital. |
| `reserved` | String | Capital reserved for active protections. |
| `locked` | String | Capital locked for pending withdrawal. |
| `unlock_at` | String | Withdrawal unlock timestamp, or 0 if no withdrawal is pending. |

`config` object:

| Field | Type |
|---|---|
| `admin` | Stellar address string |
| `owner` | Stellar address string |
| `operator` | Stellar address string |
| `token` | Stellar contract address string |
| `treasury` | Stellar address string |
| `pricer` | 64-character hexadecimal public key |
| `oracle` | Stellar contract address string |
| `params` | Object |

See Section 5.3.3 for configuration parameters.

`wallet` object:

| Field | Type | Description |
|---|---|---|
| `balance` | String or null | Wallet tUSDC balance. |
| `reserved` | String | Maximum payout exposure reserved for the trader. |

`wallet` is null when `addr` is omitted. `wallet.balance` may be null if the balance cannot be retrieved, including when the account has no trustline.

`asset` object:

| Field | Type | Description |
|---|---|---|
| `code` | String | Asset code. |
| `issuer` | String | Asset issuer address. |
| `contract` | String | Token contract address. |

`exposure` contains the asset keys `XLM`, `BTC`, and `ETH`. Each asset has `long` and `short` fields containing scaled integer strings.

Monetary values in `state`, `wallet`, and `exposure` use 7 decimals.

**GET /api/position?id=...**

Returns position data from the Position Interface configured in the Worker.

The `id` query parameter must contain 64 hexadecimal characters. Use lowercase hexadecimal for consistency with quote requests.

The response follows the structure defined in Section 5.1.2.

| Fields | JSON type |
|---|---|
| `owner`, `asset` | String |
| `direction`, `status` | Number |
| `size`, `entry_price`, `mark_price` | String |
| `open_ts` | String |
| `close_price`, `close_ts` | String when a value is present |

The optional close fields have no values while the position remains open.

Direction and status use the numeric representations in Section 5.1.2.

An unavailable position returns an error or rejection.

**GET /api/protection?id=...**

Returns a protection record by ID.

The `id` query parameter must be a decimal string containing 1 to 19 digits.

| Field | JSON type | Description |
|---|---|---|
| `id` | String | Protection ID. |
| `trader` | String | Protection buyer. |
| `perpdex` | String | Position Interface contract address. |
| `position_id` | String | Covered position ID. |
| `asset` | String | Underlying asset symbol. |
| `direction` | Number | Long (0) or Short (1). |
| `qty` | String | Protected quantity. |
| `p_start` | String | Protection start price. |
| `p_end` | String | Protection floor or ceiling. |
| `max_payout` | String | Maximum payout. |
| `premium` | String | Protection premium. |
| `fee` | String | Protection fee. |
| `t_mint` | String | Purchase timestamp. |
| `t_active` | String | Activation timestamp. |
| `t_expire` | String | Expiration timestamp. |
| `window` | String | Settlement TWAP window in seconds. |
| `status` | Number | Protection status. |
| `settle_price` | String | Settlement price. |
| `payout` | String | Settlement payout. |

Amounts, quantities, and prices use 7 decimals.

| Status | Meaning |
|---:|---|
| 0 | Active |
| 1 | Settled |

`settle_price` and `payout` are 0 before settlement.

Use `status` to determine whether a protection has settled. A settled protection may have a payout of 0.

See Section 5.3 for the protection data structure and state rules.

**GET /api/settled-events**

Returns settlement events from the Protection Vault within the event history available through Stellar RPC.

No query parameters are required.

The response is an array of settlement event objects.

| Field | Type | Description |
|---|---|---|
| `protection_id` | String | Settled protection ID. |
| `early` | Boolean | Early settlement flag. |
| `degraded` | Boolean | Degraded settlement flag. |
| `txHash` | String | Settlement transaction hash. |

Match `protection_id` with the protection record's `id` to obtain settlement flags and the transaction hash.

Retrieve settlement prices and payouts through `/api/protection`.

This endpoint is limited to available RPC event history. A missing event does not indicate that a protection has not settled.

PerpDEX must retain protection IDs returned by successful purchases. The Worker does not provide a dedicated endpoint for complete trader protection history.

#### 5.2.6. Error Responses and Rejection Codes

The Worker returns API errors, transaction preparation rejections, and transaction execution results.

**HTTP Responses**

| HTTP status | Meaning | Response |
|---:|---|---|
| 200 | Request processed or transaction simulation rejected. | Endpoint response or `rejected` object. |
| 400 | Invalid request or validation failure. | `error` field. |
| 404 | Endpoint not found. | `error` field. |
| 405 | Unsupported method for routes that enforce method validation. | `error` field. |
| 503 | Position, Vault, or risk data unavailable, or protection temporarily unavailable due to risk conditions. | `error` field. |
| 500 | Unexpected server error. | `error` field. |

API error example:

```json
{
  "error": "More cover than the position is worth"
}
```

Invalid position IDs, unsupported durations, invalid amounts, closed positions, and liquidity cap violations may return HTTP 400 during quote generation.

Unavailable position or Vault data may return HTTP 503.

Protection durations of one hour or less may be temporarily unavailable during an active volatility shock.

**Transaction Preparation Rejection**

```json
{
  "rejected": {
    "name": "NotClosed",
    "needs": [],
    "detail": "<simulation error detail>"
  }
}
```

| Field | Type | Description |
|---|---|---|
| `name` | String | Contract error name or Worker rejection name. |
| `needs` | String array | Addresses requiring additional authorization. |
| `detail` | String, optional | Error details limited to 400 characters. |

Quote-specific rejection responses do not include `detail`.

**Contract Rejection Codes**

| Code | Error name | Description |
|---:|---|---|
| 1 | `InvalidAmount` | Invalid amount. |
| 2 | `InvalidQuote` | Quote validation failed. |
| 3 | `QuoteExpired` | Quote expired. |
| 4 | `NonceUsed` | Quote nonce already used. |
| 5 | `Unauthorized` | Unauthorized operation. |
| 6 | `AmountOutOfRange` | Protected amount outside Vault limits. |
| 7 | `InsufficientCapital` | Insufficient available capital. |
| 8 | `WalletCapExceeded` | Wallet exposure limit exceeded. |
| 9 | `NotFound` | Protection not found. |
| 10 | `AlreadySettled` | Protection already settled. |
| 14 | `PaymentFailed` | Token transfer failed. |
| 15 | `Paused` | Protection purchases paused. |
| 16 | `AssetDisabled` | Asset not enabled. |
| 17 | `PerpdexNotAllowed` | Position Interface contract not allowlisted. |
| 19 | `MarkMoved` | Mark price exceeds quote tolerance. |
| 20 | `PositionTooNew` | Minimum position age not met. |
| 21 | `AlreadyCovered` | Position already has active protection. |
| 22 | `UtilizationCap` | Utilization limit exceeded. |
| 23 | `ConcentrationCap` | Direction or asset concentration limit exceeded. |
| 24 | `NotExpired` | Protection has not expired. |
| 25 | `NotClosed` | Early settlement conditions not met. |
| 26 | `OracleStale` | Oracle data does not meet settlement requirements. |
| 29 | `PositionUnavailable` | Position cannot be retrieved. |
| 30 | `PositionNotOpen` | Position is not Open. |
| 31 | `PositionOwnerMismatch` | Position owner does not match quote trader. |
| 32 | `PositionAssetMismatch` | Position asset does not match quote asset. |
| 33 | `PositionDirectionMismatch` | Position direction does not match quote direction. |
| 34 | `PositionSizeInsufficient` | Position size is smaller than protected quantity. |

Code 18 (`PositionMismatch`) remains in the error mapping. Position validation uses codes 29 to 34.

**Worker Rejection Names**

| Name | Description |
|---|---|
| `AuthRequired` | Additional authorization required from an address other than the source account. |
| `Failed` | Simulation failure without a recognized contract error name. |

The Worker returns error names in `rejected.name`, not a separate numeric error code field.

Handle API responses using the HTTP status, `error`, `rejected`, and transaction `status` fields.

Wallet signing errors are handled by the wallet or trading interface.

Successful simulation does not guarantee successful transaction execution.

### 5.3. Protection Vault Interface

#### 5.3.1. Contract Functions

The Protection Vault provides contract functions for purchasing protection, retrieving protection data, and executing settlement.

The following function signatures omit the Soroban execution environment (`Env`).

**Protection Operations**

| Function signature | Return type | Authorization | Description |
|---|---|---|---|
| `buy_protection(quote: Quote, sig: BytesN<64>)` | `Result<u64, Error>` | `quote.trader` | Validate the signed quote, position, and capital constraints, and create a protection record. |
| `settle(id: u64)` | `Result<i128, Error>` | None | Execute expiry settlement and return the payout. |
| `settle_early(id: u64)` | `Result<i128, Error>` | None | Execute early settlement when the required conditions are met. |

`buy_protection` returns the protection ID upon successful execution.

`settle` and `settle_early` return the payout as an `i128` value with 7 decimals.

Settlement does not require authorization from the trader, Vault Owner, or Keeper at the contract level. The transaction source account must still sign the transaction and pay network fees.

**Read Functions**

| Function signature | Return type | Description |
|---|---|---|
| `protection(id: u64)` | `Option<Protection>` | Retrieve a protection record by ID. |
| `state()` | `VaultState` | Retrieve Vault capital state. |
| `config()` | `Config` | Retrieve contract configuration. |
| `wallet_reserved(trader: Address)` | `i128` | Retrieve the trader's reserved exposure. |
| `exposure(asset: Symbol, direction: Direction)` | `i128` | Retrieve reserved exposure by asset and direction. |
| `next_id()` | `u64` | Retrieve the next protection ID. |
| `paused()` | `bool` | Retrieve the Vault pause status. |

Read functions do not require account authorization.

Use the protection ID returned by a successful purchase transaction to retrieve the protection record. Do not predict the protection ID using `next_id()`.

**Capital Operations**

| Function signature | Return type | Authorization |
|---|---|---|
| `deposit_capital(from: Address, amount: i128)` | `Result<(), Error>` | `from` |
| `withdraw_request(amount: i128)` | `Result<u64, Error>` | Vault Owner |
| `withdraw_execute()` | `Result<i128, Error>` | Vault Owner |

Capital operations provide and manage protection capital. These operations are not part of the trader protection purchase.

Capital withdrawals are limited to capital that is not reserved or locked for existing Vault obligations.

#### 5.3.2. Quote and Protection Data Structures

Contract amounts, quantities, and prices use `i128` with 7 decimals. Timestamps and durations use `u64` and are measured in seconds. Basis point values use `u32`.

**Quote**

| Field | Soroban type | Description |
|---|---|---|
| `vault` | `Address` | Protection Vault contract address. |
| `perpdex` | `Address` | Position Interface contract address. |
| `position_id` | `BytesN<32>` | Covered position ID. |
| `trader` | `Address` | Protection buyer. |
| `asset` | `Symbol` | Underlying asset symbol. |
| `direction` | `Direction` | Long or Short. |
| `amount` | `i128` | Protected notional. |
| `qty` | `i128` | Protected quantity. |
| `p_start` | `i128` | Protection start price. |
| `p_end` | `i128` | Protection floor or ceiling. |
| `duration` | `u64` | Protection duration. |
| `max_payout` | `i128` | Maximum payout. |
| `premium` | `i128` | Protection premium. |
| `fee` | `i128` | Protection fee. |
| `vol_bps` | `u32` | Volatility used for quoting. |
| `quoted_at` | `u64` | Quote creation timestamp. |
| `expires_at` | `u64` | Quote expiration timestamp. |
| `nonce` | `u64` | Single-use quote nonce. |

The Pricer signs the canonical XDR representation of `Quote` using Ed25519. The signature uses `BytesN<64>` and is passed to `buy_protection` with the quote.

Quote fields must remain unchanged after signing.

The contract verifies the signature using the public key stored in `config.pricer`.

**Protection**

| Field | Soroban type | Description |
|---|---|---|
| `id` | `u64` | Protection ID. |
| `trader` | `Address` | Protection buyer and payout recipient. |
| `perpdex` | `Address` | Position Interface contract address. |
| `position_id` | `BytesN<32>` | Covered position ID. |
| `asset` | `Symbol` | Underlying asset symbol. |
| `direction` | `Direction` | Long or Short. |
| `qty` | `i128` | Protected quantity. |
| `p_start` | `i128` | Protection start price. |
| `p_end` | `i128` | Protection floor or ceiling. |
| `max_payout` | `i128` | Maximum payout. |
| `premium` | `i128` | Premium paid. |
| `fee` | `i128` | Fee paid. |
| `t_mint` | `u64` | Protection purchase timestamp. |
| `t_active` | `u64` | Protection activation timestamp. |
| `t_expire` | `u64` | Protection expiration timestamp. |
| `window` | `u64` | Settlement TWAP window. |
| `status` | `Status` | Protection status. |
| `settle_price` | `i128` | Settlement price. |
| `payout` | `i128` | Settlement payout. |

`Direction` and `Status` use `u32` representations.

| Enum | Value | Numeric representation |
|---|---|---:|
| `Direction` | `Long` | 0 |
| `Direction` | `Short` | 1 |
| `Status` | `Active` | 0 |
| `Status` | `Settled` | 1 |

The Protection Vault's `Status` is independent of the PerpDEX `PositionStatus`.

The `early` and `degraded` fields belong to the `Settled` event, not the `Protection` structure.

**VaultState**

| Field | Soroban type | Description |
|---|---|---|
| `capital` | `i128` | Total Vault protection capital. |
| `reserved` | `i128` | Capital reserved for active protections. |
| `locked` | `i128` | Capital locked for pending withdrawal. |
| `unlock_at` | `u64` | Withdrawal unlock timestamp. |

See Section 5.2 for the corresponding JSON representations.

#### 5.3.3. Protection States and Constraints

**Protection States**

| Status | Description |
|---|---|
| `Active` | Protection has been purchased and has not settled. |
| `Settled` | Protection has completed settlement. |

A protection is created with the `Active` status, including during the activation delay.

Activation and expiry do not introduce additional contract states.

| Timestamp | Definition |
|---|---|
| `t_mint` | Ledger timestamp at the time of purchase. |
| `t_active` | `t_mint + activation_delay` |
| `t_expire` | `t_mint + duration` |

A protection does not automatically become `Settled` at `t_expire`. Its status changes only after successful execution of a settlement transaction.

A settled protection cannot be settled again.

**Purchase Constraints**

The Protection Vault performs the following validations in `buy_protection`:

- Valid trader authorization and Pricer signature.
- Protection purchases are not paused.
- The quote has not expired and its nonce has not been used.
- The quote identifies the correct Protection Vault contract.
- The protected amount is within the configured limits.
- The premium is positive and the fee is non-negative.
- The maximum payout is positive and does not exceed the protected amount.
- The protected quantity, start price, and duration are positive.
- The Vault has sufficient available capital and satisfies exposure limits.
- The position satisfies the validation rules in Section 5.1.4.

A successful purchase reserves `max_payout`, creates a protection record, and transfers the premium from the trader to the Vault. The fee is distributed to the Vault Owner and Treasury according to the contract configuration.

**Configuration Parameters**

Protection parameters are available through `config().params` or `/api/state`.

| Parameter | Soroban type | Testnet reference value | Description |
|---|---|---|---|
| `a_min` | `i128` | 20 USDC | Minimum protected amount. |
| `a_max` | `i128` | 50,000 USDC | Maximum protected amount. |
| `wallet_cap_bps` | `u32` | 200 bps (2%) | Wallet exposure limit as a percentage of available capital. |
| `wallet_cap_max` | `i128` | 25,000 USDC | Absolute wallet exposure limit. |
| `activation_delay` | `u64` | 300 s | Waiting period before early settlement can produce a payout. |
| `withdraw_delay` | `u64` | 604,800 s | Capital withdrawal delay. |
| `util_cap_bps` | `u32` | 10,000 bps (100%) | Maximum Vault utilization. |
| `side_cap_bps` | `u32` | 10,000 bps (100%) | Maximum exposure for one asset and direction. |
| `asset_cap_bps` | `u32` | 10,000 bps (100%) | Maximum combined LONG and SHORT exposure for one asset. |
| `mark_tol_bps` | `u32` | 50 bps (0.5%) | Maximum deviation between the position mark price and quoted start price. |
| `close_tol_bps` | `u32` | 150 bps (1.5%) | Maximum deviation between the position close price and oracle reference price. |
| `min_position_age` | `u64` | 60 s | Minimum position age required for purchase. |
| `record_cap_bps` | `u32` | 1,500 bps (15%) | Oracle record deviation threshold. |
| `stale_max` | `u64` | 7,200 s | Waiting period before degraded expiry settlement becomes available. |
| `big_payout` | `i128` | 10,000 USDC | Threshold for using the maximum TWAP window. |
| `share_pdx_bps` | `u32` | 0 bps | Fee share distributed to the Vault Owner. |
| `timelock` | `u64` | 300 s | Configuration change delay. |

These reference values correspond to the Testnet deployment configuration in the TDD and deployment script.

The actual configuration must be retrieved from the Protection Vault. Partners must not assume that parameter values remain fixed.

**Capital Constraints**

Available capital is the Vault capital minus locked capital.

During purchase validation, the quoted premium is added to capital before calculating available capital.

| Constraint | Condition |
|---|---|
| Capital backing | Total reserved capital after purchase must not exceed available capital. |
| Utilization limit | Total reserved capital must not exceed the proportion of available capital defined by `util_cap_bps`. |
| Side concentration | Exposure for one asset and direction must not exceed the proportion defined by `side_cap_bps`. |
| Asset concentration | Combined LONG and SHORT exposure for one asset must not exceed the proportion defined by `asset_cap_bps`. |
| Wallet exposure | Trader exposure must not exceed the lower of `wallet_cap_max` and the limit calculated using `wallet_cap_bps`. |

Exposure is calculated from reserved maximum payouts, not total position notionals.

The Vault must maintain the capital backing invariant:

`reserved <= capital - locked`

Capital constraints are checked when the purchase transaction executes.

#### 5.3.4. Settlement and Payout Rules

**Expiry Settlement**

`settle(id)` requires an `Active` protection and a ledger timestamp at or after `t_expire`.

The settlement price is determined using the Reflector Oracle TWAP at protection expiry.

The TWAP window is stored in `protection.window` when protection is purchased.

| Protection duration | Standard TWAP window |
|---|---:|
| 15 minutes | 300 s |
| 1 hour | 300 s |
| 4 hours | 492 s |
| 12 hours | 853 s |
| 1 day | 1,206 s |
| 3 days | 1,800 s |
| 7 days | 1,800 s |

If `max_payout` exceeds `big_payout`, the TWAP window is set to 1,800 seconds.

The settlement price uses valid oracle records within the settlement window. Missing records and records exceeding the deviation threshold are handled according to the Protection Vault's TWAP validation rules.

Expiry settlement can be executed after `t_expire`. If TWAP remains available, settlement uses the window at expiry rather than the market price at the time of transaction execution.

**Degraded Settlement**

When TWAP is unavailable:

- Before `t_expire + stale_max`, settlement returns `OracleStale` and can be retried.
- At or after `t_expire + stale_max`, the Vault may use the last available oracle price for settlement.
- If no fallback price is available, settlement continues to return `OracleStale`.

Settlement using the fallback price is recorded with `degraded = true` in the `Settled` event.

**Early Settlement**

`settle_early(id)` handles position changes before protection expiry, including closure, liquidation, and partial reduction, according to the Protection Vault settlement rules.

The protection must have the `Active` status.

Position data is retrieved through the Position Interface associated with the protection.

Early settlement depends on the position status, remaining size, activation timestamp, and oracle price validation.

A position closed before `t_active` is settled early with a payout of 0.

The detailed conditions for partial reduction, close price validation, and positions closed before expiry must follow the settlement rules agreed between TOSBI and PerpDEX.

**Payout Calculation**

Payout is calculated using the protected quantity and adverse price movement relative to `p_start`.

| Direction | Adverse price movement |
|---|---|
| LONG | `max(p_start - settle_price, 0)` |
| SHORT | `max(settle_price - p_start, 0)` |

For on-chain values with 7 decimals:

`payout = min(qty * adverse_price_movement / 10000000, max_payout)`

Payout is rounded down using integer division.

Payout cannot exceed the maximum payout reserved for the protection.

Example:

| Parameter | Value |
|---|---|
| Direction | LONG |
| Protected amount | 1,000 USDC |
| Start price | 0.20 USDC/XLM |
| Protected quantity | 5,000 XLM |
| Maximum payout | 250 USDC |

| Settlement price | Payout |
|---:|---:|
| 0.23 USDC/XLM | 0 USDC |
| 0.17 USDC/XLM | 150 USDC |
| 0.15 USDC/XLM | 250 USDC |
| 0.10 USDC/XLM | 250 USDC |

**Settlement Result**

Successful settlement of the entire protection:

- Updates the protection status to `Settled`.
- Stores `settle_price` and `payout`.
- Transfers the payout to the trader if the payout is greater than 0.
- Reduces Vault capital by the payout amount.
- Releases the entire maximum payout reserved for the protection.
- Updates asset exposure and wallet exposure.
- Removes the active protection binding for the position.
- Emits the `Settled` event.

A settled protection cannot issue another payout.

Pausing the Vault prevents new protection purchases but does not prevent settlement of existing protections.

#### 5.3.5. Contract Events

The Protection Vault provides contract events for verifying protection purchases and settlement transactions.

**Minted**

Emitted when a protection purchase succeeds.

| Field | Soroban type | Location | Description |
|---|---|---|---|
| `id` | `u64` | Topic | Protection ID. |
| `trader` | `Address` | Topic | Protection buyer. |
| `max_payout` | `i128` | Data | Maximum payout. |
| `premium` | `i128` | Data | Premium paid. |
| `fee` | `i128` | Data | Fee paid. |

Event topic name: `minted`.

**Settled**

Emitted when settlement succeeds, including when the payout is 0.

| Field | Soroban type | Location | Description |
|---|---|---|---|
| `id` | `u64` | Topic | Protection ID. |
| `price` | `i128` | Data | Settlement price. |
| `payout` | `i128` | Data | Settlement payout. |
| `early` | `bool` | Data | Early settlement flag. |
| `degraded` | `bool` | Data | Degraded settlement flag. |

Event topic name: `settled`.

Partners can retrieve contract events through Stellar RPC using the Protection Vault contract ID and the corresponding event topics.

Settlement transaction hashes and settlement flags are also available through `/api/settled-events`, as described in Section 5.2.5.

The protection record is the source of protection status and payout data. Contract events provide additional transaction and settlement information.

## 6. Quy trình tích hợp (Integration Flow)

**Mục tiêu:** Giúp đối tác hiểu thứ tự phối hợp tích hợp và cách các interfaces được sử dụng trong toàn bộ protection lifecycle.

**Nội dung chính:**
- Các giai đoạn tích hợp: khảo sát tương thích, kết nối position data, cấu hình và tích hợp trading interface, kiểm thử.
- Luồng Quote → Purchase → Tracking → Settlement → Payout (nếu có).
- Trách nhiệm gọi interface, ký giao dịch và xử lý kết quả ở từng luồng.
- Các điều kiện chuyển trạng thái và quy tắc nghiệp vụ ảnh hưởng trực tiếp đến tích hợp.

## 7. Kiểm thử và xác minh (Testing & Verification)

**Mục tiêu:** Giúp hai bên xác định tích hợp đã hoạt động đúng và đáp ứng yêu cầu.

**Nội dung chính:**
- Kiểm thử khả năng tương thích của Position Interface.
- Kịch bản end-to-end cho LONG và SHORT.
- Các trường hợp lỗi và điều kiện từ chối cần kiểm thử.
- Kết quả mong đợi, bằng chứng giao dịch on-chain và tiêu chí nghiệm thu tích hợp.

## 8. Thông tin tham chiếu (References)

**Mục tiêu:** Cung cấp một nơi tra cứu các thông tin và tài nguyên cần thiết trong quá trình tích hợp.

**Nội dung chính:**
- Testnet network configuration, contract addresses và API base URLs đã xác minh.
- Repository, tài liệu kỹ thuật, tài nguyên tích hợp và công cụ kiểm thử liên quan.
- Các giới hạn kỹ thuật hoặc tính năng chưa hỗ trợ cần lưu ý.

---

Ghi chú biên soạn: Tuân thủ [AGENTS.md](AGENTS.md). Chỉ viết chi tiết cần thiết cho tích hợp; không viết tutorial lập trình, công thức hay thuật toán nội bộ không cần thiết. Nội dung SOW3 chỉ được đưa vào khi liên quan trực tiếp và đã được xác nhận. Không coi các đề mục dự kiến là bằng chứng tính năng đã tồn tại.
