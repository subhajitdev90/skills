---
name: generate-integration-standards
description: 'Generate Azure Logic App (Standard) workflow JSON for ESB integrations from HLD documents or Azure DevOps Wiki content. Scaffolds inbound (Service Bus trigger) or outbound (HTTP trigger) workflows with Try-Catch-Finally error handling, XSLT transforms, structured logging, Service Bus message lifecycle, parameters, connections, deployment Bicep, APIM, and unit tests. WHEN: create workflow, new Logic App workflow, add workflow, scaffold workflow, generate workflow JSON, new inbound workflow, new outbound workflow, add ESB integration, generate from HLD, generate from wiki, scaffold integration.'
argument-hint: 'Provide an HLD document, Azure DevOps Wiki link, or describe the entity/direction/business logic'
---

# Generate Logic App Workflow — Orchestrator

End-to-end scaffold for Azure Logic App (Standard) stateful workflows in an enterprise ESB. Integration-agnostic accelerator — derives Logic App name, folder structure, target system, and artifact set from workspace context and design inputs.

## Reference Modules

> ⚠️ **MANDATORY EXECUTION RULE**: You MUST use `read_file` to load each reference module **before** executing the phase that depends on it. Do NOT rely on training knowledge or summaries — the file content is the authoritative source. If a `read_file` call fails, halt and report the error before continuing.

All reference files are located under `.github/skills/generate-integration-standards/references/` relative to the workspace root (`c:\Users\SubhajitRoy\Zeeman\agent-testing`).

| Module | Absolute Path | Required Before |
|---|---|---|
| [Project Scaffold Reference](./references/scaffold/project-scaffold-reference.md) | `.github/skills/generate-integration-standards/references/scaffold/project-scaffold-reference.md` | Phase -1 |
| [Pipeline Reference](./references/pipelines/pipeline-reference.md) | `.github/skills/generate-integration-standards\references\pipelines\pipeline-reference.md` | Phase 6 |
| [Design Diagram Reference](./references/designs/design-diagram-reference.md) | `.github/skills/generate-integration-standards\references\designs\design-diagram-reference.md` | Phase 0 |
| [Inbound Template](./references/patterns/inbound-template.md) | `.github/skills/generate-integration-standards\references\patterns\inbound-template.md` | Phase 3 Step 3.2 (inbound) |
| [Outbound Template](./references/patterns/outbound-template.md) | `.github/skills/generate-integration-standards\references\patterns\outbound-template.md` | Phase 3 Step 3.2 (outbound) |
| [Error Handling Reference](./references/patterns/error-handling-reference.md) | `.github/skills/generate-integration-standards\references\patterns\error-handling-reference.md` | Phase 3 Step 3.2 |
| [Connections Reference](./references/configuration/connections-reference.md) | `.github/skills/generate-integration-standards\references\configuration\connections-reference.md` | Phase 3 Step 3.4 |
| [Deployment Reference](./references/deployment/deployment-reference.md) | `.github/skills/generate-integration-standards\references\deployment\deployment-reference.md` | Phase 4 |
| [APIM Reference](./references/deployment/apim-reference.md) | `.github/skills/generate-integration-standards\references\deployment\apim-reference.md` | Phase 4 Step 4.3 |
| [Naming Conventions](./references/naming/naming-conventions.md) | `.github/skills/generate-integration-standards\references\naming\naming-conventions.md` | Phase 3 Step 3.1 |
| [Unit Test Reference](./references/unittest/unit-test-reference.md) | `.github/skills/generate-integration-standards\references\unittest\unit-test-reference.md` | Phase 3 Step 3.6 |
| [XSLT Transform Reference](./references/xslttransform/xslt-transform-reference.md) | `.github/skills/generate-integration-standards\references\xslttransform\xslt-transform-reference.md` | Phase 3 Step 3.5 |
---

## Phase -1 — Project Initialization (New Integration Only)

> 📂 **LOAD BEFORE THIS PHASE**: `read_file` → `.github/skills/generate-integration-standards/references/scaffold/project-scaffold-reference.md`

