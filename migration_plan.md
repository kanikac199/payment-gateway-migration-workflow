# PG Migration Plan: Full Payment Method Coverage

> **Pipeline Integration:** The orchestrator reads this document after `agent_prompt.md`
> and `1_orchestrator.md`, before spawning any subagents. Phase 0 (one-time global
> infrastructure) uses **Section 3**. The sequential per-PG loop uses **Section 4**
> (one PG at a time, in tier/priority order). Sections 2 and 5 are reference material
> for all subagents. Section 6 covers cross-cutting concerns the orchestrator should
> be aware of throughout the batch.
>
> **Execution model:** All 15 PGs are processed in a single batch, **sequentially**.
> PG #N must be fully complete (all subagents pass, PR raised) before PG #N+1 starts.

## 1. Executive Summary

This document maps **15 payment gateways x their payment instrument groups x payment method subtypes (66 combinations total)** to concrete migration actions in connector-service (CS). It builds on the 23-file `payment-gateway-migration-workflow/` that covers flow-by-flow file-level actions.

### Scope

| Category | Count |
|---|---|
| Total PGs | 15 (14 real + CASH which is a PayU parameter) |
| Total (PG, Instrument, Method) combinations | 66 |
| Already in CS (need expansion) | 4 -- PAYU, PHONEPE, RAZORPAY, GOCASHFREE |
| New connectors needed | 10 -- EASEBUZZ, BILLDESK, PINELABS_ONLINE, PINELABS, KOTAK_BIZ, AMAZONPAY, CRED, LAZYPAY, SODEXO, YES_BIZ |
| Not a real PG | 1 -- CASH (PayU `pg` field value) |

### New Infrastructure Required

- **3 new flow types** (7-layer creation each): `DirectDebit`, `DelinkWallet`, `LinkWallet`
- **1 new payment method variant**: `UpiData::UpiInApp` (for YES_BIZ)
- **1 branch merge**: `feat/phonepe-refresh-wallet-balance` -> main (brings `TriggerOtpForWallet` + `RefreshWalletBalance`)

### Source Repositories

| Repo | Role | PGs with source |
|---|---|---|
| euler-api-txns | Primary Haskell business logic | PAYU, PHONEPE, RAZORPAY, EASEBUZZ, BILLDESK, PINELABS, GOCASHFREE, AMAZONPAY, LAZYPAY |
| euler-api-gateway | Gateway-layer connectors | PAYU, PHONEPE, RAZORPAY, EASEBUZZ, BILLDESK, PINELABS_ONLINE, PINELABS, KOTAK_BIZ, GOCASHFREE, LAZYPAY, SODEXO, YES_BIZ, **CRED** |
| connector-service | Target Rust codebase | PAYU (UPI), PHONEPE (UPI), RAZORPAY (Card+UPI), GOCASHFREE (UPI) |

---

## 2. Payment Method Mapping Rules

### 2.1 Term Mapping: Haskell -> CS Types

CS payment method types are defined in `connector-service/crates/types-traits/domain_types/src/payment_method_data.rs`.

| Haskell / User Term | CS Rust Type | Notes |
|---|---|---|
| UPI_PAY | `PaymentMethodData::Upi(UpiData::UpiIntent(UpiIntentData))` | Intent-based UPI (app redirect) |
| UPI_COLLECT | `PaymentMethodData::Upi(UpiData::UpiCollect(UpiCollectData))` | VPA-based collect request |
| UPI_QR | `PaymentMethodData::Upi(UpiData::UpiQr(UpiQrData))` | QR code generation |
| UPI_INAPP | **NEW**: `PaymentMethodData::Upi(UpiData::UpiInApp(UpiInAppData))` | Needs creation. YES_BIZ only. |
| CREDIT CARD | `PaymentMethodData::Card(Card<T>)` | No credit/debit distinction in CS |
| DEBIT CARD | `PaymentMethodData::Card(Card<T>)` | Same type as credit card |
| NET BANKING | `PaymentMethodData::BankRedirect(BankRedirectData)` | |
| REDIRECT_WALLET_DEBIT | `PaymentMethodData::Wallet(WalletData::*Provider*Redirect)` | Per-provider variant (e.g., `PhonePeRedirect`, `AmazonPayRedirect`) |
| DIRECT_WALLET_DEBIT | `PaymentMethodData::Wallet(WalletData::*Provider*Redirect)` | Same per-provider variant; direct vs redirect is a flow distinction, not a type distinction |
| CRED_INTENT | Handled by CRED connector (Wallet category) | CRED is a standalone gateway, not a UPI app variant |
| CASH | Not a payment method type | PayU `pg="CASH"` parameter in authorize request |

### 2.2 Card Handling

CS uses a single `Card<T>` type parameterized by `PaymentMethodDataTypes` trait:
- `Card<DefaultPCIHolder>` -- raw card numbers (PCI scope)
- `Card<VaultTokenHolder>` -- tokenized card references

