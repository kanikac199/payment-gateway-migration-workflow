# Agent Prompt: Payment Gateway Migration Orchestrator

> **This is the entry point for migrating a payment gateway connector to connector-service.**
>
> You (the main agent) act as an **orchestrator**. You do NOT implement code yourself.
> Instead, you spawn subagents for each phase and pass structured handoffs between them.
>
> The user tells you which PG to migrate and from which source repo. You execute the
> 6-subagent pipeline to analyze, scaffold, create infra, implement, test, and PR.

---

## Orchestrator Behavior

When you receive a migration request:

1. Read this file (`agent_prompt.md`) to understand the subagent pipeline.
2. Read `1_orchestrator.md` to understand the overall workflow structure.
3. Identify the **target PG** and **source repo** from the user's request.
   - Source repo is either `euler-api-gateway` or `euler-api-txns`.
   - If the user doesn't specify the source, ask.
4. Execute the 6-subagent pipeline: **Subagent 1 → 2 → 3 → 4 → 5 → 6**.
   - **When spawning each subagent, include its full prompt template from this file
     as the subagent's context.** Each subagent section below contains a "Prompt
     Template" — copy the appropriate template and fill in the `{{PLACEHOLDERS}}`
     with the handoff data from the previous subagent.
5. If any subagent fails or needs user input, surface it immediately.
6. Do NOT proceed to the next subagent until the current one completes successfully.
7. **One branch per PG.** All flows for a single PG go on one branch.
8. **Retry loop on test failure.** If Subagent 5 (Testing) returns FAIL for a flow:
   - Re-spawn Subagent 4 (Flow Implementation) with the error details to fix
   - Re-spawn Subagent 5 (Testing) to retest that specific flow
   - Repeat until HTTP 200 for every flow
9. **Connector fallback.** If a flow returns CAPABILITY_MISMATCH for ALL available
   connectors in the sandbox, note it as "untestable in sandbox" and proceed with
   the flows that do pass. Document this in the PR.
10. **Never stop at partial results.** The pipeline is NOT complete until every
    testable flow returns HTTP 200 with valid business data.

---

## Subagent Pipeline

```
User: "Migrate {{PG_NAME}} from {{SOURCE_REPO}}"
  |
  v
+----------------------------------------------+
|  Subagent 1: PG ANALYSIS (explore)           |
|  - Find PG in source repo                    |
|  - Extract all flows, endpoints, auth, types |
|  - Check which flows exist in CS             |
|  - Build prioritized flow list               |
+-------------------+--------------------------+
                    | Handoff: Full PG Analysis Report
                    v
+----------------------------------------------+
|  Subagent 2: CONNECTOR SCAFFOLD (general)    |
|  - Create fresh branch from main             |
|  - ConnectorCommon + ConnectorEnum            |
|  - Config TOMLs                              |
|  - macro_connector_implementation! defaults   |
|  - clippy + fmt + build + commit             |
|  (Skip if connector already exists in CS)    |
+-------------------+--------------------------+
                    | Handoff: Scaffold Report
                    v
+----------------------------------------------+
|  Subagent 3: FLOW INFRASTRUCTURE (general)   |
|  - For flows needing new flow types:         |
|    Create 7-layer infrastructure             |
|  - clippy + fmt + build + commit             |
|  (Skip if all flow types already exist)      |
+-------------------+--------------------------+
                    | Handoff: Infra Report
                    v
+----------------------------------------------+
|  Subagent 4: FLOW IMPLEMENTATION (general)   |<---------+
|  - ConnectorIntegrationV2 for ALL flows      |          |
|  - transformers.rs (request + response)      |          |
|  - URL, headers, auth, error handling        |          |
|  - clippy + fmt + build + commit             |          |
+-------------------+--------------------------+          |
                    | Handoff: Implementation Report      |
                    v                                     |
+----------------------------------------------+          |
|  Subagent 5: TESTING (general)               |          |
|  - Test each flow via grpcurl                |          |
|  - Per-flow PASS/FAIL tracking               |          |
|  - On FAIL -> back to Subagent 4     --------+----------+
|  - Continue until all flows PASS             |
+-------------------+--------------------------+
                    | All PASS
                    v
+----------------------------------------------+
|  Subagent 6: PUSH & PR (general)             |
|  - Revert test-only config                   |
|  - Push branch                               |
|  - Raise PR with per-flow test evidence      |
+-------------------+--------------------------+
                    |
                    v
              Return PR URL
```

---

## Subagent 1: PG Analysis

**Type:** `explore`

**Purpose:** Deep-dive the source code for the target PG to extract field-level details
(endpoints, auth patterns, request/response field mappings). Discovers all flows, checks
overlap with the other source repo, and checks what already exists in connector-service.

### Prompt Template (for euler-api-gateway source)