Run this phase **only when the integration repository does not yet exist**. If `LogicApps/` and `deployment/` already exist, skip to Phase 0.

> **Full templates and folder structure → [Project Scaffold Reference](./references/scaffold/project-scaffold-reference.md)**

### Step -1.1 — Determine if Project Exists

```
IF LogicApps/ folder exists AND deployment/ folder exists → skip to Phase 0
ELSE → this is a new integration; run all steps below
```

### Step -1.2 — Gather Integration Name

Ask if not yet established in the conversation:

> **"What is the integration name?"** (e.g., `voyado`, `commercetools`, `sap`)

Derive all names from this single value using [Naming Conventions — §12](./references/naming/naming-conventions.md).

### Step -1.3 — Scaffold Folder Structure

Create the full directory tree from [Project Scaffold Reference — §1](./references/scaffold/project-scaffold-reference.md). Validate folders and placeholder files in this order if not present add the file and content, if present skip and do not overwrite:

1. `LogicApps/logic-zm-esb-{integration}/` — Logic App project root
2. `LogicApps/logic-zm-esb-{integration}/Artifacts/Maps/` — XSLT maps folder
3. `LogicApps/logic-zm-esb-{integration}/workflow-designtime/`
4. `LogicAPP.UnitTest/` — unit test project root
5. `deployment/{integration}/logicApp/` — IaC for this integration
6. `deployment/common/serviceBus/`
7. `deployment/common/storage/`
8. `pipelines/steps/`

### Step -1.4 — Create Configuration Files

Create these files from their templates in [Project Scaffold Reference](./references/scaffold/project-scaffold-reference.md):

| File | Section |
|---|---|
| `deployment/bicepconfig.json` | §2 |
| `deployment/environment.bicep` | §3 |
| `deployment/{integration}/logicApp/workflows.json` | §4 — always `{}` |
| `LogicApps/logic-zm-esb-{integration}/host.json` | §5 |
| `LogicApps/logic-zm-esb-{integration}/workflow-designtime/host.json` | §6 |
| `LogicApps/logic-zm-esb-{integration}/workflow-designtime/local.settings.json` | §7 |
| `LogicApps/logic-zm-esb-{integration}/.funcignore` | §8 |
| `LogicApps/logic-zm-esb-{integration}-ws.code-workspace` | §9 |
| `LogicAPP.UnitTest/ESB.{INTEGRATION}.LogicAPP.UnitTest.csproj` | §10 |
| `.gitignore` | §11 |

### Step -1.5 — Create `local.settings.json`

Create `LogicApps/logic-zm-esb-{integration}/local.settings.json` from the template in [Connections Reference — `local.settings.json`](./references/configuration/connections-reference.md). Fill in TST resource names using [Naming Conventions — §11](./references/naming/naming-conventions.md).

> ⚠️ `local.settings.json` is git-ignored — it contains real endpoints that must not be committed.

### Step -1.6 — Proceed to Phase 0

Once all files are created, continue to Phase 0 for the HLD diagram.

---

## Phase 0 — Design Diagram

> 📂 **LOAD BEFORE THIS PHASE**: `read_file` → `.github/skills/generate-integration-standards/references/designs/design-diagram-reference.md`

Generate or update a component-based high-level design diagram before scaffolding any code artifacts.

> **Full layout rules, component catalog, and generation workflow → [Design Diagram Reference](./references/designs/design-diagram-reference.md)**

### Step 0.1 — Ensure `designs/` Folder

```
IF designs/ folder does NOT exist at workspace root → create it
```

### Step 0.2 — Acquire Design Source

```
IF wiki URL already available in chat session → reuse it (do NOT re-ask)
ELSE → ask: "Provide the Azure DevOps Wiki page URL for the technical design"
```

Fetch content via ADO MCP:

```
Tool: mcp_ado_wiki_get_page_content  (search tool first)
Params: { "wikiUrl": "<url>" }
```

On failure: offer to paste content manually, then continue.

