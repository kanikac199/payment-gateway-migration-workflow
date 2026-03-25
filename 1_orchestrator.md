# Payment Gateway Migration Orchestrator

> **This is the master entry point.** Read this file first. It defines the execution
> sequence and tells you which sub-document to follow at each step.
>
> Source (from migration plan): `euler-api-gateway` OR `euler-api-txns` (per PG)
> Target: `connector-service` (Rust)
>
> Default paths:
> - euler-api-gateway: `/Users/kanika.c/code/workflow/euler-api-gateway/`
> - euler-api-txns: `/Users/kanika.c/code/workflow/euler-api-txns/`
> - connector-service: `/Users/kanika.c/code/workflow/connector-service/`

---

## How to Trigger This Workflow

**For AI agents:** Paste one of the entry prompts from [agent_prompt.md](agent_prompt.md) into
a new session. The agent acts as an **orchestrator** that:

1. Reads `migration_plan.md` for the full PG landscape (15 PGs, 66 payment method combos)
2. Runs **Phase 0** (one-time) to create global infrastructure prerequisites
3. Sequentially processes **all 15 PGs** by spawning 5 subagents per PG:
   - **Subagent 1: PG Analysis** (explore) — deep-dive source code using migration plan
     as starting point (payment methods, source location already known)
   - **Subagent 2: Connector Scaffold** (general) — create connector struct, ConnectorCommon,
     registration, config TOMLs, default implementations for unsupported flows
   - **Subagent 3: Flow Implementation** (general) — implement ConnectorIntegrationV2 for ALL
     flows (transformers, URL, headers, auth, error handling)
   - **Subagent 4: Testing** (general) — test each flow via grpcurl; retry loop with
     Subagent 3 on failure
   - **Subagent 5: Push & PR** (general) — revert test-only config, push branch, raise PR
     with full per-flow test evidence

The orchestrator runs a **retry loop** between Subagents 3 and 4 for each flow that fails
until HTTP 200 is received.

**Execution model:** All 15 PGs are processed in a **single batch, sequentially**. PG #N
must be fully complete (all subagents pass, PR raised) before PG #N+1 starts.

**Connector Credentials:** Preprod/sandbox credentials are stored at
`/home/kanikachaudhary/Kanika/creds.json`. The Testing subagent reads this file.

**For humans:** Follow the steps below sequentially, using each linked document.

---

## How to Use This Workflow

1. **Start here.** This file is the orchestrator.
2. **Read the migration plan.** `migration_plan.md` is the source of truth for WHAT to
   migrate — all 15 PGs, their payment methods, source locations, and priority order.
3. **Complete Phase 0 first.** Global infrastructure prerequisites (Section 3 of
   migration_plan.md) must be done before any PG work.
4. **Follow the sequential PG loop.** Process one PG at a time, in the order specified
   in Section 4 of migration_plan.md (Tier 1 → Tier 4).
5. **Do not skip steps.** Each step has prerequisites from previous steps.
6. **One branch per PG.** All flows for a single PG go on one branch.

---

## Quick Path: "I need to migrate all 15 PGs"

```
migration_plan.md               -->  Read what to migrate, in what order
        |
        v
5.2_new_flow_types.md           -->  Phase 0: Create global infra
        |                            (DirectDebit, LinkWallet, DelinkWallet, UpiInApp)
        v
For each PG (1→15, sequential, Tier 1 → Tier 4):
        |
  4.1 or 4.2 (source analysis)  -->  Deep-dive source for field-level detail
        |
        v
  5.1_create_connector.md       -->  Build connector scaffold in Rust
        |
        v
  5.3_implement_flows.md        -->  Implement all flows
        |
        v
  7.1_testing_strategy.md       -->  Test each flow via grpcurl
        |
        v
  8_pg_migration_checklist.md   -->  Sign-off checklist
        |
        v
  Next PG (or DONE)
```

---

## Full Execution Sequence

### Step 0: Read the Migration Plan

| Action | Document | What You Get |
|--------|----------|-------------|
| Read the full migration plan | [migration_plan.md](migration_plan.md) | 15 PGs, 66 payment method combos, 4 tiers, source locations, dependencies, effort estimates |