There is **no credit/debit distinction** at the type level. Both map to the same `Card` variant. The card network (Visa, Mastercard, RuPay, etc.) is a field within the card data, not a separate type.

### 2.3 Wallet Handling

CS wallets use **per-provider enum variants** in `WalletData`:
```
PhonePeRedirect, AmazonPayRedirect, MobikwikRedirect, FreechargeRedirect, ...
```

There is **no abstract REDIRECT vs DIRECT distinction** at the type level. The wallet provider variant is the same regardless of flow type. The difference between redirect and direct debit is expressed through which **flow** is invoked (Authorize vs DirectDebit), not through the payment method type.

For wallets that support the full chain (e.g., PhonePe, AmazonPay), the flows are:
1. `TriggerOtpForWallet` -- Send OTP to user
2. `LinkWallet` -- Link wallet using OTP (**NEW flow type needed**)
3. `RefreshWalletBalance` -- Check wallet balance
4. `DirectDebit` -- Charge wallet directly (**NEW flow type needed**)
5. `DelinkWallet` -- Unlink wallet (**NEW flow type needed**)

### 2.4 Net Banking -> BankRedirect

Net banking maps to `BankRedirect(BankRedirectData)`. The bank code/identifier is a field within the data structure.

### 2.5 Special Cases

- **CRED_INTENT vs CRED_COLLECT**: Not separate payment methods. CRED is a standalone Device Instrument Provider gateway. The intent/collect distinction is determined by `credAppPresent` boolean in SDK params (`TransactionTransforms.hs:1317-1321`). True = CRED_INTENT (app installed), False = CRED_COLLECT (app not installed).
- **CASH**: Not a payment method or gateway. It's a value for PayU's `pg` field in the authorize request body. Handled as part of PayU connector expansion.

---

## 3. Infrastructure Prerequisites

These must be completed before certain PG migrations can proceed.

### 3.1 New Flow Types (7-layer creation each)

Each new flow type requires additions across 7 layers:
1. `domain_types/src/connector_flow.rs` -- Flow marker struct
2. `domain_types/src/connector_types.rs` -- Associated types (Request/Response)
3. `grpc-api-types/proto/*.proto` -- Protobuf message definitions
4. `grpc-api-types/src/` -- Proto-to-domain conversions
5. `connector-integration/src/default_implementations.rs` -- Default `NotSupported` macro
6. `app/src/routes.rs` -- gRPC endpoint
7. `app/src/core.rs` -- Handler wiring

| Flow Type | Purpose | Needed By |
|---|---|---|
| `DirectDebit` | Charge a linked wallet directly (no redirect) | AMAZONPAY, PHONEPE, PAYU (DIRECT_WALLET_DEBIT) |
| `LinkWallet` | Link a wallet using OTP verification | AMAZONPAY, PHONEPE (wallet chain) |
| `DelinkWallet` | Unlink a previously linked wallet | AMAZONPAY, PHONEPE (wallet chain) |

**Note**: `TriggerOtpForWallet` and `RefreshWalletBalance` already exist on the `feat/phonepe-refresh-wallet-balance` branch. That branch must be merged to main before wallet work begins.

### 3.2 New Payment Method Variant

| Variant | Location | Purpose | Needed By |
|---|---|---|---|
| `UpiData::UpiInApp(UpiInAppData)` | `payment_method_data.rs` + `payment_methods.proto` | In-app UPI payment (not intent, not collect, not QR) | YES_BIZ |

Requires:
- Add `UpiInApp(UpiInAppData)` variant to `UpiData` enum in `payment_method_data.rs`
- Define `UpiInAppData` struct with required fields
- Add corresponding proto variant in `payment_methods.proto`
- Add proto-to-domain conversion

### 3.3 Branch Merge

| Branch | Content | Status |
|---|---|---|
| `feat/phonepe-refresh-wallet-balance` | `TriggerOtpForWallet` + `RefreshWalletBalance` flow types, PhonePe real implementations | Exists, not on main |

---

## 4. Prioritized PG Migration Plan

### Tier 1: Expand Existing CS Connectors

These PGs already have connectors in CS with partial payment method support. Expansion means adding new payment method branches to existing transformers and implementing missing flows.

---

#### 4.1 RAZORPAY

| Field | Value |
|---|---|
| **Priority** | Tier 1, #1 |
| **Action** | Expand existing connector |
| **CS Directory** | `connectors/razorpay/` + `connectors/razorpayv2/` |
| **Current CS State** | Most complete connector. 7 real flows (Authorize, PSync, CreateOrder, Refund, RSync, Capture, IncomingWebhook). Card + UPI implemented. |
| **CS Delegation** | Yes -- euler-api-txns delegates `getSdkParams` and `sendCollectRequest` to CS, gated by feature flags |

**Payment Methods to Add:**

