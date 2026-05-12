# Deployment Reference

Bicep templates and infrastructure updates required when adding new workflows.

## Service Bus Topics & Subscriptions

**File:** Locate the Service Bus topic/subscription Bicep file under `deployment/common/serviceBus/` (e.g., `topicSubscription.bicep`).

Each topic/subscription pair is defined in an array and deployed via `[for]` loop.

### Existing Topics

Discover existing topics by reading the Bicep file. They follow this pattern:

| Topic | Subscription | SQL Filter |
|---|---|---|
| `sbt-{entity}` | `sbts-{integration}-{entity}` | `datatype = '{Entity}' AND canonical = true AND ...` |

### Adding a New Topic/Subscription

Add an entry to the topic/subscription array:

```bicep
{
  topicName:        'sbt-{entitylowercase}'
  subscriptionName: 'sbts-{integration}-{entitylowercase}'
  maxDeliveryCount: 2
  sqlFilter:        'datatype = \'{Entity}\' AND canonical = true AND (user.subscriptionName = \'{0}\' or user.subscriptionName IS NULL)'
  // Standard subscription settings:
  // lockDuration: 'PT1M'
  // defaultMessageTimeToLive: 'P14D'
  // deadLetteringOnMessageExpiration: true
  // deadLetteringOnFilterEvaluationExceptions: true
}
```

> **Note:** `{0}` in `sqlFilter` is a positional placeholder — the subscription name is not inlined into the filter string. The `\' '` backslash-quote syntax is used for single-quote escaping in this context.

---

## `.bicepparam` — Parameter Files

**Files:** `deployment/{integration}/main.parameters.{env}.bicepparam`

Only declare params that **do not have defaults** in `main.bicep`, or params that must differ per environment. Params with defaults (`servicePlanSku`, `storageSkuName`, `authAppId`, `commercetoolsClientId`, `commercetoolsClientSecret`) are omitted — the pipeline supplies secrets separately via Key Vault task.

```bicep
// main.parameters.tst.bicepparam
using 'main.bicep'

param environment             = 'tst'
param zoneRedundancy          = false
param commercetoolsProjectKey = '{integration}-tst'
param commercetoolsScope      = 'view_customers:{integration}-tst view_orders:{integration}-tst'
```

```bicep
// main.parameters.prd.bicepparam
using 'main.bicep'

param environment             = 'prd'
param zoneRedundancy          = true
param commercetoolsProjectKey = '{integration}-prd'
param commercetoolsScope      = 'view_customers:{integration}-prd view_orders:{integration}-prd'
```

```bicep
// publish.parameters.bicepparam  (single file — no per-env variants)
using 'publish.bicep'

param environment = 'tst'
```

**Key rules:**
- Only provide params that must be set per environment; omit all defaulted params
- `publish.parameters.bicepparam` only needs `environment`; the pipeline overrides it at runtime
- `zoneRedundancy = true` only for `prd`

---

## Service Bus Role Assignments

**File:** `deployment/common/serviceBus/roleAssignments.bicep`

Grants the Logic App managed identity RBAC on Service Bus resources.

| Role | Role Definition ID | Purpose |
|---|---|---|
| `Azure Service Bus Data Receiver` | `4f6d3b9b-027b-4f4c-9142-0e5a2a2247e0` | Receive messages from topics the LA subscribes to |
| `Service Bus Queue Sender` | `69a216fc-b8fb-44d8-bc22-1f3c2cd27a39` | Send to `sbq-logmessages` (mandatory for logging) |

### Adding a New Topic RBAC

```bicep
// Add to topicReceiverDetails array (topics LA reads from):
var topicReceiverDetails = [
  'sbt-{entitylowercase}'   // ← new
]

// Add to topicSenderDetails array only if LA also writes back to this topic:
var topicSenderDetails = [
  'sbt-{entitylowercase}'   // ← new (only if bidirectional)
]
```