**Output:** You know exactly WHAT to migrate, in WHAT order, from WHERE.

---

### Step 1: Understand the Landscape

| Action | Document | What You Get |
|--------|----------|-------------|
| Read the migration strategy | [2.1_strategy.md](2_overview/2.1_strategy.md) | Why full-PG migration, CS-only focus, batch economics |
| Understand source architectures | [2.2_euler_api_gateway_arch.md](2_overview/2.2_euler_api_gateway_arch.md) | Typeclass-driven architecture: `BasicGatewayFlow`, Servant, `Common.hs` |
| | [2.3_euler_api_txns_arch.md](2_overview/2.3_euler_api_txns_arch.md) | Convention-based architecture: `CommonGateway.hs`, transpiled PureScript |
| Understand target architecture | [2.4_connector_service_arch.md](2_overview/2.4_connector_service_arch.md) | Trait-based: `ConnectorIntegrationV2`, `ConnectorEnum`, 7-layer flows |

**Output:** You understand both source architectures and how they map to the target.

---

### Step 2: Phase 0 — Global Infrastructure Prerequisites

| Action | Document | What You Get |
|--------|----------|-------------|
| Review what's needed | [migration_plan.md Section 3](migration_plan.md) | 3 flow types + 1 UPI variant + 1 branch merge |
| Create missing flow types | [5.2_new_flow_types.md](5_migration/5.2_new_flow_types.md) | 7-layer infrastructure for DirectDebit, LinkWallet, DelinkWallet |
| Create UpiInApp variant | [5.2_new_flow_types.md](5_migration/5.2_new_flow_types.md) | New payment method variant in payment_method_data.rs + proto |

**Output:** All global infrastructure is in place. Ready for per-PG work.

> **Do NOT start any PG migration until Phase 0 is complete.**

---

### Step 3–7: Per-PG Migration (Sequential Loop)

For each PG in migration_plan.md Section 4, in order (1. RAZORPAY → 15. CASH):

#### Step 3: Analyze the Source PG

| Source | Document | What You Get |
|--------|----------|-------------|
| euler-api-gateway | [4.1_from_euler_api_gateway.md](4_source_analysis/4.1_from_euler_api_gateway.md) | Full flow inventory from typeclass instances, per-flow analysis |
| euler-api-txns | [4.2_from_euler_api_txns.md](4_source_analysis/4.2_from_euler_api_txns.md) | Full flow inventory from convention-based dispatchers |

Use the migration plan section for this PG as your starting point — it already identifies
payment methods, source repo, dependencies, and tier.

**Output:** Complete per-flow analysis report with endpoints, auth, request/response types,
payment method field mappings.

---

#### Step 4: Execute the Migration

| Action | Document | What You Get |
|--------|----------|-------------|
| **4a.** Create connector scaffold | [5.1_create_connector.md](5_migration/5.1_create_connector.md) | `ConnectorCommon`, `ConnectorEnum` registration, config TOMLs |
| **4b.** Implement all flows | [5.3_implement_flows.md](5_migration/5.3_implement_flows.md) | `ConnectorIntegrationV2` impls, transformers, status mapping |

**Reference docs to consult during implementation:**

| Need | Document |
|------|----------|
| Payment method mapping rules | [migration_plan.md Section 2](migration_plan.md) |
| Per-method patterns & code examples | [migration_plan.md Section 5](migration_plan.md) |
| euler-api-gateway type mapping | [6.1_gateway_type_mapping.md](6_reference/6.1_gateway_type_mapping.md) |
| euler-api-txns type mapping | [6.2_txns_type_mapping.md](6_reference/6.2_txns_type_mapping.md) |
| Haskell-to-Rust patterns | [6.3_code_pattern_translation.md](6_reference/6.3_code_pattern_translation.md) |
| File paths in all repos | [6.4_file_references.md](6_reference/6.4_file_references.md) |

**Output:** All flows implemented, building cleanly.

> **MANDATORY PRE-COMMIT CHECK:** Before every commit, run:
> ```bash
> cargo clippy --all-targets --all-features   # zero errors/warnings
> cargo +nightly fmt --all                     # zero formatting changes
> ```