| Instrument Group | Method Subtype | Current CS State | Action |
|---|---|---|---|
| UPI | UPI_PAY | Implemented | None |
| UPI | UPI_COLLECT | Implemented | None |
| UPI | UPI_QR | Implemented | None |
| CARD | CREDIT CARD | Implemented | None |
| CARD | DEBIT CARD | Implemented | None |
| WALLET | REDIRECT_WALLET_DEBIT | Enum variants declared, NOT implemented | Add wallet branch in transformer |
| NET BANKING | NET BANKING | Enum variants declared, NOT implemented | Add NB branch in transformer |

**Source Code:**
- euler-api-txns: `Gateway/Razorpay/` (20+ flows, complete)
- euler-api-gateway: `Gateway/Razorpay/` (with HyperSwitch v2 delegation)

**Estimated Effort:** Low -- enum variants already exist, just need transformer logic and API field mapping for Wallet + NB.

**Dependencies:** None

---

#### 4.2 PAYU

| Field | Value |
|---|---|
| **Priority** | Tier 1, #2 |
| **Action** | Expand existing connector |
| **CS Directory** | `connectors/payu/` |
| **Current CS State** | 3 real flows (Authorize, PSync, UpdateMandateToken). UPI only (Collect, Intent, QR). Cards/Wallet/NB return `NotSupported`. Has `determine_upi_app_name` with TODO. |
| **CASH Handling** | CASH is a PayU `pg` field value -- handled here by adding `pg="CASH"` in authorize request body when payment mode is cash |

**Payment Methods to Add:**

| Instrument Group | Method Subtype | Current CS State | Action |
|---|---|---|---|
| UPI | UPI_PAY | Implemented | None |
| UPI | UPI_COLLECT | Implemented | None |
| UPI | UPI_QR | Implemented | None |
| CARD | CREDIT CARD | Returns `NotSupported` | Add card branch in transformer |
| CARD | DEBIT CARD | Returns `NotSupported` | Add card branch in transformer (same as credit) |
| WALLET | REDIRECT_WALLET_DEBIT | Returns `NotSupported` | Add wallet branch in transformer |
| WALLET | DIRECT_WALLET_DEBIT | Returns `NotSupported` | Add wallet branch + DirectDebit flow |
| NET BANKING | NET BANKING | Returns `NotSupported` | Add NB branch in transformer |
| CASH | CASH | Not handled | Add `pg="CASH"` parameter support in authorize request |

**Additional Work:**
- Implement `determine_upi_app_name` (currently has TODO comment; CRED app name mapping documented in comments but not wired)
- Add Refund, Capture, Void flows (currently stubs)

**Source Code:**
- euler-api-txns: `Gateway/Payu/` (20+ flows, most comprehensive)
- euler-api-gateway: `Gateway/Payu/`

**Estimated Effort:** Medium -- multiple payment method branches + missing flows + CASH parameter.

**Dependencies:** `DirectDebit` flow type (for DIRECT_WALLET_DEBIT)

---

#### 4.3 PHONEPE

| Field | Value |
|---|---|
| **Priority** | Tier 1, #3 |
| **Action** | Expand existing connector |
| **CS Directory** | `connectors/phonepe/` |
| **Current CS State** | 2 real flows (Authorize, PSync). UPI only (Intent, QR, Collect). Has checksum (X-VERIFY) headers, IRCTC merchant-specific handling. |
| **CS Delegation** | Yes -- euler-api-txns delegates `getSdkParams` and `sendCollectRequest` to CS, gated by feature flags |

**Payment Methods to Add:**

| Instrument Group | Method Subtype | Current CS State | Action |
|---|---|---|---|
| UPI | UPI_PAY | Implemented | None |
| UPI | UPI_COLLECT | Implemented | None |
| UPI | UPI_QR | Implemented | None |
| CARD | CREDIT CARD | Not implemented | Add card branch (PhonePe uses separate checkout API for cards) |
| CARD | DEBIT CARD | Not implemented | Add card branch (same type as credit) |
| WALLET | REDIRECT_WALLET_DEBIT | Not implemented | Add wallet redirect branch |
| WALLET | DIRECT_WALLET_DEBIT | Not implemented | Full wallet chain (TriggerOTP -> Link -> Balance -> DirectDebit -> Delink) |
| NET BANKING | NET BANKING | Not implemented | Add NB branch (PhonePe separate checkout API) |

**Additional Work:**
- Merge `feat/phonepe-refresh-wallet-balance` branch (has TriggerOtpForWallet + RefreshWalletBalance with real PhonePe implementations)
- Add Refund, Void flows (currently stubs)
- Fix missing iOS CRED mapping in `map_ios_payment_source_to_target_app`

**Source Code:**
- euler-api-txns: `Gateway/PhonePe/` (20+ flows, CS delegation exists)
- euler-api-gateway: `Gateway/PhonePe/` (HyperSwitch v2 delegation)

