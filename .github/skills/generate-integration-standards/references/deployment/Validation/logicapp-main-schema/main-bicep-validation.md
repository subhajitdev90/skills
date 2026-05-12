# main.bicep — Validation Document

---

## 1. Overview

This document provides a structured validation reference for `main.bicep`. It is written to be **integration-agnostic**: the rules and constraints documented here apply across all integrations without modification.

### Core Contract

The template is split into two stability tiers:

| Tier | What It Covers | Mutability |
|---|---|---|
| **Fixed** | `modLogicApp` module — its registry source, parameter structure, `kind`, and `authenticationOptions` shape | **Never changes** across any integration |
| **Variable** | Parameters, variables, and `appSettings` key-value pairs | Change per integration, per environment, or per deployment |

All validation in this document is organised around this distinction. When onboarding a new integration, only variable-tier items need to be reviewed and updated.

---

## 2. Parameter Validation

Parameters are **variable** — their names are stable but their values differ across integrations and environments.

### 2.1 Parameter Reference

| Parameter | Type | Constraint | Scope of Change |
|---|---|---|---|
| `environment` | `string` | Fixed allowed set: `dev`, `tst`, `acc`, `prd` | Per deployment target |
| `zoneRedundancy` | `bool` | `true` / `false`. Default: `false` | Per environment (`prd` should be `true`) |
| `tokenUrl` | `string` | Valid HTTPS URL | Per integration |
| `apiScope` | `string` | Non-empty string | Per integration |
| `region` | `string` | Non-empty string | Per integration |
| `projectKey` | `string` | Non-empty string | Per integration |
| `authAppId` | `string` | Valid GUID | Per environment |
| `servicePlanSku` | `string` | Valid App Service Plan SKU (e.g. `WS1`, `WS2`, `WS3`) | Per environment |
| `storageSkuName` | `string` | Valid Storage SKU (e.g. `Standard_LRS`, `Standard_ZRS`) | Per environment |
| `clientId` | `string` | Non-empty string | Per integration |
| `audience` | `string` | Non-empty string | Per integration |
| `logicAppResourceGroupName` | `string` | Non-empty or empty string. Default: `''` | Per deployment |
| `apiClientId` | `string` | Non-empty string | Per integration |
| `apiClientSecret` | `string` (`@secure`) | Non-empty string. Must reference Key Vault — never a literal | Per integration |

### 2.2 Validation Rules

**Integration-invariant rules** (apply regardless of integration):

- `environment` must be one of `dev`, `tst`, `acc`, `prd`. Bicep enforces this at compile time via `@allowed`; no runtime check is needed.
- `apiClientSecret` is `@secure`. It must never appear as a plain-text literal in any `.bicepparam` or parameter JSON file — always inject via Key Vault reference or pipeline secret.
- `zoneRedundancy = true` requires `servicePlanSku` of at least `WS2` and `storageSkuName` of `Standard_ZRS` or `Premium_ZRS`. Validate this cross-parameter consistency before every `prd` deployment.

**Integration-specific rules** (review when switching integrations):

- `tokenUrl`, `apiScope`, `region`, `projectKey`, `clientId`, `audience`, `apiClientId`, and `apiClientSecret` are supplied by the integration and must be validated against the target platform's documentation before deployment.
- `logicAppResourceGroupName` should be explicitly provided whenever the Logic App resource group differs from the APIM resource group. An empty string causes the inbound API module to default to the current deployment scope, which may be incorrect for cross-resource-group topologies.

---

## 3. Module Inventory and Mutability

| Module Alias | Source | Mutability |
|---|---|---|
| `modEnvironment` | `../environment.bicep` | Variable — names, tags, subnet IDs, and shared references resolve per environment |
| `modLogicApp` | `br/hso:webapp-isolated-secured:1.0` | **Fixed** — module source, parameter structure, and `kind` are unchanged across all integrations |
| `commonMain` | `../common/main.bicep` | Variable — shared infrastructure inputs vary per environment |
| `modOutboundApi` | `../common/api-outbound.bicep` | Variable — outbound API configuration is integration-specific |
| `modInboundApi` | `../common/api-inbound.bicep` | Variable — inbound API configuration is integration-specific |

---

## 4. `modLogicApp` — Fixed Module Contract

`modLogicApp` is the **only module whose definition must not change across integrations**. Every parameter it receives is documented below.

### 4.1 Fixed Parameters (hardcoded — never change)