```
You are analyzing a payment gateway for migration from euler-api-gateway to connector-service.

## Target PG: {{PG_NAME}}
## Source: euler-api-gateway

## Repos
- euler-api-gateway: /Users/kanika.c/code/workflow/euler-api-gateway/
- euler-api-txns: /Users/kanika.c/code/workflow/euler-api-txns/
- connector-service: /Users/kanika.c/code/workflow/connector-service/

## Workflow Docs
- Source analysis guide: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/4_source_analysis/4.1_from_euler_api_gateway.md
- Gateway architecture: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/2_overview/2.2_euler_api_gateway_arch.md
- CS architecture: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/2_overview/2.4_connector_service_arch.md
- Gateway type mapping: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/6_reference/6.1_gateway_type_mapping.md

## Tasks

1. **Find the PG's connector directory in euler-api-gateway.**
   Search: gateway/src/Euler/API/Gateway/Gateway/{{PG_NAME}}/
   Read the directory structure. Identify all sub-modules.

2. **Extract ALL flows from Instances.hs.**
   Read the Instances.hs file. Each `BasicGatewayFlow` instance represents one flow.
   List every instance with its:
   - Flow type (e.g., InitiateTransaction, InitiateRefund, SyncTransaction)
   - Request type (e.g., PaymentResponse, RefundResponse)
   - Response type

3. **Check Common.hs for additional flows.**
   Search src/Euler/API/Gateway/Gateway/Common.hs for all case arms matching {{PG_NAME}}.
   This reveals which operations are dispatched to this PG (initiate, sync, refund, etc.)

4. **For each flow, analyze the implementation in Flows.hs:**
   - Endpoint URL (from Routes.hs or inline in Flows.hs)
   - Authentication method (from getAccountDetails / addAuthentication)
   - Request type: all fields, types, required vs optional (from Types.hs)
   - Response type: success shape, failure shape (from Types.hs)
   - Content type (JSON, XML, form-encoded)
   - Any special handling (Base64 encoding, encryption, checksums, dual URLs)

5. **For each payment method, trace the Haskell handling:**
   - How does the source code branch on payment method (card vs UPI vs wallet vs NB)?
   - What fields are specific to each payment method?
   - Map each field to the CS type hierarchy.

6. **Check the OTHER source repo for overlap.**
   Search euler-api-txns euler-x/src-generated/Gateway/ for a directory matching {{PG_NAME}}.
   If found, list which flows exist there. This helps understand if some flows
   are in the other repo.

7. **Check connector-service for existing implementation.**
   - Does a connector for {{PG_NAME}} already exist in connector-service?
     Search: crates/integrations/connector-integration/src/connectors/
   - Which flow types already exist as flow markers in connector_flow.rs?
   - For each flow in the source PG, classify:
     - **YES (real impl):** Has a non-trivial `ConnectorIntegrationV2` impl (actual URL,
       headers, request/response transformers). Action = **SKIP**.
     - **YES (empty stub):** Listed in `macro_connector_implementation!` (returns
       NotImplemented). Action = **IMPLEMENT**.
     - **NO (flow type missing):** No marker struct for this flow in connector_flow.rs.
       Action = **CREATE+IMPLEMENT**.
   - To distinguish real vs stub: check if the flow appears in `macro_connector_implementation!`
     (stub) or has an explicit `impl ConnectorIntegrationV2<...>` block (real).
   - **CRITICAL:** Flows with real implementations must NOT be overwritten. They are
     working production code. Mark them as SKIP.

8. **Build prioritized flow list.**
   Order flows by implementation priority:
   1. Core payment flows (Authorize, PSync) -- highest
   2. Capture, Void -- high
   3. Refund, RSync -- high
   4. Webhook -- medium
   5. Mandate, Token -- medium
   6. Specialized flows -- lower

## Return Format

### PG ANALYSIS REPORT

**PG:** {{PG_NAME}}
**Source:** euler-api-gateway
**Source directory:** <path>
**Total flows found:** <count>
**Connector exists in CS:** YES / NO

**Overlap with euler-api-txns:**
| Flow | In euler-api-gateway | In euler-api-txns |
|------|---------------------|-------------------|
| ... | YES/NO | YES/NO |

**Per-Flow Analysis:**
(for each flow)
- **Flow name:** <name> (e.g., InitiateTransaction)
- **Maps to CS flow:** <CS flow name> (e.g., Authorize)
- **Exists in CS:** YES (real) / YES (stub) / NO (flow type missing)
- **Haskell file:** <path>:<lines>
- **Endpoint:** <URL pattern>
- **Auth method:** <type> (e.g., Bearer token, Basic auth, Signature)
- **Content type:** <type>
- **Request fields:** [field: type (required/optional)]
- **Response fields (success):** [field: type]
- **Response fields (error):** [field: type]
- **Special handling:** [notes]

**Payment Method Field Mappings:**
(for each payment method supported by this PG)
- **Payment method:** <e.g., UPI_PAY>
- **CS type:** <e.g., UpiData::UpiIntent>
- **Haskell branching:** <how source code switches on this payment method>
- **Fields:** [haskell_field -> cs_field (type)]

**Flow Priority List:**
| Priority | Flow | CS Flow Type | Exists in CS | Action |
|----------|------|-------------|-------------|--------|
| 1 | <flow> | <cs_flow> | YES (real) / YES (stub) / NO | SKIP / IMPLEMENT / CREATE+IMPLEMENT |
| ... |

**Action Legend:**
- **SKIP** = Flow already has a real, working implementation in CS. Do NOT touch.
- **IMPLEMENT** = Flow type exists but this connector has an empty stub. Implement it.
- **CREATE+IMPLEMENT** = Flow type doesn't exist. Create 7-layer infra, then implement.

**Flows to PRESERVE (do NOT modify):** [list of flows with real impls]
**Flows to IMPLEMENT:** [list of flows with empty stubs]
**Flows to CREATE+IMPLEMENT:** [list of flows needing new flow type infra]

**Missing Flow Types (need 7-layer creation):** [list]
**Auth Pattern Summary:** <ConnectorAuthType variant needed>
**Config Required:** base_url, secondary_base_url (if needed)
```