**Estimated Effort:** High -- Card/NB use different PhonePe API (checkout), full wallet chain needs 3 new flow types, branch merge required.

**Dependencies:** Branch merge (`feat/phonepe-refresh-wallet-balance`), `DirectDebit` flow type, `LinkWallet` flow type, `DelinkWallet` flow type

---

#### 4.4 GOCASHFREE

| Field | Value |
|---|---|
| **Priority** | Tier 1, #4 |
| **Action** | Expand existing connector |
| **CS Directory** | `connectors/cashfree/` (note: named `cashfree` in CS, `GOCASHFREE` in user data) |
| **Current CS State** | 2 real flows (CreateOrder, Authorize). UPI Collect + Intent only. Card/NB/Wallet structs exist but wired as `Option<()>` = None. Requires 2-phase flow (CreateOrder before Authorize). |

**Payment Methods to Add:**

| Instrument Group | Method Subtype | Current CS State | Action |
|---|---|---|---|
| UPI | UPI_PAY | Implemented (Intent) | None |
| UPI | UPI_COLLECT | Implemented | None |
| UPI | UPI_QR | Not implemented | Add QR branch |
| CARD | CREDIT CARD | Struct exists, wired as None | Implement card branch |
| CARD | DEBIT CARD | Struct exists, wired as None | Implement card branch (same) |
| WALLET | REDIRECT_WALLET_DEBIT | Struct exists, wired as None | Implement wallet branch |
| NET BANKING | NET BANKING | Struct exists, wired as None | Implement NB branch |

**Additional Work:**
- Add PSync, Capture, Void, Refund, RSync flows (currently stubs)

**Source Code:**
- euler-api-txns: `Gateway/Cashfree/` (20+ flows, V2/V3 API)
- euler-api-gateway: `Gateway/Cashfree/`

**Estimated Effort:** Medium -- structs already scaffolded (even if None), need to wire real data + add missing flows.

**Dependencies:** None

---

### Tier 2: New Connectors from euler-api-txns

These PGs have comprehensive source in euler-api-txns but no connector in CS yet. Full connector creation required.

---

#### 4.5 EASEBUZZ

| Field | Value |
|---|---|
| **Priority** | Tier 2, #1 |
| **Action** | Create new connector |
| **CS Directory** | Does not exist |
| **Source** | euler-api-txns: `Gateway/EaseBuzz/` (20+ flows, emandate support) |

**Payment Methods:**

| Instrument Group | Method Subtype | Action |
|---|---|---|
| UPI | UPI_PAY | Implement |
| UPI | UPI_COLLECT | Implement |
| UPI | UPI_QR | Implement |
| CARD | CREDIT CARD | Implement |
| CARD | DEBIT CARD | Implement |
| WALLET | REDIRECT_WALLET_DEBIT | Implement |
| NET BANKING | NET BANKING | Implement |

**Source Code:**
- euler-api-txns: `Gateway/EaseBuzz/` -- comprehensive, includes emandate
- euler-api-gateway: `Gateway/EaseBuzz/`

**Estimated Effort:** High -- new connector, 7 payment methods, full flow set.

**Dependencies:** None

---

#### 4.6 BILLDESK

| Field | Value |
|---|---|
| **Priority** | Tier 2, #2 |
| **Action** | Create new connector |
| **CS Directory** | Does not exist |
| **Source** | euler-api-txns: `Gateway/Billdesk/` (20+ flows, V1/V2 API, JWT auth) |

**Payment Methods:**

| Instrument Group | Method Subtype | Action |
|---|---|---|
| UPI | UPI_PAY | Implement |
| UPI | UPI_COLLECT | Implement |
| CARD | CREDIT CARD | Implement |
| CARD | DEBIT CARD | Implement |
| NET BANKING | NET BANKING | Implement |

**Notable Complexity:** V1/V2 API versions, JWT-based authentication, rewards support.

**Source Code:**
- euler-api-txns: `Gateway/Billdesk/` -- V1/V2, JWT
- euler-api-gateway: `Gateway/Billdesk/`

**Estimated Effort:** High -- JWT auth complexity, dual API versions.

**Dependencies:** None

---

#### 4.7 PINELABS

| Field | Value |
|---|---|
| **Priority** | Tier 2, #3 |
| **Action** | Create new connector |
| **CS Directory** | Does not exist |
| **Source** | euler-api-txns: `Gateway/PineLabs/` (15+ flows, EMI/card focused) |

**Payment Methods:**

| Instrument Group | Method Subtype | Action |
|---|---|---|
| CARD | CREDIT CARD | Implement |
| CARD | DEBIT CARD | Implement |

**Notable Complexity:** Non-standard `authenticateRequest` pattern, EMI support.

**Source Code:**
- euler-api-txns: `Gateway/PineLabs/` -- card/EMI focused
- euler-api-gateway: `Gateway/PineLabs/`

