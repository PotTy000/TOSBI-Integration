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

TOSBI integrates with PerpDEXs through two integration points:

- **Worker API (off-chain):** Connects the PerpDEX trading interface to TOSBI's protection services.
- **Position Interface (on-chain):** Allows TOSBI to read position data from the PerpDEX.

The architecture consists of off-chain components and smart contracts on Stellar Testnet. The Protection Vault manages protection, settlement, and payouts.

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
            Position["Position Contract<br/>Position Interface"]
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

    Vault -->|"Position Interface"| Position
    Vault --> Oracle
    Vault --> Token
```

*Figure 1. PerpDEX and TOSBI integration architecture on Stellar Testnet.*

The Position Interface provides read access to PerpDEX position data and does not require a separate smart contract.

### 2.2. Architecture Components

#### Off-chain Components

| Component | Description |
|---|---|
| PerpDEX Trading Interface | Allows traders to request quotes, purchase protection, and track protection status. |
| Trader Wallet | Authenticates and signs trader transactions. |
| TOSBI Worker API | Handles quote requests, transaction preparation, signed transaction submission, and protection data queries. |
| TOSBI Pricer | Calculates and signs protection quotes using position data, protection parameters, and vault state. |
| TOSBI Keeper | Monitors protection and position states and submits settlement transactions automatically. |
| Stellar RPC | Reads on-chain data, simulates transactions, and submits transactions to Stellar Testnet. |

The HTTP API, Pricer, and Keeper run within the TOSBI Worker. Traders sign their own protection purchase transactions.

#### On-chain Components

| Component | Description |
|---|---|
| PerpDEX Position Contract | Manages trading position data and state. |
| Position Interface | Provides read access to PerpDEX position data. |
| TOSBI Protection Vault | Verifies signed quotes and positions, manages protection and reserved capital, and executes settlement and payouts. |
| Reflector Oracle | Provides settlement price data through the SEP-40 interface. |
| tUSDC Token Contract | Stellar Asset Contract used for protection purchase and payout transfers. |

The Protection Vault executes settlement and calculates payouts. The Keeper triggers settlement without determining the payout amount.

### 2.3. Integration Points

TOSBI and PerpDEX connect through the Worker API and Position Interface.

| Integration Point | Provider | Consumer |
|---|---|---|
| Worker API | TOSBI | PerpDEX Trading Interface |
| Position Interface | PerpDEX | TOSBI Worker, Protection Vault |

#### Worker API (Off-chain)

The PerpDEX Trading Interface uses the Worker API to:

- Request protection quotes.
- Receive unsigned protection purchase transactions.
- Submit transactions signed by traders.
- Query transaction status and protection data.

#### Position Interface (On-chain)

The Position Interface provides access to PerpDEX position data on Stellar Testnet.

| Component | Purpose |
|---|---|
| TOSBI Pricer | Reads position data for protection pricing. |
| TOSBI Protection Vault | Verifies positions during protection purchases and reads position data for early settlement. |
| TOSBI Keeper | Monitors position states for settlement. |

The TOSBI Worker reads position data through Stellar RPC. The Protection Vault reads position data through contract-to-contract calls.

### 2.4. High-Level Data Flow

The diagram shows how data moves between PerpDEX, TOSBI, and smart contracts on Stellar Testnet.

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
    end

    Account["Trader Account"]

    UI -->|"Quote request"| API
    API -->|"Protection parameters"| Pricer
    Position -->|"Position data"| Pricer
    Vault -->|"Vault state and exposure"| Pricer
    Pricer -->|"Signed quote"| API
    API -->|"Quote and unsigned transaction"| UI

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

    Vault -->|"Payout transfer"| Token
    Token -->|"tUSDC"| Account
```

*Figure 2. Data flow between PerpDEX and TOSBI.*

| Data Flow | Description |
|---|---|
| Position Data | Used for pricing, position verification, and early settlement. |
| Protection Quote | The Pricer generates and signs the quote. The Worker API returns it to the trading interface. |
| Purchase Transaction | The Worker API prepares the transaction. The trader signs it through their wallet before submission to Stellar Testnet. |
| Protection State | The Worker API reads protection data from the Protection Vault for status tracking. |
| Settlement Data | The Keeper reads protection and position states to trigger settlement. The Protection Vault uses oracle and position data as needed. |
| Payout | The Protection Vault transfers tUSDC to the trader when a payout is due, up to the maximum payout limit. |

The TOSBI Worker communicates with smart contracts through Stellar RPC, which is omitted from the diagram.

### 2.5. System Boundaries

PerpDEX manages trading positions. TOSBI manages protection.

#### PerpDEX System

- Manages trading positions and their states.
- Handles position opening, reduction, closing, and liquidation.
- Provides position data through the Position Interface.

#### TOSBI System

- Generates and signs protection quotes.
- Verifies positions and manages protection.
- Manages protection capital and reserved capital.
- Executes settlement and payouts.

#### Integration Boundaries

- TOSBI reads position data without directly modifying PerpDEX positions.
- PerpDEX does not need to implement protection pricing, settlement, or payout logic in its trading contracts.
- Trading positions and protections have separate states managed by their respective smart contracts.
- Protection purchases require trader authorization.
- Anyone can trigger settlement if the Protection Vault conditions are met.

Protection state and settlement results are stored in the Protection Vault.

## 3. Trách nhiệm hai bên (Responsibilities)

**Mục tiêu:** Xác định rõ TOSBI cung cấp những gì và PerpDEX cần thực hiện những gì.

**Nội dung chính:**
- Trách nhiệm và các thành phần do TOSBI cung cấp, vận hành.
- Trách nhiệm của PerpDEX về position data và trading interface.
- Các công việc cần hai bên phối hợp.

## 4. Yêu cầu tích hợp (Integration Requirements)

**Mục tiêu:** Giúp đối tác đánh giá khả năng tương thích và chuẩn bị các điều kiện cần thiết trước khi tích hợp.

**Nội dung chính:**
- Điều kiện về môi trường Stellar Testnet và tài nguyên cần thiết.
- Yêu cầu tương thích của position contract, dữ liệu và tài sản hỗ trợ.
- Các phương án kết nối Position Interface được xác nhận hỗ trợ.
- Thông tin kỹ thuật đối tác cần cung cấp và các điều kiện cấu hình hoặc cấp quyền cần thiết.

## 5. Giao diện kỹ thuật (Technical Interfaces)

**Mục tiêu:** Cung cấp đủ technical context để Developer và AI Coding Agent triển khai kết nối chính xác.

**Nội dung chính:**
- Position Interface: function signatures, required fields, data types, units và validation rules.
- API: endpoints, request/response schemas, authorization và error responses.
- SDK (nếu được xác nhận cung cấp): interface và các chức năng cần thiết.
- Smart contract interfaces, protection state và events cần thiết để tích hợp.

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