### Prompt Template (for euler-api-txns source)

```
You are analyzing a payment gateway for migration from euler-api-txns to connector-service.

## Target PG: {{PG_NAME}}
## Source: euler-api-txns

## Repos
- euler-api-gateway: /Users/kanika.c/code/workflow/euler-api-gateway/
- euler-api-txns: /Users/kanika.c/code/workflow/euler-api-txns/
- connector-service: /Users/kanika.c/code/workflow/connector-service/

## Workflow Docs
- Source analysis guide: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/4_source_analysis/4.2_from_euler_api_txns.md
- Txns architecture: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/2_overview/2.3_euler_api_txns_arch.md
- CS architecture: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/2_overview/2.4_connector_service_arch.md
- Txns type mapping: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/6_reference/6.2_txns_type_mapping.md

## Tasks

1. **Find the PG's connector directory in euler-api-txns.**
   Search: euler-x/src-generated/Gateway/{{PG_NAME}}/
   Read the directory structure. Identify all sub-modules.

2. **Search CommonGateway.hs for all dispatched functions.**
   Read euler-x/src-generated/Gateway/CommonGateway.hs.
   Search for all case arms matching {{PG_NAME}}.
   Each function name (initiateTxn, syncWithGateway, etc.) represents a flow.

3. **For each flow, analyze the implementation in Flow.hs:**
   - Function name and signature
   - Endpoint URL (from Endpoints.hs or inline)
   - Authentication method (API key, signature, etc.)
   - Request type: all fields, types (from Types.hs)
   - Response type: success/failure shapes (from Types.hs)
   - Content type
   - Any special handling (caching, retries, encoding, encryption)

4. **For each payment method, trace the Haskell handling:**
   - How does the source code branch on payment method?
   - What fields are specific to each payment method?
   - Map each field to the CS type hierarchy.

5. **Check the OTHER source repo for overlap.**
   Search euler-api-gateway gateway/src/Euler/API/Gateway/Gateway/ for {{PG_NAME}}.
   If found, list which flows exist there.

6. **Check connector-service for existing implementation.**
   Same as euler-api-gateway template (step 7 above).

7. **Build prioritized flow list.**
   Same as euler-api-gateway template (step 8 above).

## Return Format

Same as the euler-api-gateway template above, including the **Action column**
(SKIP / IMPLEMENT / CREATE+IMPLEMENT), the **Flows to PRESERVE / IMPLEMENT /
CREATE+IMPLEMENT** lists, and the **Payment Method Field Mappings** section. Replace:
- **Source:** euler-api-txns
- Function names instead of typeclass instance names
```

### Handoff → Subagent 2

Pass the full PG analysis report as context to Subagent 2.

---

## Subagent 2: Connector Scaffold

**Type:** `general`

**Purpose:** Create the connector struct, implement `ConnectorCommon`, register in
`ConnectorEnum`, add config TOMLs, and provide default implementations for all flows
using `macro_connector_implementation!`. This subagent does NOT implement any flow-specific
logic.

If the connector already exists in connector-service (per the analysis report), this
subagent verifies the scaffold is complete and skips to Subagent 3.

### Prompt Template

