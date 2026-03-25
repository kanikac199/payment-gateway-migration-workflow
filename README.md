# Payment Gateway Migration Workflow

**AI-agent-executable playbook for migrating entire payment gateway connectors from `euler-api-gateway` (Haskell) or `euler-api-txns` (Haskell/PureScript) to `connector-service` (Rust).**

This repository contains structured workflow documentation that an AI coding agent (or a human engineer) can follow to migrate **all flows** for a payment gateway connector in a single operation. The docs are designed to be consumed by AI agents as prompts -- copy, fill in placeholders, and execute.

---

## What This Solves

Juspay's payment connector ecosystem spans three repositories:

| Repository | Language | Connectors | Architecture |
|------------|----------|------------|--------------|
| `euler-api-gateway` | Haskell (GHC 9.2.8) | 195+ | Typeclass-driven (`BasicGatewayFlow` with associated types, Servant routes) |
| `euler-api-txns` | Haskell (GHC 8.8.3), transpiled PureScript | 140+ | Convention-based (pattern matching in `CommonGateway.hs`, generated code) |
| `connector-service` | Rust (1.70+) | 80+ | Trait-based (`ConnectorIntegrationV2`, `ConnectorEnum`, stateless) |

Some PGs exist in **both** Haskell repos (with different flows in each). This workflow handles migrating from **either** source, with the user specifying which repo contains the target PG.

### How This Differs from `flow-migration-workflow`

| Aspect | flow-migration-workflow | payment-gateway-migration-workflow |
|--------|------------------------|-----------------------------------|
| **Scope** | Single flow (e.g., `VerifyOtpForWallet`) | Entire PG connector (all flows) |
| **Source** | `euler-api-txns` only | `euler-api-gateway` OR `euler-api-txns` |
| **Source architecture** | One (convention-based) | Two (typeclass-driven AND convention-based) |
| **Branch strategy** | One branch per flow | One branch per PG connector |
| **Subagent pipeline** | 5 subagents (linear) | 6 subagents (with batch flow processing) |
| **Bridge building** | Included (Haskell side) | Out of scope (CS implementation only) |

---

## Quick Start

### For AI Agents

1. Open [agent_prompt.md](agent_prompt.md)
2. Copy the prompt template for your scenario
3. Replace the `{{PLACEHOLDERS}}`:
   - `{{PG_NAME}}` -- the payment gateway to migrate (e.g., `Razorpay`, `PhonePe`, `STRIPE`)
   - `{{SOURCE_REPO}}` -- `euler-api-gateway` or `euler-api-txns`
4. Paste the filled prompt into your AI coding agent
5. The agent orchestrates 6 subagents to complete the migration

**Prompt variants available:**

| Variant | Use Case |
|---------|----------|
| **Full PG migration** | Migrate all flows for a gateway end-to-end |
| **Dry run** | Analysis only -- produces a migration plan without writing code |
| **Batch planning** | Plan migrations for multiple gateways at once |
| **Add single flow** | Add one flow to a PG that already exists in connector-service |

### For Human Engineers

1. Start at [1_orchestrator.md](1_orchestrator.md) -- the master entry point
2. Follow steps sequentially; each step links to a detailed sub-document
3. Use [8_pg_migration_checklist.md](8_pg_migration_checklist.md) as a standalone checklist

### Quick Path (experienced engineers)

```
3.2_pre_migration_checklist.md  -->  Fill checklist for your PG
        |
        v
4.1 or 4.2 (source analysis)   -->  Analyze PG in source repo
        |
        v
5.1_create_connector.md        -->  Build connector scaffold in Rust
        |
        v
5.3_implement_flows.md          -->  Implement all flows
        |
        v
7.1_testing_strategy.md         -->  Test each flow via grpcurl
        |
        v
8_pg_migration_checklist.md     -->  Sign-off
```

---

## Repository Structure

