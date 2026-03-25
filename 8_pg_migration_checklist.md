# 8. Quick-Reference: PG Migration Checklist

> **Use this as a standalone checklist when migrating one payment gateway connector.**
>
> Copy this checklist, fill in the PG name, and check off items as you go.
> For detailed instructions on any step, follow the linked documents.

---

## PG: `______________`

## Source: [ ] `euler-api-gateway` [ ] `euler-api-txns`

---

### 1. PLAN

> See [3.2_pre_migration_checklist.md](3_planning/3.2_pre_migration_checklist.md) for details

- [ ] Primary source repo identified
- [ ] Other repo checked for overlap
- [ ] Overlap decision made: [ ] Primary only [ ] Merge both [ ] Cherry-pick
- [ ] All flows listed with endpoints, auth, content types
- [ ] Feature toggles cataloged and classified
- [ ] External dependencies identified (encryption, proxy, multiple base URLs)
- [ ] Pre-call dependency chains documented
- [ ] Connector-service state checked (exists? which flows? real vs stub?)

---

### 2. ANALYZE SOURCE

> See [4.1_from_euler_api_gateway.md](4_source_analysis/4.1_from_euler_api_gateway.md) (gateway source)
> See [4.2_from_euler_api_txns.md](4_source_analysis/4.2_from_euler_api_txns.md) (txns source)

**If source = euler-api-gateway:**
- [ ] `BasicGatewayFlow` instance extracted (6 associated types, 8 methods)
- [ ] `GatewayResponseHandlingFlow` extracted
- [ ] `GetStatusFlow` extracted
- [ ] Routes.hs routes mapped to endpoints
- [ ] Transforms.hs request/response types cataloged

**If source = euler-api-txns:**
- [ ] All exported functions from Flow.hs listed
- [ ] Transforms.hs request/response types cataloged
- [ ] Types.hs data structures documented
- [ ] Endpoints.hs URLs captured
- [ ] CommonGateway.hs dispatcher entries found

**Both sources:**
- [ ] Sample request/response pairs captured
- [ ] Auth mechanism documented (API key, signature, cert, OAuth)
- [ ] Content type confirmed (JSON, XML, form-encoded)

---

### 3. SCAFFOLD (connector-service)

> See [5.1_create_connector.md](5_migration/5.1_create_connector.md) for details

- [ ] Connector struct created: `connectors/<name>/mod.rs`
- [ ] `ConnectorCommon` implemented (id, base_url, get_auth_header)
- [ ] `ConnectorEnum` variant added in `connector_types.rs`
- [ ] Registered in `connectors.rs` (connector list)
- [ ] Base URL(s) added to `config/development.toml`, `config/sandbox.toml`, `config/production.toml`
- [ ] `secondary_base_url` added (if PG uses multiple base URLs)
- [ ] `macro_connector_implementation!` for default impls of unsupported flows
- [ ] `create_all_prerequisites!` macro entries
- [ ] `cargo clippy` + `cargo +nightly fmt` clean
- [ ] `cargo build -p grpc-server` succeeds

*(Skip if connector already exists in connector-service)*

---

### 4. FLOW INFRASTRUCTURE

> See [5.2_new_flow_types.md](5_migration/5.2_new_flow_types.md) for details

- [ ] Identified flow types that don't exist yet in connector-service
- [ ] For each new flow type, created all 7 layers:
  1. Marker struct in `connector_flow.rs`
  2. Domain types (Req/Resp) in `domain_types`
  3. Sub-trait in `ConnectorServiceTrait`
  4. Proto definitions in `.proto` files
  5. Proto ↔ domain conversions
  6. Handler in grpc-server
  7. Default impls via `macro_connector_implementation!`
- [ ] Build succeeds after flow infra changes

*(Skip if all needed flow types already exist)*

---

### 5. IMPLEMENT FLOWS

> See [5.3_implement_flows.md](5_migration/5.3_implement_flows.md) for details

For each flow:

- [ ] `ConnectorIntegrationV2<Flow, ResourceCommonData, Req, Resp>` implemented
  - [ ] `get_url()` — correct endpoint from source analysis
  - [ ] `get_headers()` — auth headers, content-type, custom headers
  - [ ] `get_content_type()` — JSON/form-encoded/XML
  - [ ] `get_request_body()` — TryFrom conversion from domain types to connector request
  - [ ] `handle_response_v2()` — TryFrom conversion from connector response to domain types
  - [ ] `get_error_response_v2()` — error code/message extraction
- [ ] `transformers.rs` — request and response structs with serde derives
- [ ] Status mapping: gateway status → `AttemptStatus` (matches Haskell source)
- [ ] **`ResponseRouterData` uses exactly 2 type parameters** (NOT 5)