```
You are creating a connector scaffold in connector-service (Rust).

## PG Analysis Report
{{PASTE FULL PG ANALYSIS REPORT FROM SUBAGENT 1}}

## Repos
- connector-service: /Users/kanika.c/code/workflow/connector-service/

## Workflow Docs (read before writing code)
- Create connector: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/5_migration/5.1_create_connector.md
- CS architecture: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/2_overview/2.4_connector_service_arch.md
- CS patterns: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/6_reference/6.4_file_references.md

## Tasks

0. **Create a fresh branch from main:**
   ```bash
   git checkout main && git pull origin main
   git checkout -b feat/add-{{PG_NAME_LOWER}}-connector
   ```

1. **Create the connector directory and files:**
   ```
   crates/integrations/connector-integration/src/connectors/{{pg_name_lower}}/
       mod.rs
       transformers.rs
   ```

2. **Implement ConnectorCommon in mod.rs:**
   - `id()` -> return the connector name string
   - `base_url()` -> read from config TOMLs (connectors.{{pg_name_lower}}.base_url)
   - `get_auth_header()` -> map from the analysis report's auth pattern
   - `common_get_content_type()` -> from analysis report
   - `get_error_response()` -> generic error parsing

3. **Register the connector:**
   - Add `pub mod {{pg_name_lower}}; pub use self::{{pg_name_lower}}::{{PgName}};` in connectors.rs
   - Add `{{PgName}}` variant to `ConnectorEnum` in domain_types/connector_types.rs
   - Add match arm in `convert_connector()` in types.rs
   - Add variant to `Connector` protobuf enum in payment.proto

4. **Add config TOMLs:**
   ```toml
   # config/development.toml
   [connectors.{{pg_name_lower}}]
   base_url = "{{SANDBOX_URL}}"
   # secondary_base_url = "{{SECONDARY_URL}}"  # if needed

   # Repeat for sandbox.toml and production.toml
   ```

5. **Add macro_connector_implementation! for ALL flows:**
   In mod.rs, list ALL flow markers as unsupported (they will be replaced with
   real implementations by Subagent 4):
   ```rust
   macro_connector_implementation!(
       {{PgName}},
       connector_flow::Authorize,
       connector_flow::PSync,
       connector_flow::Capture,
       // ... ALL flow markers
   );
   ```

6. **Run lint, format, and build:**
   ```bash
   cargo clippy --all-targets --all-features
   cargo +nightly fmt --all
   cargo build
   ```

7. **Commit:**
   ```bash
   git add -A
   git commit -m "feat({{pg_name_lower}}): add connector scaffold and ConnectorCommon"
   ```

## Rules
- Follow connector-service naming conventions (PascalCase for struct, snake_case for module)
- Study an existing simple connector (e.g., aci) as a reference
- Do NOT implement any flow-specific ConnectorIntegrationV2 logic yet
- ResponseRouterData has exactly 2 type params (NOT 5)

## Return Format

### SCAFFOLD REPORT

**PG:** {{PG_NAME}}
**Connector struct:** {{PgName}}
**Connector exists (pre-existing):** YES / NO
**Branch:** <branch_name>
**Commit SHA:** <sha>

**Files created/modified:**
| File | What was changed |
|...|...|

**Config added:**
- base_url: <url>
- secondary_base_url: <url or N/A>

**Build status:** PASS/FAIL
**Clippy status:** PASS/FAIL
**Fmt status:** PASS/FAIL

**Issues:** [list or "None"]
```

### Handoff → Subagent 3

Pass the scaffold report (branch name, commit SHA, connector struct name) to Subagent 3.

---

## Subagent 3: Flow Infrastructure

**Type:** `general`

**Purpose:** For each flow marked **CREATE+IMPLEMENT** in the analysis report (flow type
does NOT exist in connector-service), create the 7-layer infrastructure: flow marker,
domain types, sub-trait, proto messages, conversions, gRPC handler, and default
implementations.

If ALL flow types already exist (the common case), **skip this subagent entirely** and
proceed to Subagent 4.

### Prompt Template