**Estimated Effort:** Medium -- card-only, but non-standard auth pattern.

**Dependencies:** None

---

#### 4.8 AMAZONPAY

| Field | Value |
|---|---|
| **Priority** | Tier 2, #4 |
| **Action** | Create new connector |
| **CS Directory** | Does not exist |
| **Source** | euler-api-txns: `Gateway/AmazonPay/` (20+ wallet flows) |

**Payment Methods:**

| Instrument Group | Method Subtype | Action |
|---|---|---|
| WALLET | REDIRECT_WALLET_DEBIT | Implement |
| WALLET | DIRECT_WALLET_DEBIT | Implement (needs DirectDebit flow) |

**Notable Complexity:** Wallet-only PG with complex flow chain (TriggerOTP -> Link -> Balance -> DirectDebit -> Delink). Requires all 3 new wallet flow types.

**Source Code:**
- euler-api-txns: `Gateway/AmazonPay/` -- comprehensive wallet flows
- euler-api-gateway: NOT present (no gateway directory)

**Estimated Effort:** High -- needs all 3 new flow types, complex wallet chain.

**Dependencies:** `DirectDebit`, `LinkWallet`, `DelinkWallet` flow types. Branch merge for `TriggerOtpForWallet` + `RefreshWalletBalance`.

---

#### 4.9 LAZYPAY

| Field | Value |
|---|---|
| **Priority** | Tier 2, #5 |
| **Action** | Create new connector |
| **CS Directory** | Does not exist |
| **Source** | euler-api-txns: `Gateway/LazyPay/` (20+ flows, BNPL/wallet) |

**Payment Methods:**

| Instrument Group | Method Subtype | Action |
|---|---|---|
| WALLET | REDIRECT_WALLET_DEBIT | Implement |

**Notable Complexity:** Multiple API versions (V1/V2/V6), BNPL (Buy Now Pay Later) pattern. May map to `PayLater` type instead of `Wallet` depending on actual flow.

**Source Code:**
- euler-api-txns: `Gateway/LazyPay/` -- multi-version
- euler-api-gateway: `Gateway/LazyPay/`

**Estimated Effort:** Medium -- single payment method, but multi-version API complexity.