### Step 0.3 — Check for Existing Diagram

```
IF designs/{integration}01.drawio exists → redesign (overwrite with fresh layout from wiki)
ELSE → create new diagram
```

### Step 0.4 — Generate Diagram via draw.io MCP

Follow **[Design Diagram Reference — §5](./references/designs/design-diagram-reference.md)** generation workflow:

1. If a reference `.drawio` exists in `designs/`, read it to extract style patterns
2. Extract all components from wiki content per **§2.2**
3. Search shapes via `mcp_drawio-mcp_search_shapes` for any non-standard components
4. Build full `<mxfile>` XML applying all layout rules (**§3**) and component catalog (**§4**)
5. **Critical layout constraints:**
   - Logic App box width ≥ **750px** — wider if >3 internal components
   - Component spacing ≥ **200px** center-to-center horizontally
   - No two edges share the same routing path (offset by ≥30px)
   - Edge labels must not overlap any component
   - External systems placed in the Web zone (right of divider)
6. Render via `mcp_drawio-mcp_create_diagram` with `{ xml: "<full-xml>" }`
7. Save to `designs/{integration}01.drawio`

### Step 0.5 — Proceed to Phase 1

After diagram is saved, continue to Phase 1 for workflow code generation.

---

## Phase 1 — Input Acquisition

### Step 1.1 — Request Design Input

Ask for a design source in priority order:

1. **Primary:** HLD document (file upload, paste, or path)
2. **Fallback:** Azure DevOps Wiki page link or pasted content
3. **Last resort:** Proceed to Phase 2 interactive gathering

### Step 1.2 — Input Source Resolution

```
IF document/content provided  → parse directly (Step 1.3)
ELSE IF wiki URL provided      → fetch via ADO MCP (Step 1.2a)
ELSE                           → skip to Phase 2
```

**Step 1.2a — ADO Wiki MCP Fetch**

Tool: `mcp_ado_wiki_get_page_content` (search before calling).
Single call only. On failure: tell the user and offer to paste content, or fall back to Phase 2.

### Step 1.3 — Design Interpretation

Extract from the HLD/wiki and map to artifact targets:

| Extract | Maps To |
|---|---|
| Integration pattern (pub-sub, batch, request-response) | Direction (in / out) |
| Logic App name (`logic-{abbr}-esb-{integration}`) | LogicApp folder |
| Workflow name (`wf-in-{entity}-{integration}-001`) | Workflow folder |
| External API / SOAP / HTTP dependencies | Connections + APIM |
| Transformations / data maps | XSLT map name |
| Service Bus topics & subscriptions | Deployment Bicep |
| API operations (method + path) | APIM Bicep |

Flag and ask before proceeding on anything unclear.

---

## Phase 2 — Requirements Confirmation

**Skip if Phase 1 captured everything.** Only use when critical items are missing.

**Auto-apply these defaults without asking:**

| Item | Default |
|---|---|
| Service Bus topic | `sbt-{entitylowercase}` |
| Service Bus subscription | `sbts-{integration}-{entitylowercase}` |
| XSLT map | `ZM{Entity}.xslt` (unless HLD says no transform) |
| Connections | Reuse existing |
| Sequence number | `001` |

Ask only for items that cannot be derived: direction, entity name, target system API details.

### APIM Check

When the integration involves any API endpoint, ask:

> **"Does this integration require an APIM deployment?"**
> - **Yes** → Ask: **"Inbound or Outbound?"**
> - **No / Already deployed** → Skip Phase 4 Step 4.3

Record: `apimNeeded` (bool), `apimApiType` (`inbound`/`outbound`), `apimTargetSystem` (string).

Then follow **[APIM Reference — Section 2](./references/deployment/apim-reference.md)** for API spec auto-discovery (Postman / OpenAPI scan).

---

## Phase 3 — Artifact Generation