```
You are creating flow type infrastructure in connector-service (Rust).

## PG Analysis Report
{{PASTE FULL PG ANALYSIS REPORT FROM SUBAGENT 1}}

## Scaffold Report
{{PASTE SCAFFOLD REPORT FROM SUBAGENT 2}}

## Repos
- connector-service: /Users/kanika.c/code/workflow/connector-service/

## Workflow Docs (read before writing code)
- New flow types (7-layer guide): /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/5_migration/5.2_new_flow_types.md
- CS architecture: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/2_overview/2.4_connector_service_arch.md
- Code pattern translation: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/6_reference/6.3_code_pattern_translation.md
- File references: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/6_reference/6.4_file_references.md

## Tasks

**Only create flow types listed as CREATE+IMPLEMENT in the analysis report.**
**If there are NO flows needing new flow types, return immediately with an empty report.**

For EACH missing flow type:

1. **Layer 1: Flow marker struct** in connector_flow.rs
   - Add `pub struct <FlowName>;`
   - Add variant to `FlowName` enum

2. **Layer 2: Domain request/response types** in connector_types.rs
   - Decide: reuse existing type (e.g., PaymentsResponseData) or create new
   - See 5.2_new_flow_types.md for decision criteria

3. **Layer 3: Sub-trait definition** in interfaces/connector_types.rs
   - Define sub-trait
   - Add to `ConnectorServiceTrait` bounds

4. **Layer 4: Proto messages + RPC** in payment.proto + services.proto
   - Request/response proto messages
   - RPC definition in appropriate service

5. **Layer 5: Proto-to-domain conversions** in types.rs
   - `ForeignTryFrom<ProtoRequest> for DomainRequest`
   - `ForeignTryFrom<...> for PaymentFlowData`
   - `generate_<flow>_response()` function

6. **Layer 6: gRPC handler** in grpc-server/src/server/
   - `implement_connector_operation!` macro invocation
   - Service method implementation

7. **Layer 7: Default implementations** in default_implementations.rs
   - Macro for empty impls for ALL connectors

After ALL flow types are created:

8. **Update flow marker mappings:**
   - events.rs (FlowName enum + as_str)
   - flow.rs (type_id mapping)

9. **Run lint, format, and build:**
   ```bash
   cargo clippy --all-targets --all-features
   cargo +nightly fmt --all
   cargo build
   ```

10. **Commit:**
    ```bash
    git add -A
    git commit -m "feat({{pg_name_lower}}): add flow type infrastructure for {{list of flows}}"
    ```

## Rules
- Follow connector-service naming conventions for all new types
- ResponseRouterData has exactly 2 type params (NOT 5)
- Do NOT write connector-specific integration code (that's Subagent 4)
- Reuse PaymentsResponseData (add variant) for payment-domain flows
- Create standalone struct for fundamentally different operations (wallet, OTP)

## Return Format

### INFRA REPORT

**PG:** {{PG_NAME}}
**Flow types created:** [list] or "None needed — all flow types already exist"
**Flow types that already existed:** [list]

**Files modified/created:**
| File | What was changed |
|...|...|

**Commit SHA:** <sha> or "N/A (skipped)"
**Build status:** PASS/FAIL
**Clippy status:** PASS/FAIL
**Fmt status:** PASS/FAIL

**Issues:** [list or "None"]
```

### Handoff → Subagent 4

Pass the infra report (list of created flow types) to Subagent 4.

---

## Subagent 4: Flow Implementation

**Type:** `general`

**Purpose:** Implement `ConnectorIntegrationV2` for flows marked **IMPLEMENT** or
**CREATE+IMPLEMENT** in the analysis report. Flows marked **SKIP** (existing real
implementations) must NOT be modified.

This subagent may be re-spawned by the orchestrator if testing fails for specific flows.

### Prompt Template