**Dependencies:** None (redirect wallet doesn't need new flow types)

---

### Tier 3: New Connectors from euler-api-gateway

These PGs have source primarily/only in euler-api-gateway (not euler-api-txns). They use the gateway-layer patterns (BasicGatewayFlow, Newton modules).

---

#### 4.10 PINELABS_ONLINE

| Field | Value |
|---|---|
| **Priority** | Tier 3, #1 |
| **Action** | Create new connector |
| **CS Directory** | Does not exist |
| **euler-api-txns State** | Only RemoteGateway dispatch (no local directory) |
| **Source** | euler-api-gateway: `Gateway/PineLabsOnline/` -- **22+ BasicGatewayFlow instances, most comprehensive gateway connector** |

**Payment Methods:**

| Instrument Group | Method Subtype | Action |
|---|---|---|
| UPI | UPI_PAY | Implement |
| UPI | UPI_COLLECT | Implement |
| CARD | CREDIT CARD | Implement |
| CARD | DEBIT CARD | Implement |
| NET BANKING | NET BANKING | Implement |

**Notable Complexity:** Most comprehensive euler-api-gateway connector with 22+ flow instances. Rich source material for migration.

**Source Code:**
- euler-api-gateway: `Gateway/PineLabsOnline/` -- 22+ BasicGatewayFlow instances
- euler-api-txns: RemoteGateway dispatch only (no local logic)

**Estimated Effort:** High -- many flows to port, but excellent source documentation.

**Dependencies:** None

---

#### 4.11 KOTAK_BIZ

| Field | Value |
|---|---|
| **Priority** | Tier 3, #2 |
| **Action** | Create new connector |
| **CS Directory** | Does not exist |
| **euler-api-txns State** | 2 stubs only |
| **Source** | euler-api-gateway: `Gateway/KotakBiz/` -- **Newton shared module** |

**Payment Methods:**

| Instrument Group | Method Subtype | Action |
|---|---|---|
| UPI | UPI_PAY | Implement |

**Notable Complexity:** Uses Newton shared module (shared infrastructure with YES_BIZ). UPI-only, relatively simple.

**Source Code:**
- euler-api-gateway: `Gateway/KotakBiz/` -- Newton shared module
- euler-api-txns: 2 stubs only

**Estimated Effort:** Low -- single payment method, Newton module pattern.

**Dependencies:** None (but shared patterns with YES_BIZ -- implement together)

---

#### 4.12 YES_BIZ

| Field | Value |
|---|---|
| **Priority** | Tier 3, #3 |
| **Action** | Create new connector |
| **CS Directory** | Does not exist |
| **euler-api-txns State** | RemoteGateway only |
| **Source** | euler-api-gateway: `Gateway/YesBiz/` -- **Newton shared module** |

**Payment Methods:**

| Instrument Group | Method Subtype | Action |
|---|---|---|
| UPI | UPI_INAPP | Implement (**needs new `UpiData::UpiInApp` variant**) |

**Notable Complexity:** Uses Newton shared module (shared with KOTAK_BIZ). Only PG requiring the new `UpiInApp` variant.

**Source Code:**
- euler-api-gateway: `Gateway/YesBiz/` -- Newton shared module
- euler-api-txns: RemoteGateway only

**Estimated Effort:** Low-Medium -- single payment method, but requires new UpiInApp infrastructure.

**Dependencies:** `UpiData::UpiInApp` variant creation

---

#### 4.13 SODEXO

| Field | Value |
|---|---|
| **Priority** | Tier 3, #4 |
| **Action** | Create new connector |
| **CS Directory** | Does not exist |
| **euler-api-txns State** | Stored card detail only (no flows) |
| **Source** | euler-api-gateway: `Gateway/Sodexo/` |

**Payment Methods:**

| Instrument Group | Method Subtype | Action |
|---|---|---|
| CARD | DEBIT CARD | Implement |

**Notable Complexity:** Debit card only. Sodexo meal cards are treated as debit cards.

**Source Code:**
- euler-api-gateway: `Gateway/Sodexo/`
- euler-api-txns: stored card detail only

**Estimated Effort:** Low -- single payment method, card-only.

**Dependencies:** None

---

### Tier 4: Special Cases

---

#### 4.14 CRED

| Field | Value |
|---|---|
| **Priority** | Tier 4, #1 |
| **Action** | Create new connector |
| **CS Directory** | Does not exist |
| **Source** | **euler-api-gateway: `Gateway/CRED/`** -- Full connector (7 files: Types.hs, Routes.hs, Transforms.hs, Flows.hs, Instances.hs, Instance.hs, Utils.hs) |

**Payment Methods:**

| Instrument Group | Method Subtype | Action |
|---|---|---|
| WALLET | CRED_INTENT | Implement as Wallet type |

**Architecture -- Device Instrument Provider Pattern:**
- CRED uses a special "Device Instrument Provider" (DIP) pattern
- Flow path: euler-api-txns -> POST `/deviceInstrumentProvider/order` (with `x-gateway: CRED` header) -> euler-api-gateway -> CRED connector
- Request type: `DeviceTokenOrdCreateReq`
- Response type: `DeviceTokenOrdCreateResp`
- Auth: `DeviceTokenCredentials`
- Key BasicGatewayFlow: `BasicGatewayFlow CRED DeviceInstrumentProviderCreateOrder DeviceInstrumentProviderCreateOrderResp`

**CRED_INTENT vs CRED_COLLECT:**
- Determined by `credAppPresent` boolean in SDK PG params (euler-api-txns `TransactionTransforms.hs:1317-1321`)
- `True` = CRED_INTENT (app installed, intent/redirect flow)
- `False` = CRED_COLLECT (app not installed, collect/fallback flow)

**Note:** Earlier analysis incorrectly stated CRED had no Haskell source. CRED has a **complete connector** in euler-api-gateway with full Types, Routes, Transforms, Flows, and Instances.

**Source Code:**
- euler-api-gateway: `Gateway/CRED/` -- complete connector (7 files)
- euler-api-txns: RemoteGateway dispatch (`callDeviceInstrumentProviderCreateOrder` at `Remote/CommonService.hs:8218`)

**Estimated Effort:** Medium -- DIP pattern is non-standard, but full source available. Need to determine if CS should use DIP pattern or flatten to standard Authorize flow.

**Dependencies:** None (but need architectural decision on DIP pattern handling)

---

#### 4.15 CASH

| Field | Value |
|---|---|
| **Priority** | Tier 4, #2 |
| **Action** | Part of PayU expansion (NOT a separate connector) |
| **CS Directory** | N/A -- handled within `connectors/payu/` |

**CASH is not a real payment gateway.** It is a PayU `pg` field value. When a merchant selects "Cash" as payment mode, PayU's authorize API is called with `pg="CASH"` in the request body.

**Action:** When expanding PayU's payment method support (Tier 1, #2), include `pg="CASH"` as a valid payment mode parameter in the authorize request builder.

**Estimated Effort:** Trivial -- single parameter addition within PayU expansion.

**Dependencies:** PayU expansion (4.2)

---

## 5. Per-Payment-Method Patterns & Rules

### 5.1 UPI (UpiData)

**CS Type:** `PaymentMethodData::Upi(UpiData::*)`

**Variants:**
- `UpiCollect(UpiCollectData)` -- contains VPA
- `UpiIntent(UpiIntentData)` -- contains optional app name
- `UpiQr(UpiQrData)` -- QR code generation
- `UpiInApp(UpiInAppData)` -- **NEW, to be created** for YES_BIZ

**Transformer Branching Pattern (from existing connectors):**

PayU example (`connectors/payu/transformers.rs`):
```rust
match payment_method_data {
    PaymentMethodData::Upi(upi_data) => match upi_data {
        UpiData::UpiCollect(upi_collect_data) => {
            // Build collect request with VPA
        }
        UpiData::UpiIntent(upi_intent_data) => {
            // Build intent request, determine app name
        }
        UpiData::UpiQr(upi_qr_data) => {
            // Build QR request
        }
    },
    _ => Err(errors::ConnectorError::NotSupported { ... }),
}
```

**Haskell Source Pattern (euler-api-txns):**
In `TransactionTransforms.hs`, the `getSourceObject` function (lines 1316-1339) switches on `sourceObject`:
- `"UPI_PAY"` -> intent flow
- `"UPI_COLLECT"` -> collect flow
- `"UPI_QR"` -> QR flow

**Key Fields:**

| CS Field | Haskell Source | Notes |
|---|---|---|
| `vpa` (UpiCollect) | `upiVpa` / `virtualPaymentAddress` | Customer's VPA for collect |
| `app_name` (UpiIntent) | `upiAppName` / `sourceObject` | Target UPI app (gpay, phonepe, etc.) |

**Common Pitfalls:**
- PayU's `determine_upi_app_name` has a TODO -- CRED app name mapping exists in comments but isn't wired
- PhonePe's `map_ios_payment_source_to_target_app` is missing CRED mapping for iOS

---

### 5.2 Cards (Card\<T\>)

**CS Type:** `PaymentMethodData::Card(Card<T>)`

**No credit/debit distinction.** Both credit and debit cards use the same `Card` type. The card network is a field, not a type variant.

**Transformer Branching Pattern (from Razorpay):**

Razorpay example (`connectors/razorpay/transformers.rs`):
```rust
match payment_method_data {
    PaymentMethodData::Card(card) => {
        // Access card.card_number, card.card_exp_month, etc.
        // Build PG-specific card payment request
    }
    // ...
}
```

**Haskell Source Pattern:**
Card flows typically involve:
- `authenticateRequest` -- 3DS authentication
- `authorizeRequest` -- actual charge
- Tokenization / mandate flows

**Key Fields:**

| CS Field | Haskell Source | Notes |
|---|---|---|
| `card_number` | `cardNumber` | PAN (PCI scope) |
| `card_exp_month` | `cardExpMonth` | |
| `card_exp_year` | `cardExpYear` | |
| `card_cvv` | `cardSecurityCode` | CVV/CVC |
| `card_holder_name` | `nameOnCard` | Optional |

**Common Pitfalls:**
- PCI scope: `DefaultPCIHolder` vs `VaultTokenHolder` -- ensure correct type parameter
- Some PGs (PineLabs) have non-standard `authenticateRequest` patterns

---

### 5.3 Wallet (WalletData)

**CS Type:** `PaymentMethodData::Wallet(WalletData::*ProviderRedirect)`

**Per-provider variants** -- no abstract redirect/direct distinction.

**Full Wallet Flow Chain (for PGs supporting direct debit):**

```
TriggerOtpForWallet  ->  user receives OTP
        |
        v
LinkWallet (NEW)     ->  wallet linked using OTP
        |
        v
RefreshWalletBalance ->  check available balance
        |
        v
DirectDebit (NEW)    ->  charge wallet directly
        |
        v
DelinkWallet (NEW)   ->  unlink wallet (cleanup)
```

**Redirect-only wallets** (simpler): Just use `Authorize` flow with `WalletData::*ProviderRedirect` -- user is redirected to wallet provider's page.

**Transformer Branching Pattern (from Adyen):**

Adyen example (`connectors/adyen/transformers.rs`):
```rust
PaymentMethodData::Wallet(wallet_data) => match wallet_data {
    WalletData::ApplePayRedirect(applepay_data) => { ... }
    WalletData::GooglePayRedirect(googlepay_data) => { ... }
    WalletData::PhonePeRedirect(phonepe_data) => { ... }
    _ => Err(errors::ConnectorError::NotSupported { ... }),
}
```

**Haskell Source Pattern:**
Wallet flows in euler-api-txns:
- `triggerOTPForWallet` -> `linkOTPForWallet` -> `getWalletBalance` -> `directWalletDebit` -> `delinkWallet`
- Each is a separate gateway function with its own request/response types

**Key Fields:**

| CS Field | Haskell Source | Notes |
|---|---|---|
| Provider variant | `walletType` / gateway identity | Determines which WalletData variant |
| `redirect_url` | `redirectUrl` | For redirect wallets |
| `otp` | `walletOtp` | For link/debit flows |

**Common Pitfalls:**
- AmazonPay has the most complex wallet chain in euler-api-txns
- PhonePe wallet implementations exist on feature branch, not main
- Direct debit vs redirect is a flow distinction, not a type distinction

---

### 5.4 Net Banking / BankRedirect

**CS Type:** `PaymentMethodData::BankRedirect(BankRedirectData)`

**Transformer Branching Pattern:**

```rust
PaymentMethodData::BankRedirect(bank_redirect_data) => {
    // Access bank_redirect_data.bank_code, etc.
    // Build PG-specific NB request (typically redirect-based)
}
```

**Haskell Source Pattern:**
NB flows are typically redirect-based:
- Build form with bank code + merchant params
- Redirect user to bank's netbanking page
- Handle callback/webhook on completion

**Key Fields:**

| CS Field | Haskell Source | Notes |
|---|---|---|
| `bank_code` | `bankCode` / `issuingBank` | Bank identifier |
| `bank_name` | `bankName` | Display name |

**Common Pitfalls:**
- Bank code formats vary by PG (HDFC vs HDFC_NET vs hdfc)
- Some PGs (BillDesk) use different API versions for NB vs other methods

---

## 6. Cross-Cutting Concerns

### 6.1 CRED as Standalone Gateway

CRED is **not** a UPI app variant or a wallet provider within another PG. It is a standalone Device Instrument Provider gateway with its own connector in euler-api-gateway. When PayU or PhonePe reference "CRED" in their UPI app name mappings, they are handling the case where CRED's UPI handle is used through their UPI rail -- this is different from the CRED gateway itself.

For CS migration:
- CRED should be its own connector (like any other PG)
- The DIP (Device Instrument Provider) pattern from euler-api-gateway needs to be mapped to CS's standard flow pattern
- PayU/PhonePe's CRED app name mappings should also be completed (separate from the CRED connector)

### 6.2 CASH as PayU Parameter

CASH appears in the data as a "PG" but is actually a PayU payment mode. When users pay via cash (e.g., at retail points), PayU's API is called with `pg="CASH"`. No separate connector needed -- just ensure PayU's authorize request builder supports this `pg` value.

### 6.3 Newton Shared Module (KOTAK_BIZ, YES_BIZ)

KOTAK_BIZ and YES_BIZ both use the Newton shared module in euler-api-gateway. This means:
- Shared HTTP client, auth patterns, request/response serialization
- Similar connector structure -- implement one, adapt for the other
- Recommend implementing KOTAK_BIZ first (simpler, UPI_PAY only), then YES_BIZ (needs UpiInApp variant)

### 6.4 CS Delegation Already in Place

PhonePe and Razorpay already have CS delegation wired in euler-api-txns:
- `getSdkParams` -> CS
- `sendCollectRequest` -> CS
- Gated by feature flags

This means expanding these connectors in CS will be picked up by production traffic when feature flags are enabled. No additional routing work needed for these two PGs' existing delegated flows.

### 6.5 Wallet Flow Chain: Full Migration

Per decision, the **entire wallet chain** should be migrated to CS (not just redirect):
- `TriggerOtpForWallet` -- exists on feature branch
- `LinkWallet` -- **new flow type needed**
- `RefreshWalletBalance` -- exists on feature branch
- `DirectDebit` -- **new flow type needed**
- `DelinkWallet` -- **new flow type needed**

This affects: PHONEPE (Tier 1), AMAZONPAY (Tier 2), PAYU (Tier 1, for DIRECT_WALLET_DEBIT), and any future PG with direct wallet debit.

**Recommended implementation order:**
1. Merge `feat/phonepe-refresh-wallet-balance` branch
2. Create `DirectDebit` flow type (most commonly needed)
3. Create `LinkWallet` flow type
4. Create `DelinkWallet` flow type
5. Implement PhonePe wallet chain (has real implementations on branch)
6. Implement AmazonPay wallet chain (most complex)

### 6.6 Two-Phase Flow Pattern (GoCashfree)

GoCashfree requires `CreateOrder` before `Authorize` (two-phase). This pattern already exists in CS and works. Other PGs that may need similar patterns should follow the Cashfree precedent.

### 6.7 Effort Summary

| Tier | PG | Effort | New Infra |
|---|---|---|---|
| 1 | RAZORPAY | Low | -- |
| 1 | PAYU | Medium | DirectDebit flow |
| 1 | PHONEPE | High | Branch merge + 3 flow types |
| 1 | GOCASHFREE | Medium | -- |
| 2 | EASEBUZZ | High | -- |
| 2 | BILLDESK | High | -- |
| 2 | PINELABS | Medium | -- |
| 2 | AMAZONPAY | High | 3 flow types |
| 2 | LAZYPAY | Medium | -- |
| 3 | PINELABS_ONLINE | High | -- |
| 3 | KOTAK_BIZ | Low | -- |
| 3 | YES_BIZ | Low-Medium | UpiInApp variant |
| 3 | SODEXO | Low | -- |
| 4 | CRED | Medium | DIP pattern decision |
| 4 | CASH | Trivial | -- (part of PayU) |