| Parameter | Fixed Value | Reason |
|---|---|---|
| `kind` | `'functionapp,workflowapp'` | Required for Logic Apps Standard runtime; changing this deprovisions the workflow engine |
| `authenticationOptions.allowSAS` | `true` | Required for storage connectivity within Logic Apps Standard |

### 4.2 Parameters Sourced from `modEnvironment` (variable value, fixed wiring)

These parameters are always wired to `modEnvironment` outputs. The output names below must exist in `environment.bicep` for every integration. The wiring itself does not change.

| `modLogicApp` Parameter | Source | Notes |
|---|---|---|
| `appName` | `modEnvironment.outputs.logicAppName` | |
| `tags` | `modEnvironment.outputs.tags` | |
| `appInsightResourceId` | `modEnvironment.outputs.appInsightResourceId` | |
| `appServicePlanName` | `modEnvironment.outputs.logicAppServicePlanName` | |
| `appServiceZoneRedundant` | _(direct param)_ `zoneRedundancy` | Passed through from template parameter |
| `logAnalyticsResourceId` | `modEnvironment.outputs.logAnalyticsResourceId` | |
| `logicAppIpSecurityRestrictions` | `modEnvironment.outputs.logicAppIpSecurityRestrictions` | |
| `scaleSettings` | `modEnvironment.outputs.scaleSettings` | |
| `storageAccountName` | `modEnvironment.outputs.logicAppStorageAccountName` | |
| `subnetResourceIdForAppService` | `modEnvironment.outputs.subnetResourceIdForAppService` | |
| `subnetResourceIdForPrivateEndpoints` | `modEnvironment.outputs.subnetResourceIdForPrivateEndpoints` | |
| `environment` | _(direct param)_ `environment` | Passed through from template parameter |
| `appServiceSku.name` | _(direct param)_ `servicePlanSku` | Passed through from template parameter |
| `appServiceSku.capacity` | `modEnvironment.outputs.scaleSettings.minimumElasticInstanceCount` | |
| `storageAccountSku` | _(direct param)_ `storageSkuName` | Passed through from template parameter |
| `authenticationOptions.allowedPrincipalmObjectId` | `modEnvironment.outputs.commonApiManagementManagedIdentity` | Only the APIM Managed Identity may invoke the Logic App |
| `authenticationOptions.appRegistrationClientId` | _(direct param)_ `authAppId` | Passed through from template parameter |

### 4.3 `appSettings` — Variable Section within Fixed Wiring

The `appSettings` parameter is composed via `union()` and is the **only place within `modLogicApp` where integration-specific values are injected**:

```bicep
appSettings: union(modEnvironment.outputs.appSettings, {
  <INTEGRATION_APIM_SUBSCRIPTION_KEY>: modOutboundApi.outputs.subscriptionKey
})
```

| Part | Mutability | Notes |
|---|---|---|
| `modEnvironment.outputs.appSettings` | Variable | Base app settings resolved per environment; must be of type `object` |
| Key name | **Variable** — changes per integration | Named to reflect the active integration's APIM subscription key convention |
| Value | **Variable** — changes per integration | Must reference the outbound API module's subscription key output for the active integration |

**`union()` behaviour rules:**

- `union()` is last-writer-wins on duplicate keys. If a key added here already exists in `modEnvironment.outputs.appSettings`, the value specified here takes precedence. This must be intentional and documented per integration.
- When switching integrations, audit both sides of the `union()` to ensure no stale keys from a previous integration remain in `modEnvironment.outputs.appSettings`.

---

## 5. Deployment Dependency Order

The deployment sequence is **fixed and must not change across integrations**.

```
1. modEnvironment
        │  Resolves all environment-specific names, subnet IDs, and shared references
        │
        ▼
2. modOutboundApi
        │  Must deploy before modLogicApp so it can emit the APIM subscription key
        │  into the Logic App's appSettings via union()
        ▼
3. modLogicApp                          ◄─── FIXED — structure never changes
        │  Must deploy before commonMain so it can emit webAppManagedIdentityPrincipalId
        │  for RBAC assignment on shared infrastructure
        ▼
4. commonMain
        │  Shared infrastructure must exist before inbound events can be routed
        │
        ▼
5. modInboundApi
           Explicit dependsOn: modLogicApp, commonMain, modOutboundApi
```