> 📂 **LOAD BEFORE STEP 3.1**: `read_file` → `.github/skills/generate-integration-standards/references/naming/naming-conventions.md`
> 📂 **LOAD BEFORE STEP 3.2**: `read_file` → `.github/skills/generate-integration-standards/references/patterns/inbound-template.md` (inbound) or `.github/skills/generate-integration-standards/references/patterns/outbound-template.md` (outbound)
> 📂 **LOAD BEFORE STEP 3.2**: `read_file` → `.github/skills/generate-integration-standards/references/patterns/error-handling-reference.md`
> 📂 **LOAD BEFORE STEP 3.4**: `read_file` → `.github/skills/generate-integration-standards/references/configuration/connections-reference.md`
> 📂 **LOAD BEFORE STEP 3.5**: `read_file` → `.github/skills/generate-integration-standards/references/xslttransform/xslt-transform-reference.md`
> 📂 **LOAD BEFORE STEP 3.6**: `read_file` → `.github/skills/generate-integration-standards/references/unittest/unit-test-reference.md`
>
> Do NOT generate any artifact before its reference file has been read.

### Step 3.1 — Workflow Folder

Scan for `LogicApps/*/host.json` to locate the Logic App root. Create the workflow subfolder.

> Naming pattern and rules → **[Naming Conventions — Section 1](./references/naming/naming-conventions.md)**

### Step 3.2 — Generate `workflow.json`

Select template by direction:

- **Inbound** → **[Inbound Template](./references/patterns/inbound-template.md)**
- **Outbound** → **[Outbound Template](./references/patterns/outbound-template.md)**

Apply all cross-cutting rules from **[Error Handling Reference](./references/patterns/error-handling-reference.md)**:
- Try-Catch-Finally scope topology with correct `runAfter` statuses
- `TerminateResult` and `BusinessKeys` mandatory variables
- Finally_Scope dual logging (blob + SB queue `sbq-logmessages`)
- Service Bus message lifecycle: defer → process → get-deferred → complete / dead-letter (inbound)
- Sequential Foreach: `concurrency.repetitions: 1`

Apply action and parameter naming from **[Naming Conventions — Sections 3–4](./references/naming/naming-conventions.md)**.

### Step 3.3 — Register Parameters (Safe Merge)

Read `parameters.json` first. **Only ADD new keys. Never overwrite or remove existing entries.**

Add per entity:

```json
"{Entity}TopicName":      { "type": "String", "value": "sbt-{entitylowercase}" },
"{Entity}SubscriberName": { "type": "String", "value": "sbts-{integration}-{entitylowercase}" },
"{Entity}TagsForLogging": {
    "type": "String",
    "value": "[{\"priority\":\"medium\"},{\"dataType\":\"{Entity}\"},{\"source\":\"{Source}\"},{\"target\":\"{Target}\"}]"
}
```

- Inbound: `source` = "ESB", `target` = "{Integration}"
- Outbound: `source` = "{Integration}", `target` = "ESB"
- Add `"{Entity}ContainerName"` if blob storage is used.
- Skip any key that already exists — inform the user.

### Step 3.4 — Update Connections (Confirmation Required)

Read `connections.json` first. List existing connections — they are reusable.

- All needed connections exist → no changes
- New connection required → show proposed entry, get user confirmation, then add

> Schema and connection types → **[Connections Reference](./references/configuration/connections-reference.md)**

### Step 3.5 — Create XSLT Map (Collision-Safe)


> **Full generation rules, JSON array traversal, and validation procedure → [XSLT Transform Reference](./references/xslttransform/xslt-transform-reference.md)**

**The mapping definition must be acquired before any XSLT is written or modified.**

Execution flow:

```
1. Acquire mapping definition (table, wiki, or HLD section)
   IF not available → halt and ask before continuing
2. Acquire sample input JSON for the entity
   IF not available → ask; proceed without only if explicitly waived
3. Check collision:
   IF ZM{Entity}.xslt exists → ask: overwrite or create ZM{Entity}-2.xslt?
   IF does not exist         → create new file
4. Generate XSLT from mapping definition
   Apply skeleton, variable extraction, and array traversal rules
   → XSLT Transform Reference §2
5. Validate every target field against sample input
   → XSLT Transform Reference §3
   All fields must pass before continuing
6. Reference in workflow.json via "type": "Xslt", "kind": "DataMapper"
```