> **Always** include `sbq-logmessages` in queue sender assignments — every integration logs via this queue.

---

## Storage Container Role Assignments

**File:** Locate the storage container role assignment Bicep file under `deployment/common/storage/` (e.g., `storageContainerRoleAssignments.bicep`).

Grants `Storage Blob Data Contributor` (`ba92f5b4-2d11-453d-a403-e96b0029c9fe`) to the Logic App managed identity per container.

### Existing Containers

Discover existing containers by reading the Bicep file. Common containers include `logmessages`, `schema`, and entity-specific containers.

### Adding a New Container

Add the new container name to the containers array:

```bicep
var containers = [
  'logmessages'
  'salesprice'
  'schema'
  'customerinformation'
  'paymenttransaction'
  'salesorder'
  '{entitylowercase}'  // ← new
]
```

---

## Storage Table Role Assignments

**File:** Locate the storage table role assignment Bicep file under `deployment/common/storage/` (e.g., `StorageTableRoleAssignments.bicep`).

Grants `Storage Table Data Contributor` (`0a9a7e1f-b9d0-4cc4-a60d-0319b160aaa3`) to the Logic App managed identity.

Only update if the workflow reads from a new table not already covered.

---

## APIM — Inbound Operations

**Directory:** Locate the inbound APIM Bicep folder under `deployment/common/apim/` (e.g., `{integration}Inbound/`).

Inbound = external systems call Logic App through APIM.

### Key Files

Discover the actual file names by listing the directory. Common structure:

| File Pattern | Purpose |
|---|---|
| `*-api.template.bicep` | API + operation definitions |
| `*-master.template.bicep` | Orchestrator (chains all modules) |
| `*-backends.template.bicep` | Backend service references (Logic App URL) |
| `*-namedvalues.bicep` | Named values (clientId, audience) |
| `*-subscription.bicep` | Subscription key management |
| `policies/` | Operation-level XML policies |

### Adding an Inbound Operation

1. Add a `Microsoft.ApiManagement/service/apis/operations` resource in the API template Bicep file:

```bicep
resource newOperation 'Microsoft.ApiManagement/service/apis/operations@2021-08-01' = {
  name: '{entitylowercase}event'
  parent: api
  properties: {
    displayName: '{Entity}Event'
    method: 'POST'
    urlTemplate: '/{entitylowercase}event'
    request: { /* request schema */ }
    responses: [ /* response definitions */ ]
  }
}
```

2. Add operation policy: `policies/{integration}-{entitylowercase}event-operationPolicy.xml`

---

## APIM — Outbound Operations

**Directory:** Locate the outbound APIM Bicep folder under `deployment/common/apim/` (e.g., `{integration}Outbound/`).

Outbound = Logic App calls external system API through APIM.

### Key Files

Discover the actual file names by listing the directory. Common structure:

| File Pattern | Purpose |
|---|---|
| `*-api.template.bicep` | API + operation definitions |
| `*-master.template.bicep` | Orchestrator |
| `*-backends.template.bicep` | External system backend config |
| `*-authorization-server.bicep` | OAuth2 authorization server (if needed) |
| `*-namedvalues.bicep` | Named values (tokenUrl, apiScope) |
| `policies/` | API-level XML policies |

### Adding an Outbound Operation

1. Add a `Microsoft.ApiManagement/service/apis/operations` resource in the API template Bicep file:

```bicep
resource newOperation 'Microsoft.ApiManagement/service/apis/operations@2021-08-01' = {
  name: 'Get{Entity}'
  parent: api
  properties: {
    displayName: 'Get{Entity}'
    method: 'GET'
    urlTemplate: '/{entity-api-path}/{id}'
    templateParameters: [
      { name: 'id', type: 'string', required: true }
    ]
    responses: [ /* response definitions */ ]
  }
}
```

---


## main.bicep — Validation and Preparation

**File:** `deployment/{integration}/main.bicep`