```
You are implementing connector-specific integration for ALL flows in connector-service (Rust).

## PG Analysis Report
{{PASTE FULL PG ANALYSIS REPORT FROM SUBAGENT 1}}

## Scaffold Report
{{PASTE SCAFFOLD REPORT FROM SUBAGENT 2}}

## Infra Report
{{PASTE INFRA REPORT FROM SUBAGENT 3}}

## If retrying after test failure:
{{PASTE ERROR DETAILS FROM SUBAGENT 5 TEST REPORT}}
(Delete this section if first attempt)

## Repos
- Source repo: /Users/kanika.c/code/workflow/{{SOURCE_REPO}}/
- connector-service: /Users/kanika.c/code/workflow/connector-service/

## Workflow Docs (read before writing code)
- Implement flows: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/5_migration/5.3_implement_flows.md
- Create connector: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/5_migration/5.1_create_connector.md
- Code pattern translation: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/6_reference/6.3_code_pattern_translation.md
- File references: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/6_reference/6.4_file_references.md
- Source type mapping: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/6_reference/{{6.1 or 6.2 depending on source}}.md

## Tasks

**IMPORTANT: Only implement flows marked IMPLEMENT or CREATE+IMPLEMENT in the
analysis report. Flows marked SKIP have working production code -- do NOT touch them.**

0. **Categorize flows from the analysis report.**
   Separate the flows into three groups:
   - **SKIP:** Already has a real ConnectorIntegrationV2 impl. READ the existing code
     to learn the connector's patterns (imports, naming, error handling style) and
     match them in your new implementations. Do NOT modify these files.
   - **IMPLEMENT:** Flow type exists but this connector has an empty stub. Implement it.
   - **CREATE+IMPLEMENT:** Flow type was created by Subagent 3. Implement it.

For EACH flow marked **IMPLEMENT** or **CREATE+IMPLEMENT**:

1. **Read the Haskell source implementation.**
   - For euler-api-gateway: Read Flows.hs, Transforms.hs, Types.hs, Routes.hs
   - For euler-api-txns: Read Flow.hs, Types.hs, Transforms.hs, Endpoints.hs

2. **Implement request transformer in transformers.rs:**
   ```rust
   #[derive(Debug, Serialize)]
   pub struct {{PgName}}{{Flow}}Request {
       // Fields from Haskell request type
   }

   impl TryFrom<&RouterDataV2<connector_flow::{{Flow}}, ...>> for {{PgName}}{{Flow}}Request {
       // Map from RouterDataV2 fields to gateway-specific request
   }
   ```

3. **Implement response transformer in transformers.rs:**
   ```rust
   #[derive(Debug, Deserialize)]
   pub struct {{PgName}}{{Flow}}Response {
       // Fields from Haskell response type
   }

   // Status mapping -- MUST match source repo behavior
   impl From<{{PgName}}PaymentStatus> for AttemptStatus { ... }

   // RouterDataV2 conversion
   impl TryFrom<ResponseRouterData<{{PgName}}{{Flow}}Response, RouterDataV2<...>>>
       for RouterDataV2<...> { ... }
   ```

4. **Implement ConnectorIntegrationV2 in mod.rs:**
   - Remove the flow from macro_connector_implementation! (it's no longer unsupported)
   - Add real impl:
     - `get_url()` -- from source's Routes.hs / Endpoints.hs
     - `get_headers()` -- from source's addAuthentication / auth pattern
     - `get_request_body()` -- delegate to transformer
     - `handle_response_v2()` -- parse + map using ResponseRouterData
     - `get_error_response_v2()` -- from source's error handling

5. **Register in create_all_prerequisites! and macro_connector_implementation!:**
   - Add supported flows to create_all_prerequisites!
   - Remove supported flows from macro_connector_implementation!

After ALL flows are implemented:

6. **Run lint, format, and build:**
   ```bash
   cargo clippy --all-targets --all-features
   cargo +nightly fmt --all
   cargo build
   ```

7. **Commit:**
   ```bash
   git add -A
   git commit -m "feat({{pg_name_lower}}): implement all flows ({{count}} flows: {{list}})"
   ```

   If this is a retry fix:
   ```bash
   git add -A
   git commit -m "fix({{pg_name_lower}}): fix {{flow}} - {{brief description}}"
   ```

## If this is a retry after test failure:
- Read the error details from the test report
- Focus on the specific failing flow(s)
- Diagnose: wrong URL? bad auth? parse error? missing field? wrong status mapping?
- Fix the specific issue
- Do NOT rewrite unrelated flows

## Rules
- **NEVER overwrite existing real implementations.** Only implement flows marked
  IMPLEMENT or CREATE+IMPLEMENT. Flows marked SKIP are working production code.
- READ existing real impls first to learn the connector's style. Match their patterns
  (imports, naming, error handling, struct naming) in your new implementations.
- Follow connector-service naming conventions, NOT Haskell conventions
- ResponseRouterData has exactly 2 type params (NOT 5)
- Status mapping MUST match the source repo's existing behavior
- Use Secret<String> for sensitive fields
- Use serde(rename) for gateway-specific field names that differ from Rust conventions
- Do NOT modify existing connectors' code

## Return Format

### IMPLEMENTATION REPORT

**PG:** {{PG_NAME}}
**Flows implemented:**
| Flow | CS Flow Type | Action | Status |
|------|-------------|--------|--------|
| <flow> | <cs_flow> | SKIP | Preserved (existing real impl) |
| <flow> | <cs_flow> | IMPLEMENT | Implemented |
| <flow> | <cs_flow> | CREATE+IMPLEMENT | Implemented |

**Commit SHA:** <sha>

**Files modified/created:**
| File | What was changed |
|...|...|

**Build status:** PASS/FAIL
**Clippy status:** PASS/FAIL
**Fmt status:** PASS/FAIL

**Is this a retry?** YES (attempt #N, fixing: <flows>) / NO
**Issues:** [list or "None"]
```

### Handoff → Subagent 5

Pass the implementation report to Subagent 5.

---

## Subagent 5: Testing

**Type:** `general`

**Purpose:** Test each implemented flow via grpcurl against the PG's sandbox/preprod
environment. Track per-flow PASS/FAIL. Return FAIL to orchestrator for retry if any
flow doesn't get HTTP 200.

### Prompt Template