> The outbound API module (step 2) is always deployed before `modLogicApp` (step 3), regardless of integration type, because the Logic App consumes the outbound API's subscription key output in `appSettings`.

---

## 6. Inter-Module Output Wiring

### 6.1 Fixed Wiring (must not change across integrations)

These wires are part of `modLogicApp`'s fixed contract and are always present.

| Output Source | Output Name | Consumer | Used As |
|---|---|---|---|
| `modEnvironment` | `logicAppName` | `modLogicApp` | `appName` |
| `modEnvironment` | `tags` | `modLogicApp` | `tags` |
| `modEnvironment` | `appInsightResourceId` | `modLogicApp` | `appInsightResourceId` |
| `modEnvironment` | `logicAppServicePlanName` | `modLogicApp` | `appServicePlanName` |
| `modEnvironment` | `appSettings` | `modLogicApp` | Base of `union()` |
| `modEnvironment` | `logAnalyticsResourceId` | `modLogicApp` | `logAnalyticsResourceId` |
| `modEnvironment` | `logicAppIpSecurityRestrictions` | `modLogicApp` | `logicAppIpSecurityRestrictions` |
| `modEnvironment` | `scaleSettings` | `modLogicApp` | `scaleSettings` + `capacity` |
| `modEnvironment` | `logicAppStorageAccountName` | `modLogicApp` | `storageAccountName` |
| `modEnvironment` | `subnetResourceIdForAppService` | `modLogicApp` | `subnetResourceIdForAppService` |
| `modEnvironment` | `subnetResourceIdForPrivateEndpoints` | `modLogicApp` | `subnetResourceIdForPrivateEndpoints` |
| `modEnvironment` | `commonApiManagementManagedIdentity` | `modLogicApp` | `authenticationOptions.allowedPrincipalmObjectId` |
| `modLogicApp` | `webAppManagedIdentityPrincipalId` | `commonMain` | `logicAppPrincipalId` |

### 6.2 Variable Wiring (review per integration)

These wires connect integration-specific modules and change when integrations change.

| Output Source | Output Name | Consumer | Used As |
|---|---|---|---|
| `modOutboundApi` | `subscriptionKey` | `modLogicApp` | Integration-specific app setting key in `appSettings` |
| `modEnvironment` | `commonResourceGroupName` | `commonMain` | `commonResourceGroupName` |
| `modEnvironment` | `commonServicebusName` | `commonMain` | `commonServicebusName` |
| `modEnvironment` | `commonStorageAccountName` | `commonMain` | `commonStorageAccountName` |
| `modEnvironment` | `commonTablesToUse` | `commonMain` | `tables` |
| `modEnvironment` | `apiDisplayName` | `modOutboundApi` | `apiDisplayName` |
| `modEnvironment` | `apiName` | `modOutboundApi` | `apiName` |
| `modEnvironment` | `commonApiManagementInstanceName` | `modOutboundApi` | `commonApimServiceName` |
| `modEnvironment` | `commonApplicationInsightsName` | `modOutboundApi` | `commonApplicationInsightsName` |
| `modEnvironment` | `commonResourceGroupName` | `modInboundApi` | `commonResourceGroupName` |

---

## 7. Security Validations

### 7.1 Fixed Security Constraints (enforced regardless of integration)

| Check | Expected Behaviour | Risk if Violated |
|---|---|---|
| `apiClientSecret` is `@secure` | Never appears in deployment logs or ARM state | Credential exposure |
| `authenticationOptions.allowSAS = true` on `modLogicApp` | Storage access via SAS permitted | Logic App storage connectivity failure |
| `allowedPrincipalmObjectId` is the APIM Managed Identity | Only APIM MI can invoke the Logic App | Unauthenticated invocation |
| Both subnet resource IDs are provided | Logic App is fully VNet-integrated with private endpoints | Public endpoint exposure |
| `kind = 'functionapp,workflowapp'` is not modified | Logic Apps Standard runtime is active | Workflow engine silently deprovisioned |

### 7.2 Variable Security Constraints (review per integration)

| Check | Expected Behaviour |
|---|---|
| `logicAppIpSecurityRestrictions` is non-empty for `prd` | Inbound traffic restricted to known CIDRs |
| API credentials are unique per environment | No credential sharing across `dev`, `tst`, `acc`, `prd` |
| `authAppId` App Registration has minimum required API permissions | Least-privilege access |
| `audience` matches the JWT audience of the inbound token issuer | Token validation does not silently pass with a mismatched audience |