The `main.bicep` template is the core of the Logic App infrastructure deployment. It must be validated and prepared according to strict standards to ensure cross-integration consistency and security.

### Validation Reference

- See: [`main-bicep-validation.md`](./Validation/logicapp-main-schema/main-bicep-validation.md) for the full, integration-agnostic validation contract.
- All new or updated `main.bicep` files **must**:
  - Adhere to the fixed/variable contract for modules and parameters
  - Pass all parameter, module, and security validation rules
  - Follow the fixed deployment dependency order
  - Use only the allowed outputs and wiring patterns
  - Satisfy the pre-flight checklist before every deployment

### Preparation Steps

1. **Parameter Review:**
  - Ensure all required parameters are present and correctly typed.
  - Only add new parameters if required by the integration and document them in the validation reference.
2. **Module Structure:**
  - The `modLogicApp` module must use the fixed registry source and parameter structure.
  - All other modules (environment, outbound/inbound API, common) must follow the variable contract.
3. **Wiring and Outputs:**
  - All module outputs must match the wiring patterns in the validation reference.
  - No additional outputs unless required by downstream consumers (document any additions).
4. **Security and Zone Redundancy:**
  - Validate all secure parameters are sourced from Key Vault or pipeline secrets.
  - For `prd`, ensure `zoneRedundancy = true` and supporting SKUs are used.
5. **Pre-Flight Checklist:**
  - Complete all fixed and variable checks from the validation reference before deployment.
  - Document any exceptions or deviations with justification.