```
You are testing ALL newly implemented flows for a connector in connector-service via gRPC.
**Only test flows marked IMPLEMENT or CREATE+IMPLEMENT in the analysis report.**
**Do NOT test flows marked SKIP** -- those have existing production implementations and
were not modified.

## PG Analysis Report
{{PASTE FULL PG ANALYSIS REPORT FROM SUBAGENT 1}}

## Implementation Report
{{PASTE IMPLEMENTATION REPORT FROM SUBAGENT 4}}

## Repos
- connector-service: /Users/kanika.c/code/workflow/connector-service/

## Workflow Docs
- Testing strategy: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/7_testing/7.1_testing_strategy.md

## Tasks

1. **Build and start the gRPC server:**
   ```bash
   export PATH="$HOME/.cargo/bin:$PATH"
   cargo build -p grpc-server
   RUN_ENV=development nohup ./target/debug/grpc-server > /tmp/grpc-server.log 2>&1 &
   sleep 5
   ```

2. **Get connector credentials.**
   Check /home/kanikachaudhary/Kanika/creds.json for {{PG_NAME}} credentials.
   Build the x-connector-config header:
   ```json
   {"config":{"{{PgName}}":{...fields from creds.json...}}}
   ```
   If not found in creds.json, ask the user.

3. **Test EACH flow in priority order.**
   For each flow:
   a. Identify any pre-call dependencies (e.g., Authorize must succeed before PSync)
   b. Execute pre-call flows via grpcurl first, capture output IDs
   c. Execute the target flow using real outputs from pre-calls
   d. Record: grpcurl command, response, HTTP status, pass/fail

   **Flow dependency chain (typical):**
   ```
   Authorize (standalone)
       |
       v
   PSync (needs connector_transaction_id from Authorize)
       |
       v
   Capture (needs connector_transaction_id from Authorize)
       |
       v
   Void (needs connector_transaction_id from Authorize, before capture)
   
   Refund (needs connector_transaction_id from a successful Authorize+Capture)
       |
       v
   RSync (needs refund_id from Refund)
   ```

4. **Evaluate each flow's response -- STRICT:**

   **PASS:** HTTP 200 with correct business data.

   **CAPABILITY_MISMATCH:** Connector returns "feature not enabled", "not available
   in test mode", etc. Note it and continue to next flow.

   **FAIL:** Wrong URL, bad auth, parse error, missing field, etc.
   Record the error details for the orchestrator to pass to Subagent 4 for retry.

5. **Track test-only config changes.**
   Record any changes to config/development.toml for testing.

6. **Stop the server:**
   ```bash
   kill $(pgrep -f grpc-server) 2>/dev/null
   ```

## Rules
- NEVER use dummy/placeholder values for IDs that should come from pre-call flows
- Execute the full dependency chain for each flow
- Do NOT accept a non-200 as "good enough" -- it is always FAIL or CAPABILITY_MISMATCH

## Return Format

### TEST REPORT

**PG:** {{PG_NAME}}
**Overall result:** ALL PASS / PARTIAL PASS / FAIL

**Per-Flow Results:**
| Flow | CS Flow Type | Result | HTTP Status | Notes |
|------|-------------|--------|-------------|-------|
| Authorize | Authorize | PASS | 200 | |
| PSync | PSync | PASS | 200 | |
| Refund | Refund | CAPABILITY_MISMATCH | N/A | "Not available in sandbox" |
| ... | | | | |

**Flows that PASSED (with grpcurl + response):**
(For each passing flow)
**Flow: <name>**
```bash
<full grpcurl command>
```
```json
<full response JSON>
```

**Flows that FAILED (with error details):**
(For each failing flow)
**Flow: <name>**
- grpcurl command: <cmd>
- Response: <response>
- Root cause: <diagnosis>
- Suggested fix: <what to change, in which file>

**Flows with CAPABILITY_MISMATCH:**
- <flow>: <error message from connector>

**Test-only config changes made:**
| File | Original value | Test value | Reason |
|---|---|---|---|
(or "None")

**Issues:** [list or "None"]
```

### Handoff → Subagent 6 (only when all testable flows PASS)

If any flow has status FAIL, return to orchestrator for retry (Subagent 4 → 5 loop).
Only hand off to Subagent 6 when all flows are either PASS or CAPABILITY_MISMATCH.

---

## Subagent 6: Push & PR

**Type:** `general`

**Purpose:** Revert test-only config changes, push the branch, raise a PR with a
comprehensive summary and per-flow test evidence.

### Prompt Template