```
payment-gateway-migration-workflow/
|
+-- README.md                              <-- You are here
+-- 1_orchestrator.md                      <-- Master entry point
+-- agent_prompt.md                        <-- AI agent prompt templates
|
+-- 2_overview/
|   +-- 2.1_strategy.md                    <-- Full PG migration strategy
|   +-- 2.2_euler_api_gateway_arch.md      <-- Typeclass-driven architecture
|   +-- 2.3_euler_api_txns_arch.md         <-- Convention-based architecture
|   +-- 2.4_connector_service_arch.md      <-- Target trait-based architecture
|
+-- 3_planning/
|   +-- 3.1_pg_inventory.md                <-- PG inventory across all 3 repos
|   +-- 3.2_pre_migration_checklist.md     <-- Per-PG analysis checklist
|   +-- 3.3_decision_trees.md              <-- Source selection, priority decisions
|
+-- 4_source_analysis/
|   +-- 4.1_from_euler_api_gateway.md      <-- Analyzing PGs in typeclass architecture
|   +-- 4.2_from_euler_api_txns.md         <-- Analyzing PGs in convention architecture
|
+-- 5_migration/
|   +-- 5.1_create_connector.md            <-- Connector scaffold in Rust
|   +-- 5.2_new_flow_types.md              <-- Batch flow type creation (7-layer)
|   +-- 5.3_implement_flows.md             <-- Per-flow implementation
|   +-- 5.4_rollout.md                     <-- Gradual rollout strategy
|
+-- 6_reference/
|   +-- 6.1_gateway_type_mapping.md        <-- euler-api-gateway -> Rust mappings
|   +-- 6.2_txns_type_mapping.md           <-- euler-api-txns -> Rust mappings
|   +-- 6.3_code_pattern_translation.md    <-- Haskell -> Rust cookbook
|   +-- 6.4_file_references.md             <-- Key paths in all 3 repos
|
+-- 7_testing/
|   +-- 7.1_testing_strategy.md            <-- Per-flow grpcurl testing
|   +-- 7.2_validation_checklist.md        <-- Sign-off + rollback
|
+-- 8_pg_migration_checklist.md            <-- Standalone PG checklist
```

---

## Source Architecture Summary

### euler-api-gateway (Typeclass-Driven)

Each connector follows a **standardized module structure**:

```
gateway/src/Euler/API/Gateway/Gateway/<PG_NAME>/
    Types.hs        -- Request/response data types
    Routes.hs       -- Servant API type definitions + HTTP client functions
    Transforms.hs   -- Euler domain types <-> gateway-specific types
    Flows.hs        -- Business logic (transforms + routes + response handling)
    Instances.hs    -- BasicGatewayFlow typeclass instances per flow
```

Central dispatch: `Common.hs` (~6483 lines) pattern-matches on a `Gateway` enum to route operations to the correct connector implementation.

Key typeclass: `BasicGatewayFlow` with methods: `validateRequest`, `getAccountDetails`, `makeGatewayRequest`, `addAuthentication`, `callAPI`, `handleResponse`, `handleError`.

### euler-api-txns (Convention-Based)

Each connector follows a **convention-based pattern**:

```
euler-x/src-generated/Gateway/<PG_NAME>/
    Flow.hs         -- Main flow logic (initiate, sync, refund, webhook)
    Types.hs        -- Request/response types
    Transforms.hs   -- Data transformations
    Endpoints.hs    -- API endpoint URLs (optional)
```

Central dispatch: `CommonGateway.hs` (~1672+ lines) pattern-matches on a `Gateway` enum via per-function dispatchers (e.g., `initiateTxn`, `syncWithGateway`).

No formal typeclass interface -- connectors follow naming conventions. Code is transpiled from PureScript to Haskell.

### connector-service (Trait-Based Target)

Each connector implements:

```
crates/integrations/connector-integration/src/connectors/<pg_name>/
    mod.rs           -- ConnectorCommon + ConnectorIntegrationV2 trait impls
    transformers.rs  -- Request/response type conversions (TryFrom impls)
```

Core trait: `ConnectorIntegrationV2<Flow, ResourceCommonData, Req, Resp>` with methods: `get_url`, `get_headers`, `get_request_body`, `handle_response_v2`, `get_error_response_v2`.

---

## PG Overlap Between Source Repos

Some PGs have implementations in **both** `euler-api-gateway` and `euler-api-txns`:
- Different flows may be in different repos (e.g., payment flows in gateway, wallet flows in txns)
- The analysis subagent checks both repos and presents overlap to the user
- The user decides whether to migrate from one source or both

---

## Testing

Each flow is tested independently via grpcurl against the PG's sandbox/preprod:

```bash
# Build and start the server
cargo build -p grpc-server
RUN_ENV=development ./target/debug/grpc-server &

# Test a flow (example: Razorpay Authorize)
grpcurl -plaintext \
  -H 'x-connector-config: {"config":{"Razorpay":{"api_key":"...","key1":"..."}}}' \
  -H 'x-merchant-id: MERCHANT' \
  -H 'x-tenant-id: default' \
  -H 'x-request-id: test_001' \
  -H 'x-connector-request-reference-id: ref_001' \
  -d '{"amount":{"value":"100"},"currency":"INR",...}' \
  localhost:8000 types.PaymentService/Authorize
```

See [7.1_testing_strategy.md](7_testing/7.1_testing_strategy.md) for the complete guide.

---

## Prerequisites

### Repos
- Access to `euler-api-gateway` (cloned locally)
- Access to `euler-api-txns` (cloned locally)
- Access to `connector-service` (cloned locally)

### Tools
- Rust toolchain (1.70+)
- `grpcurl` for gRPC testing (`brew install grpcurl`)
- Connector sandbox/preprod credentials

### For AI agent execution
- AI coding agent with file read/write, terminal access, subagent spawning
- All repos cloned at known paths
- Update repo paths in `agent_prompt.md` and `1_orchestrator.md`

---

*Last updated: 2026-03-24*