> **Tip:** Use the validation checklist in [`main-bicep-validation.md`](./Validation/logicapp-main-schema/main-bicep-validation.md#10-deployment-pre-flight-checklist) as a deployment gate.

---
## `publish.bicep` — Code-Only Deploy

**File:** `deployment/{integration}/publish.bicep`

Used exclusively by `publish-pipelines.yml`. Its **only job** is to resolve and output the Logic App name — the pipeline uses `$(BICEP_logicAppName)` to target the correct resource for zip-deploy. No infrastructure modules, no app settings, no module references.

```bicep
targetScope = 'resourceGroup'

param environment string = ''
param appName string = '{integration}'   // e.g. 'commercetools'

var logicAppName = 'logic-zm-esb-${appName}-${environment}'

output BICEP_logicAppName string = logicAppName
```

**Key rules:**
- Keep `publish.bicep` minimal — only params and one output
- The naming formula `logic-zm-esb-{appName}-{environment}` must match what `environment.bicep` produces for `logicAppName`
- `output BICEP_logicAppName` is consumed by `publish-pipelines.yml` as `$(BICEP_logicAppName)` — this name is mandatory
- Never duplicate infra or app settings here — those belong in `main.bicep`
- `appName` defaults to the integration name; `environment` is passed by the pipeline at runtime


**New `main.bicep` params required (beyond `environment` and `zoneRedundancy`):**

| Param | Type | Default | Purpose |
|---|---|---|---|
| `servicePlanSku` | `string` | `'WS1'` | App Service Plan SKU |
| `storageSkuName` | `string` | `'Standard_LRS'` | Storage account SKU |
| `authAppId` | `string` | `''` | App Registration client ID for auth |

**`environment.bicep` outputs used by the module call:**

| Output | Type | Description |
|---|---|---|
| `logicAppName` | string | Logic App resource name |
| `logicAppServicePlanName` | string | App Service Plan name |
| `logicAppStorageAccountName` | string | Storage account name |
| `commonKeyVaultName` | string | Key Vault name for `@Microsoft.KeyVault(...)` references |
| `tags` | object | Common tags |
| `appSettings` | object | Common base appSettings (WORKFLOWS_*, AzureBlob, SB) |
| `appInsightResourceId` | string | App Insights resource ID |
| `logAnalyticsResourceId` | string | Log Analytics workspace resource ID |
| `subnetResourceIdForAppService` | string | Subnet resource ID for VNet integration |
| `subnetResourceIdForPrivateEndpoints` | string | Subnet resource ID for private endpoints |
| `scaleSettings` | object | `{ minimumElasticInstanceCount, maximumElasticWorkerCount }` |
| `logicAppIpSecurityRestrictions` | array | IP restrictions (allow APIM, deny all) |
| `commonApiManagementManagedIdentity` | string | APIM managed identity `principalId` |

---

## `deployment/{integration}/logicApp/workflows.json`

Starts as an empty object. The `find-workflows.yml@deployment` pipeline step populates it at runtime:

```json
{}
```

> **Do not manually edit.** The pipeline overwrites it during every deploy.

---

## Environment Configuration

**File:** `deployment/environment.bicep`

Centralizes all resource naming **and common shared-resource lookups** per environment (dev/tst/acc/prd). It is the single source of truth for every `main.bicep` and `publish.bicep`, regardless of integration.

### What it does

1. Derives all resource names from a formula (no hardcoding in main.bicep)
2. References existing common resources (App Insights, Log Analytics, APIM) via `existing` keyword
3. Constructs subnet resource IDs from VNet/connectivity resource group names
4. Outputs common base `appSettings` (WORKFLOWS_*, AzureBlob, ServiceBus) shared by all Logic Apps
5. Outputs environment-scaled `scaleSettings` and APIM-based `logicAppIpSecurityRestrictions`

### Resource Name Formula

```
format('{0}-zm-esb-{1}-{env}', resourceType, integrationName)
```

| Resource | Formula | Example (tst) |
|---|---|---|
| Logic App | `format(..., 'logic', appName)` | `logic-zm-esb-commercetools-tst` |
| App Service Plan | `format(..., 'asp', appName)` | `asp-zm-esb-commercetools-tst` |
| Logic App Storage | `'st${zm}${esb}${appName}${env}'` (no hyphens) | `stzmesbcommercetoolstst` |
| Common Storage | `'st${zm}${esb}common${env}'` (no hyphens) | `stzmesbcommontst` |
| Service Bus NS | `format(..., 'sb', 'common')` | `sb-zm-esb-common-tst` |
| APIM | `format(..., 'apim', 'common')` | `apim-zm-esb-common-tst` |
| Key Vault | `format(..., 'kv', 'common')` | `kv-zm-esb-common-tst` |
| Log Analytics | `format(..., 'log', 'common')` | `log-zm-esb-common-tst` |
| App Insights | `format(..., 'appi', 'common')` | `appi-zm-esb-common-tst` |
| Resource Group | `format(..., 'rg', appName)` | `rg-zm-esb-commercetools-tst` |
| Subnet | `format(..., 'snet', appName)` | `snet-zm-esb-commercetools-tst` |
| PE Subnet | `format(..., 'snet', 'privateendpoint')` | `snet-zm-esb-privateendpoint-tst` |
| VNET (dev/tst) | literal `'vnet-zm-esb-devtst'` | `vnet-zm-esb-devtst` |
| VNET (acc/prd) | `'vnet-zm-esb-${environment}'` | `vnet-zm-esb-acc` |

> **Storage accounts** cannot contain hyphens — concatenate without separators.

### Outputs Reference

All outputs are available via `modEnvironment.outputs.*`:

| Output | Type | Description |
|---|---|---|
| `logicAppName` | string | Logic App resource name |
| `logicAppServicePlanName` | string | App Service Plan name |
| `logicAppStorageAccountName` | string | Storage account name |
| `commonKeyVaultName` | string | Key Vault name |
| `servicebusNamespace` | string | Service Bus namespace name |
| `commonStorageAccountName` | string | Common storage account name |
| `apiManagementInstanceName` | string | APIM instance name |
| `logAnalyticsName` | string | Log Analytics workspace name |
| `appInsightsName` | string | App Insights component name |
| `vnetName` | string | VNet name |
| `subnetName` | string | Integration subnet name |
| `privateEndpointSubnetName` | string | Private endpoint subnet name |
| `tags` | object | Common resource tags |
| `zoneRedundancy` | bool | Zone redundancy flag |
| `appInsightResourceId` | string | App Insights resource ID |
| `logAnalyticsResourceId` | string | Log Analytics workspace resource ID |
| `subnetResourceIdForAppService` | string | Subnet resource ID for VNet integration |
| `subnetResourceIdForPrivateEndpoints` | string | Subnet resource ID for private endpoints |
| `commonApiManagementManagedIdentity` | string | APIM managed identity principalId |
| `scaleSettings` | object | `{ minimumElasticInstanceCount: 1\|2, maximumElasticWorkerCount: 10\|20 }` |
| `logicAppIpSecurityRestrictions` | array | Allow APIM VIP, deny all |
| `appSettings` | object | Common base appSettings (merge with `union()`) |

### APIM Base URLs

Base URLs vary per environment. Discover them from `local.settings.json` or construct as:
```
https://apim-zm-esb-common-{env}.azure-api.net/{api-path}/v1
```

---

## CI/CD Pipelines

> **Full pipeline reference:** See `pipelines/pipeline-reference.md` for complete YAML templates, trigger rules, and environment/service-connection mappings.

**Directory:** `pipelines/`

There are **four pipeline files** per integration, each with a distinct responsibility:

### 1. Unit Testing — `ci.yml`

Triggers on **all branches except `main`** when `LogicApps/`, `deployment/**/publish*`, or pipeline files change.

- Extends `{integrationName}-pipelines.yml` (single environment only, e.g., TST)
- Runs `postBuild` job: `pipelines/jobs/run-unit-test.yml@deployment`
  - Discovers and runs `**/*UnitTest.sln` / `**/*.UnitTest.csproj`
- Deploys to first environment in **Incremental** mode (validates without overwriting)
- Pool: `ubuntu-latest`

### 2. Resource Deployment — `azure-pipelines.yml` → `{integrationName}-pipelines.yml`

Triggers on **`main`** and **`feature/*`** branches, excluding `LogicApps/`, `publish*`, and `publish-pipelines.yml` paths.

`azure-pipelines.yml` is the entry point. It extends `{integrationName}-pipelines.yml` (e.g., `commercetools-pipelines.yml`), which in turn extends the shared `pipelines/stages/azure-deploy.yml@deployment` template.

**Flow:**

1. **preValidate:** `find-workflows.yml` → discovers all `wf-*/workflow.json` folders automatically
2. **preDeploy:** `list-logicapp-workflows.yml` + Key Vault task (fetches integration-specific secrets)
3. **deploy:** Bicep deployment via `.bicepparam` files — `{integrationName}/main` template
4. **postDeploy:** `update-workflows-status.yml` → syncs workflow status + `az webapp restart`

Deploys across all environments (e.g., TST → ACC → PRD) in **Complete** mode.

### 3. Workflow Publishing — `publish-pipelines.yml`

Triggers on **`main`** and **`feature/*`** branches when `LogicApps/`, `deployment/**/publish*`, or `publish-pipelines.yml` paths change.

- Extends `pipelines/webapp-deploy-template.yml@deployment`
- Deploys `{integrationName}/publish` Bicep template in **Incremental** mode
- Publishes Logic App source from `LogicApps/{logicAppFolderName}/` to the Azure Logic App resource
- Deploys across all environments (e.g., TST → ACC → PRD)

### Shared Resources

Both pipelines 2 and 3 reference the `esb-deployment` repository (`@deployment`) for shared templates:
- `find-workflows.yml` — auto-discovers `wf-*/workflow.json` folders
- `list-logicapp-workflows.yml` — lists existing workflows in the deployed Logic App
- `update-workflows-status.yml` — syncs workflow enabled/disabled status
- `run-unit-test.yml` — runs .NET unit tests

**No pipeline changes needed for new workflows** — they are discovered automatically by `find-workflows.yml`.