> Naming rule → **[Naming Conventions — Section 7](./references/naming/naming-conventions.md)**

### Step 3.6 — Unit Tests

> Full template, test method inventory, and safe-merge rules → **[Unit Test Reference](./references/unittest/unit-test-reference.md)**

---

## Phase 4 — Deployment Updates

> 📂 **LOAD BEFORE THIS PHASE**: `read_file` → `.github/skills/generate-integration-standards/references/deployment/deployment-reference.md`
> 📂 **LOAD BEFORE STEP 4.3** (APIM only): `read_file` → `.github/skills/generate-integration-standards/references/deployment/apim-reference.md`

> Infrastructure Bicep patterns → **[Deployment Reference](./references/deployment/deployment-reference.md)**

### Step 4.1 — Service Bus Topics & Subscriptions

If new topic/subscription is needed, add an entry to the `topicSubscriptions` array in `deployment/common/serviceBus/topicSubscription.bicep`:

- Array field names: `topicName`, `subscriptionName`, `maxDeliveryCount`, `sqlFilter`
- SQL filter uses `\'` backslash-quote escaping and `{0}` placeholder for the subscription name
- `lockDuration`: `'PT1M'`, `maxDeliveryCount`: 2, `defaultMessageTimeToLive`: `P14D`
- `deadLetteringOnMessageExpiration`: true, `deadLetteringOnFilterEvaluationExceptions`: true

> **Full pattern → [Deployment Reference — Service Bus Topics & Subscriptions](./references/deployment/deployment-reference.md)**

### Step 4.2 — Storage Container Role Assignments

If new blob container is needed, add to the storage role assignment Bicep.
Role: `Storage Blob Data Contributor` to the Logic App managed identity.

### Step 4.3 — APIM (if `apimNeeded = true`)

> **Full scaffold framework → [APIM Reference](./references/deployment/apim-reference.md)**

Execution flow:

```
1. Confirm API type (inbound / outbound)          → APIM Reference § 1
2. Auto-discover API spec (Postman / OpenAPI)     → APIM Reference § 2
3. Confirm operation list with user               → APIM Reference § 3
4. Check if {system}-api/ folder exists           → APIM Reference § 4
5. Scaffold new folder if absent (9 files)        → APIM Reference § 5–7
6. Add missing operations only (no overwrites)    → APIM Reference § 7
7. Generate policy for detected auth scheme       → APIM Reference § 8
8. Inbound API specifics (no backends, parameterized serviceUrl) → APIM Reference § 9
```

---

## Phase 5 — Validation Checklist

Run all checks before declaring the workflow complete. Flag any failures to the user.

### Workflow Structure
- [ ] Folder: `wf-{in|out}-{entity}-{integration}-{seq}`
- [ ] `kind: "Stateful"`, `contentVersion: "1.0.0.0"`

### Error Handling
- [ ] Try / Finally scopes present with correct `runAfter` statuses
- [ ] Catch scope present with `runAfter` = FAILED/SKIPPED/TIMEDOUT (inbound only)
- [ ] `TerminateResult` initialized `"Failed"`, set to `"Succeeded"` at end of Try
- [ ] `BusinessKeys` initialized `{}`, populated inside Try
- [ ] Terminate action in Finally uses `@variables('TerminateResult')`

### Service Bus (inbound only)
- [ ] Trigger: peek-lock, concurrency=25, batchSize=5, splitOn enabled
- [ ] Message lifecycle: defer → process → get-deferred → complete (Try) / dead-letter (Catch)
- [ ] All Foreach loops: `concurrency.repetitions: 1`

### Logging (all workflows)
- [ ] Filter_Failed collects failed scope results
- [ ] Log blob path: `LogMessage-@{workflow()['run']['name']}.json`
- [ ] Log message schema: azureResource, businessKeys, context, eventId, result, tags
- [ ] Log delivered to both blob storage AND `sbq-logmessages` queue