---

#### Step 5: Test & Validate

| Action | Document | What You Get |
|--------|----------|-------------|
| Run per-flow testing | [7.1_testing_strategy.md](7_testing/7.1_testing_strategy.md) | grpcurl smoke test per flow, HTTP 200 required |
| Complete validation checklist | [7.2_validation_checklist.md](7_testing/7.2_validation_checklist.md) | Per-PG per-flow sign-off, rollback verification |

**On test failure:** Fix the issue (Step 4b) and retest. Repeat until all flows pass.

**Output:** All flows tested (HTTP 200).

---

#### Step 6: Push & PR

| Action | Document | What You Get |
|--------|----------|-------------|
| Push & raise PR | [7.1_testing_strategy.md](7_testing/7.1_testing_strategy.md) | PR with per-flow test evidence |
| Complete PG migration checklist | [8_pg_migration_checklist.md](8_pg_migration_checklist.md) | Per-PG sign-off |

**Output:** PR raised for this PG. Move to next PG.

---

#### Step 7: Next PG

Return to Step 3 for the next PG in the migration plan. Continue until all 15 PGs are done.

---

## PG Execution Order

From `migration_plan.md` Section 4:

| # | PG | Tier | Action | Effort |
|---|---|---|---|---|
| 1 | RAZORPAY | 1 | Expand existing | Low |
| 2 | PAYU | 1 | Expand existing | Medium |
| 3 | PHONEPE | 1 | Expand existing | High |
| 4 | GOCASHFREE | 1 | Expand existing | Medium |
| 5 | EASEBUZZ | 2 | New connector | High |
| 6 | BILLDESK | 2 | New connector | High |
| 7 | PINELABS | 2 | New connector | Medium |
| 8 | AMAZONPAY | 2 | New connector | High |
| 9 | LAZYPAY | 2 | New connector | Medium |
| 10 | PINELABS_ONLINE | 3 | New from gateway | High |
| 11 | KOTAK_BIZ | 3 | New from gateway | Low |
| 12 | YES_BIZ | 3 | New from gateway | Low-Medium |
| 13 | SODEXO | 3 | New from gateway | Low |
| 14 | CRED | 4 | Special (DIP) | Medium |
| 15 | CASH | 4 | Part of PayU | Trivial |

---

## Rollout (Post-PR)

After each PR is merged, follow [5.4_rollout.md](5_migration/5.4_rollout.md) for gradual
traffic shift:

```
0% (internal testing) --> shadow traffic --> 1% --> 10% --> 50% --> 100%
```

---

## Document Map

```
1_orchestrator.md  (YOU ARE HERE)
|
+-- migration_plan.md  <-- READ THIS FIRST (15 PGs, 66 payment methods, priority order)
|
+-- agent_prompt.md    <-- Entry point for AI agents (Phase 0 + 5 subagents per PG)
|
+-- 2_overview/
|   +-- 2.1_strategy.md
|   +-- 2.2_euler_api_gateway_arch.md
|   +-- 2.3_euler_api_txns_arch.md
|   +-- 2.4_connector_service_arch.md
|
+-- 3_planning/
|   +-- 3.1_pg_inventory.md
|   +-- 3.2_pre_migration_checklist.md
|   +-- 3.3_decision_trees.md
|
+-- 4_source_analysis/
|   +-- 4.1_from_euler_api_gateway.md
|   +-- 4.2_from_euler_api_txns.md
|
+-- 5_migration/
|   +-- 5.1_create_connector.md
|   +-- 5.2_new_flow_types.md
|   +-- 5.3_implement_flows.md
|   +-- 5.4_rollout.md
|
+-- 6_reference/
|   +-- 6.1_gateway_type_mapping.md
|   +-- 6.2_txns_type_mapping.md
|   +-- 6.3_code_pattern_translation.md
|   +-- 6.4_file_references.md
|
+-- 7_testing/
|   +-- 7.1_testing_strategy.md
|   +-- 7.2_validation_checklist.md
|
+-- 8_pg_migration_checklist.md
```

---

*Last updated: 2026-03-25*
