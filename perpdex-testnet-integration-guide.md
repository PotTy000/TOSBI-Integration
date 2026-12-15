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
