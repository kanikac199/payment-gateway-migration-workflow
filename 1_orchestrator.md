# Payment Gateway Migration Orchestrator

> **This is the master entry point.** Read this file first. It defines the execution
> sequence and tells you which sub-document to follow at each step.
>
> Source: `euler-api-gateway` OR `euler-api-txns` (user specifies which)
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

1. Identifies the target PG and source repo from the user's request
2. Spawns **6 subagents** sequentially:
   - **Subagent 1: PG Analysis** (explore) — deep-dive source code for field-level detail
   - **Subagent 2: Connector Scaffold** (general) — create connector struct, ConnectorCommon,
     registration, config TOMLs, default implementations for unsupported flows
   - **Subagent 3: Flow Infrastructure** (general) — create 7-layer infrastructure for any
     missing flow types (skip if all flow types already exist)
   - **Subagent 4: Flow Implementation** (general) — implement ConnectorIntegrationV2 for ALL
     flows (transformers, URL, headers, auth, error handling)
   - **Subagent 5: Testing** (general) — test each flow via grpcurl; retry loop with
     Subagent 4 on failure
   - **Subagent 6: Push & PR** (general) — revert test-only config, push branch, raise PR
     with full per-flow test evidence

The orchestrator runs a **retry loop** between Subagents 4 and 5 for each flow that fails
until HTTP 200 is received.

**Connector Credentials:** Preprod/sandbox credentials are stored at
`/home/kanikachaudhary/Kanika/creds.json`. The Testing subagent reads this file.

**For humans:** Follow the steps below sequentially, using each linked document.

---

## How to Use This Workflow

1. **Start here.** This file is the orchestrator.
2. **Identify the target PG** and which source repo it lives in.
3. **Follow the steps below sequentially.** Each step links to a detailed guide.
4. **Do not skip steps.** Each step has prerequisites from previous steps.
5. **One branch per PG.** All flows for a single PG go on one branch.

---

## Quick Path: "I need to migrate one PG"

```
2.1_strategy.md                 -->  Understand the approach
    |
    v
4.1 or 4.2 (source analysis)   -->  Deep-dive source for field-level detail
    |
    v
5.1_create_connector.md        -->  Build connector scaffold in Rust
    |
    v
5.2_new_flow_types.md          -->  Create missing flow type infra (if needed)
    |
    v
5.3_implement_flows.md         -->  Implement all flows
    |
    v
7.1_testing_strategy.md        -->  Test each flow via grpcurl
    |
    v
8_pg_migration_checklist.md    -->  Sign-off checklist
    |
    v
DONE (PR raised)
```

---

## Full Execution Sequence

### Step 1: Understand the Landscape

| Action | Document | What You Get |
|--------|----------|-------------|
| Read the migration strategy | [2.1_strategy.md](2_overview/2.1_strategy.md) | Why full-PG migration, CS-only focus |
| Understand source architectures | [2.2_euler_api_gateway_arch.md](2_overview/2.2_euler_api_gateway_arch.md) | Typeclass-driven architecture: `BasicGatewayFlow`, Servant, `Common.hs` |
| | [2.3_euler_api_txns_arch.md](2_overview/2.3_euler_api_txns_arch.md) | Convention-based architecture: `CommonGateway.hs`, transpiled PureScript |
| Understand target architecture | [2.4_connector_service_arch.md](2_overview/2.4_connector_service_arch.md) | Trait-based: `ConnectorIntegrationV2`, `ConnectorEnum`, 7-layer flows |

**Output:** You understand both source architectures and how they map to the target.

---

### Step 2: Analyze the Source PG (Subagent 1)

| Source | Document | What You Get |
|--------|----------|-------------|
| euler-api-gateway | [4.1_from_euler_api_gateway.md](4_source_analysis/4.1_from_euler_api_gateway.md) | Full flow inventory from typeclass instances, per-flow analysis |
| euler-api-txns | [4.2_from_euler_api_txns.md](4_source_analysis/4.2_from_euler_api_txns.md) | Full flow inventory from convention-based dispatchers |

**Output:** Complete per-flow analysis report with endpoints, auth, request/response types,
payment method field mappings, and SKIP/IMPLEMENT/CREATE+IMPLEMENT action classification.

---

### Step 3: Create Connector Scaffold (Subagent 2)

| Action | Document | What You Get |
|--------|----------|-------------|
| Create connector scaffold | [5.1_create_connector.md](5_migration/5.1_create_connector.md) | `ConnectorCommon`, `ConnectorEnum` registration, config TOMLs |

**Output:** Connector struct registered, building cleanly, all flows defaulted to NotImplemented.

---

### Step 4: Create Flow Infrastructure (Subagent 3)

| Action | Document | What You Get |
|--------|----------|-------------|
| Create missing flow types | [5.2_new_flow_types.md](5_migration/5.2_new_flow_types.md) | 7-layer infrastructure for any new flow types |

**Skip this step** if the analysis report shows all flow types already exist in CS.

**Output:** All flow types exist. Ready for implementation.

---

### Step 5: Implement All Flows (Subagent 4)

| Action | Document | What You Get |
|--------|----------|-------------|
| Implement all flows | [5.3_implement_flows.md](5_migration/5.3_implement_flows.md) | `ConnectorIntegrationV2` impls, transformers, status mapping |

**Reference docs to consult during implementation:**

| Need | Document |
|------|----------|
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

### Step 6: Test & Validate (Subagent 5)

| Action | Document | What You Get |
|--------|----------|-------------|
| Run per-flow testing | [7.1_testing_strategy.md](7_testing/7.1_testing_strategy.md) | grpcurl smoke test per flow, HTTP 200 required |
| Complete validation checklist | [7.2_validation_checklist.md](7_testing/7.2_validation_checklist.md) | Per-PG per-flow sign-off, rollback verification |

**On test failure:** Fix the issue (Step 5) and retest. Repeat until all flows pass.

**Output:** All flows tested (HTTP 200).

---

### Step 7: Push & PR (Subagent 6)

| Action | Document | What You Get |
|--------|----------|-------------|
| Push & raise PR | [7.1_testing_strategy.md](7_testing/7.1_testing_strategy.md) | PR with per-flow test evidence |
| Complete PG migration checklist | [8_pg_migration_checklist.md](8_pg_migration_checklist.md) | Per-PG sign-off |

**Output:** PR raised. Migration complete for this PG.

---

## Rollout (Post-PR)

After the PR is merged, follow [5.4_rollout.md](5_migration/5.4_rollout.md) for gradual
traffic shift:

```
0% (internal testing) --> shadow traffic --> 1% --> 10% --> 50% --> 100%
```

---

## Document Map

```
1_orchestrator.md  (YOU ARE HERE)
|
+-- agent_prompt.md    <-- Entry point for AI agents (6 subagents per PG)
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