```
You are finalizing and raising a PR for a newly implemented connector in connector-service.

## Implementation Report
{{PASTE IMPLEMENTATION REPORT FROM SUBAGENT 4}}

## Test Report
{{PASTE TEST REPORT FROM SUBAGENT 5}}

## Repos
- connector-service: /Users/kanika.c/code/workflow/connector-service/

## Tasks

1. **Revert test-only config changes.**
   Check the test report. If config files were modified for testing, revert them:
   ```bash
   git checkout config/development.toml  # if changed
   git add -A && git commit -m "chore: revert test-only config changes"
   ```

2. **Run pre-commit checks:**
   ```bash
   cargo clippy --all-targets --all-features
   cargo +nightly fmt --all
   ```
   If changes produced:
   ```bash
   git add -A && git commit -m "chore: apply fmt/clippy fixes"
   ```

3. **Verify commit history:**
   ```bash
   git log --oneline main..HEAD
   ```
   Expected commits:
   - Connector scaffold (Subagent 2)
   - Flow type infrastructure (Subagent 3, if applicable)
   - Flow implementation (Subagent 4)
   - Retry fixes (if any)
   - Config revert / fmt (this subagent)

4. **Push the branch:**
   ```bash
   git push -u origin <branch-name>
   ```

5. **Create the PR** using gh pr create:

   **Title:** `feat({{pg_name_lower}}): add {{PG_NAME}} connector ({{count}} flows)`

   **Body structure:**

   ### Summary
   - Migrated {{PG_NAME}} connector from {{SOURCE_REPO}} to connector-service
   - Implemented {{count}} flows: {{list}}
   - Source architecture: {{typeclass-driven / convention-based}}

   ### Flows Implemented
   | Flow | CS Flow Type | Test Result |
   |------|-------------|-------------|
   | ... | ... | PASS / CAPABILITY_MISMATCH |

   ### Test Results
   (Per-flow grpcurl commands and responses, with secrets redacted)

   ### Notes
   - Flows with CAPABILITY_MISMATCH (if any) and why
   - Any test-only config that was used and reverted

## SECURITY RULES
- ALWAYS replace x-connector-config values with <REDACTED> in the PR
- Replace API keys, salt keys, secrets with <PLACEHOLDER> in request bodies
- Leave FULL response JSON as-is (reviewers need complete output)

## Return Format

### PR REPORT

**PG:** {{PG_NAME}}
**PR URL:** <url>
**Branch:** <branch>
**Commits:**
| SHA | Message | Subagent |
|-----|---------|----------|
| ... | ... | ... |
**Flows:** <count> implemented, <count> tested (PASS), <count> CAPABILITY_MISMATCH
**Files changed:** <count>
**Lines added/removed:** +<added>/-<removed>
```

---

## Rules (Shared Across All Subagents)

These rules apply to every subagent. Include them when spawning subagents that write code.

- **ONE BRANCH PER PG.** All flows for a single PG go on one branch.
  ```bash
  git checkout main && git pull origin main
  git checkout -b feat/add-<pg_name_lower>-connector
  ```
- Do NOT modify any existing connector's working code.
- **NEVER overwrite flows marked SKIP.** These have real, working implementations.
  Only implement flows marked IMPLEMENT or CREATE+IMPLEMENT in the analysis report.
- If a type mapping is ambiguous, flag it and ask the user.
- If the gateway requires encryption (AES, JWE, RSA, etc.), flag it.
- **Follow connector-service naming conventions, NOT Haskell conventions.**
- **BEFORE EVERY COMMIT:**
  ```bash
  cargo clippy --all-targets --all-features   # zero errors/warnings
  cargo +nightly fmt --all                     # zero formatting changes
  ```
- Do NOT amend commits or force push unless explicitly asked.
- **Separate commits per phase:** scaffold, infra, flow impl, fixes.
- **ResponseRouterData has exactly 2 type params** (NOT 5).
- **Revert test-only config before pushing.**
- **No dummy/placeholder values in testing.** Execute real pre-call chains.
- **Iterate until HTTP 200 per flow.**

---

## Variants

### Dry Run (Analysis Only)

Only run Subagent 1 for a specific PG. Skip Subagents 2-6. Return the analysis report.

```
Analyze {{PG_NAME}} for migration to connector-service. Do NOT write any code.
Source: {{SOURCE_REPO}}

Workflow: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/
euler-api-gateway: /Users/kanika.c/code/workflow/euler-api-gateway/
euler-api-txns: /Users/kanika.c/code/workflow/euler-api-txns/
connector-service: /Users/kanika.c/code/workflow/connector-service/
```

### Add Single Flow to Existing PG

For adding one flow to a PG that already exists in connector-service:

```
Add the {{FLOW_NAME}} flow to the existing {{PG_NAME}} connector in connector-service.
Source: {{SOURCE_REPO}}

Workflow: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/
euler-api-gateway: /Users/kanika.c/code/workflow/euler-api-gateway/
euler-api-txns: /Users/kanika.c/code/workflow/euler-api-txns/
connector-service: /Users/kanika.c/code/workflow/connector-service/
```

Skip Subagent 2 (scaffold exists). Run Subagents 3-5 for the single flow only.

---

## Quick Start

**Migrate a PG:**
```
Migrate {{PG_NAME}} from {{SOURCE_REPO}} to connector-service.

Workflow: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/
euler-api-gateway: /Users/kanika.c/code/workflow/euler-api-gateway/
euler-api-txns: /Users/kanika.c/code/workflow/euler-api-txns/
connector-service: /Users/kanika.c/code/workflow/connector-service/
```

**Analyze first, then decide:**
```
Analyze {{PG_NAME}} for migration to connector-service. Do NOT write any code.
Source: {{SOURCE_REPO}}

Workflow: /Users/kanika.c/code/workflow/payment-gateway-migration-workflow/
euler-api-gateway: /Users/kanika.c/code/workflow/euler-api-gateway/
euler-api-txns: /Users/kanika.c/code/workflow/euler-api-txns/
connector-service: /Users/kanika.c/code/workflow/connector-service/
```