**Reference during implementation:**
- [6.1_gateway_type_mapping.md](6_reference/6.1_gateway_type_mapping.md) (if source = gateway)
- [6.2_txns_type_mapping.md](6_reference/6.2_txns_type_mapping.md) (if source = txns)
- [6.3_code_pattern_translation.md](6_reference/6.3_code_pattern_translation.md) (Haskell→Rust)

---

### 6. TEST

> See [7.1_testing_strategy.md](7_testing/7.1_testing_strategy.md) for details

- [ ] `cargo clippy --all-targets --all-features` passes
- [ ] `cargo +nightly fmt --all` produces no changes
- [ ] `cargo build -p grpc-server` succeeds
- [ ] gRPC server starts on localhost:8000

For each flow:
- [ ] Pre-call dependencies executed (real outputs, NO dummy values)
- [ ] `x-connector-config` header constructed correctly
- [ ] grpcurl request sent
- [ ] Response validated:
  - [ ] Correct endpoint URL in `rawConnectorRequest`
  - [ ] Headers match Haskell source
  - [ ] Body matches Haskell source
  - [ ] HTTP 200 from connector
  - [ ] Business data extracted correctly
- [ ] Result: PASS / CAPABILITY MISMATCH (documented)

**Per-flow test results:**

| Flow | Pre-calls | HTTP Status | Result |
|------|-----------|------------|--------|
| | | | |
| | | | |

---

### 7. PR

> See [7.1_testing_strategy.md § 7.1.11](7_testing/7.1_testing_strategy.md) for details

- [ ] Test-only config changes reverted (`git checkout config/`)
- [ ] Final `cargo clippy` + `cargo +nightly fmt` clean
- [ ] Committed with message: `feat(<connector>): migrate <PG> connector — <N> flows`
- [ ] Pushed to remote branch
- [ ] PR created with:
  - [ ] Summary (PG, source, flow count, flow list)
  - [ ] Per-flow test evidence (grpcurl + response, HTTP 200)
  - [ ] Credentials REDACTED in `x-connector-config`
  - [ ] Full response JSON included (NOT redacted)
  - [ ] Pre-call chains documented
  - [ ] Untestable flows documented (if any)

---

### 8. POST-MERGE (Rollout)

> See [5.4_rollout.md](5_migration/5.4_rollout.md) for details

- [ ] Deployed to staging
- [ ] Shadow traffic comparison: 0 discrepancies
- [ ] Canary: 1% traffic via feature flag
- [ ] Monitor: error rate, latency, success rate within bounds
- [ ] Gradual rollout: 1% → 10% → 50% → 100%
- [ ] Monitor for 2 weeks at 100%

---

## Sign-Off

| Role | Name | Date | Approved? |
|------|------|------|-----------|
| Developer | | | |
| Reviewer | | | |
| On-call/SRE | | | |

---

## Reference Documents

| Document | Purpose |
|----------|---------|
| [1_orchestrator.md](1_orchestrator.md) | Master execution sequence |
| [2.1_strategy.md](2_overview/2.1_strategy.md) | Migration strategy overview |
| [3.1_pg_inventory.md](3_planning/3.1_pg_inventory.md) | PG tiers and priorities |
| [3.2_pre_migration_checklist.md](3_planning/3.2_pre_migration_checklist.md) | Pre-migration analysis checklist |
| [3.3_decision_trees.md](3_planning/3.3_decision_trees.md) | Decision trees for source selection |
| [4.1_from_euler_api_gateway.md](4_source_analysis/4.1_from_euler_api_gateway.md) | Analysis guide (gateway source) |
| [4.2_from_euler_api_txns.md](4_source_analysis/4.2_from_euler_api_txns.md) | Analysis guide (txns source) |
| [5.1_create_connector.md](5_migration/5.1_create_connector.md) | Connector scaffold creation |
| [5.2_new_flow_types.md](5_migration/5.2_new_flow_types.md) | New flow type infrastructure |
| [5.3_implement_flows.md](5_migration/5.3_implement_flows.md) | Per-flow implementation |
| [6.1_gateway_type_mapping.md](6_reference/6.1_gateway_type_mapping.md) | Gateway → Rust type mapping |
| [6.2_txns_type_mapping.md](6_reference/6.2_txns_type_mapping.md) | Txns → Rust type mapping |
| [6.3_code_pattern_translation.md](6_reference/6.3_code_pattern_translation.md) | Haskell → Rust cookbook |
| [6.4_file_references.md](6_reference/6.4_file_references.md) | Key file paths |
| [7.1_testing_strategy.md](7_testing/7.1_testing_strategy.md) | gRPC testing guide |
| [7.2_validation_checklist.md](7_testing/7.2_validation_checklist.md) | Per-flow validation |
| [5.4_rollout.md](5_migration/5.4_rollout.md) | Gradual rollout procedure |

---

*Last updated: 2026-03-25*