---

## 8. Zone Redundancy Validation

Zone redundancy is environment-driven, not integration-driven. When `zoneRedundancy = true`:

- `servicePlanSku` must be `WS2` or `WS3`. `WS1` does not support zone redundancy for Logic Apps Standard.
- `storageSkuName` must be `Standard_ZRS` or `Premium_ZRS`. `Standard_LRS` provides no zone protection.
- The target Azure region must support Availability Zones. Verify before deploying to a new region.
- For `prd`, `zoneRedundancy` should always be `true`. An explicit `false` in a `prd` parameter file must be accompanied by a documented exception.

---

## 9. Explicit `dependsOn` Review — `modInboundApi`

```bicep
dependsOn: [
  modLogicApp
  commonMain
  modOutboundApi
]
```

These three dependencies are declared explicitly because `modInboundApi` consumes no direct output from these modules, so ARM cannot infer the ordering. They must remain present across all integrations.

| Dependency | Why It Must Remain |
|---|---|
| `modLogicApp` | The Logic App endpoint and managed identity must exist before the inbound API can reference or invoke it |
| `commonMain` | Shared infrastructure (Service Bus, Storage, Tables) must be provisioned before inbound event routing can be configured |
| `modOutboundApi` | Outbound API named values and policies may be referenced by the inbound API's APIM policy definitions |

> Removing any of these will introduce a race condition. ARM will parallelise the deployments and the inbound API may attempt to deploy against resources that do not yet exist.

---

## 10. Deployment Pre-Flight Checklist

### 10.1 Fixed Checks (run every deployment, every integration)

- [ ] `environment` value is one of `dev`, `tst`, `acc`, `prd`
- [ ] `apiClientSecret` is sourced from Key Vault — not a literal in any parameter file
- [ ] `servicePlanSku` and `storageSkuName` are consistent with `zoneRedundancy`
- [ ] `prd` deployments have `zoneRedundancy = true` or a documented exception
- [ ] Both subnet resource IDs (App Service and private endpoint) are populated by `modEnvironment`
- [ ] Private endpoint subnet has `privateLinkServiceNetworkPolicies` disabled
- [ ] APIM instance (`commonApiManagementInstanceName`) is pre-provisioned — this template does not deploy APIM
- [ ] `modLogicApp` registry source is `br/hso:webapp-isolated-secured:1.0` and has not been altered

### 10.2 Variable Checks (run when switching or adding an integration)

- [ ] `tokenUrl` is reachable from the APIM subnet — validate connectivity before deployment
- [ ] `apiScope` matches the scope registered on the target platform's OAuth server
- [ ] `region` and `projectKey` match the target platform's project configuration exactly (case-sensitive)
- [ ] `clientId` and `audience` match the inbound token issuer's registered application
- [ ] `apiClientId` and `apiClientSecret` are per-environment credentials — not shared across environments
- [ ] The `appSettings` key name in `union()` has been updated to reflect the active integration
- [ ] `modEnvironment.outputs.appSettings` has been audited for stale keys from a previous integration
- [ ] `logicAppResourceGroupName` is set if the Logic App and APIM reside in different resource groups

---

## 11. Known Constraints and Notes

- **`modLogicApp` is registry-pinned at `1.0`.** Any registry module update requires a version bump in this template and full re-validation of all parameter mappings in Section 4.
- **No outputs are declared.** The `// OUTPUTS` section is empty. If a downstream pipeline or parent template consumes values from this deployment, outputs must be added explicitly. What outputs are needed is integration-specific.
- **`kind` must not change.** `'functionapp,workflowapp'` is the correct value for Logic Apps Standard. Changing it to `'functionapp'` alone will deprovision the workflow runtime without a deployment error.
- **`scaleSettings.minimumElasticInstanceCount` drives initial capacity.** For `prd`, this must be at least `1` in `modEnvironment` to prevent cold-start latency on first trigger. This is environment-driven, not integration-driven.
- **`logicAppResourceGroupName` defaults to `''`.** Validate that the inbound API module handles an empty string by defaulting to the current deployment resource group, and confirm this default is correct for the deployment topology.
- **`union()` is last-writer-wins.** If `modEnvironment.outputs.appSettings` gains a key that conflicts with a key in the `union()` override block, the override silently wins. Document any key in `environment.bicep` that is intentionally overridable by integrations.