### Referencing
- [ ] Infrastructure names via `@parameters(...)`, secrets via `@appsetting(...)`
- [ ] No hardcoded resource names or secrets in `workflow.json`
- [ ] All connections reference existing entries in `connections.json`
- [ ] Action names follow `Verb_Object_Clarification` PascalCase pattern

### XSLT Transform
- [ ] Mapping definition acquired before XSLT was generated or modified
- [ ] Sample input JSON provided and used for validation
- [ ] All JSON array paths use `/*[1]` or typed-predicate traversal (never bare `@key` on arrays)
- [ ] Every target field traced and confirmed against Examples column
- [ ] Boolean target fields use `<boolean>` element (not `<string>`)
- [ ] Conditional mappings cover all branches including `xsl:otherwise`

### Artifact Completeness
- [ ] `parameters.json` — new entries added, nothing overwritten
- [ ] `connections.json` — unchanged unless confirmed by user
- [ ] XSLT map in `Artifacts/Maps/` — no collision
- [ ] Unit test class in `LogicAPP.UnitTest/{Entity}/`
- [ ] Constant added to `LogicAPP.UnitTest/Constants.cs`

### Deployment
- [ ] Service Bus topic/subscription Bicep updated (if new)
- [ ] Storage container role assignment Bicep updated (if new)
- [ ] APIM complete (if `apimNeeded = true`) — see [APIM Reference — Section 10](./references/deployment/apim-reference.md)

---

## Phase 6 — Pipeline Scaffolding (New Integration Only)

> 📂 **LOAD BEFORE THIS PHASE**: `read_file` → `.github/skills/generate-integration-standards/references/pipelines/pipeline-reference.md`

Run this phase **only when the integration is new** and `pipelines/` does not yet contain any YAML files. If pipeline files already exist, skip.

> **Full YAML templates, trigger matrix, and environment reference → [Pipeline Reference](./references/pipelines/pipeline-reference.md)**

### Step 6.1 — Check for Existing Pipelines

```
IF pipelines/azure-pipelines.yml exists → skip this phase entirely
ELSE → scaffold all pipeline files
```

### Step 6.2 — Create Pipeline Files

Create all 5 files from [Pipeline Reference](./references/pipelines/pipeline-reference.md):

| File | Section | Purpose |
|---|---|---|
| `pipelines/variables.yml` | §3 | Shared variable definitions |
| `pipelines/{integration}-pipelines.yml` | §4 | Integration-specific hooks (preValidate / preDeploy / postDeploy) |
| `pipelines/azure-pipelines.yml` | §5 | Infra deploy pipeline (Complete mode, 3 envs, Self-Hosted) |
| `pipelines/ci.yml` | §6 | CI pipeline (unit tests, Incremental, TST only, ubuntu-latest) |
| `pipelines/publish-pipelines.yml` | §7 | Workflow code publish (Incremental, webapp-deploy-template) |
| `pipelines/steps/deploy-bicep.yml` | §8 | Reusable Bicep deploy step |

### Step 6.3 — Substitute Integration Name

In every pipeline file, replace all template placeholders:

| Placeholder | Replace with |
|---|---|
| `{integration}` | Lowercase integration name (e.g., `voyado`) |
| `{INTEGRATION}` | Uppercase integration name (e.g., `VOYADO`) |
| `{logicAppFolderName}` | `logic-zm-esb-{integration}` |

### Step 6.4 — Remind About ADO Setup

After creating files, remind the user:

> After pushing these files, create the following Azure DevOps pipelines pointing to each YAML file:
> - **Infra Deploy:** `pipelines/azure-pipelines.yml`
> - **CI (Unit Tests):** `pipelines/ci.yml`  
> - **Code Publish:** `pipelines/publish-pipelines.yml`
>
> Service connections required: `sc-zm-esb-tst`, `sc-zm-esb-acc`, `sc-zm-esb-prd`
> Environment approvals: configure on `esb-acc` and `esb-prd` ADO environments.
