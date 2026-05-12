# Connections Reference

Connection definitions in the Logic App's `connections.json` file.

## Connection Patterns

Discover existing connections by reading the `connections.json` file in the Logic App root folder. Below are the standard patterns used across integrations.

### API Management Connection Pattern

```json
"apiManagementConnections": {
    "apiManagementOperation": {
        "apiId": "/subscriptions/@{appsetting('WORKFLOWS_SUBSCRIPTION_ID')}/resourceGroups/@{parameters('apiManagementOperation-ResourceGroup')}/providers/Microsoft.ApiManagement/service/@{parameters('apiManagementOperation-ServiceName')}/apis/{api-name}",
        "baseUrl": "@parameters('apiManagementOperation-BaseUrl')",
        "displayName": "{descriptive-name}",
        "subscriptionKey": "@appsetting('{API_NAME}_APIM_SUBSCRIPTION_KEY')"
    }
}
```

Multiple APIM connections are differentiated by numeric suffix: `apiManagementOperation`, `apiManagementOperation-1`, `apiManagementOperation-2`, etc.

### Service Provider Connections (Managed Identity)

```json
"serviceProviderConnections": {
    "AzureBlob": {
        "displayName": "{storage-account-name}",
        "parameterSetName": "ManagedServiceIdentity",
        "parameterValues": {
            "authProvider": { "Type": "ManagedServiceIdentity" },
            "blobStorageEndpoint": "@appsetting('AzureBlob_endpoint')"
        },
        "serviceProvider": { "id": "/serviceProviders/AzureBlob" }
    },
    "azureTables": {
        "displayName": "{storage-account-name}",
        "parameterSetName": "ManagedServiceIdentity",
        "parameterValues": {
            "tableStorageEndpoint": "@appsetting('azureTables_tableStorageEndpoint')"
        },
        "serviceProvider": { "id": "/serviceProviders/azureTables" }
    },
    "serviceBus": {
        "displayName": "{servicebus-namespace-name}",
        "parameterSetName": "ManagedServiceIdentity",
        "parameterValues": {
            "fullyQualifiedNamespace": "@appsetting('serviceBus_fullyQualifiedNamespace')"
        },
        "serviceProvider": { "id": "/serviceProviders/serviceBus" }
    }
}
```

## Connection Usage by Workflow Type

| Connection | Inbound (wf-in-*) | Outbound (wf-out-*) |
|---|---|---|
| `serviceBus` | Trigger + defer/complete/dead-letter | Send message to topic |
| `AzureBlob` | Read blob content + upload log | Upload blob + upload log |
| `azureTables` | Sometimes (reference data) | Sometimes (reference data) |
| `apiManagementOperation` | CRUD via target system APIM | GET via target system APIM |
| `apiManagementOperation-{N}` | Additional APIM APIs | Additional APIM APIs |

## Adding a New Connection

Only add a new connection if the workflow integrates with a system NOT covered by existing connections in the file.

### New API Management Connection Template

```json
"apiManagementOperation-{N}": {
    "apiId": "/subscriptions/@{appsetting('WORKFLOWS_SUBSCRIPTION_ID')}/resourceGroups/@{parameters('apiManagementOperation-{N}-ResourceGroup')}/providers/Microsoft.ApiManagement/service/@{parameters('apiManagementOperation-{N}-ServiceName')}/apis/{api-name}",
    "baseUrl": "@parameters('apiManagementOperation-{N}-BaseUrl')",
    "displayName": "{descriptive-name}",
    "subscriptionKey": "@appsetting('{API_NAME}_APIM_SUBSCRIPTION_KEY')"
}
```

**Required additions when adding an APIM connection:**
1. Add the connection entry to `connections.json`
2. Add parameters to `parameters.json`: `apiManagementOperation-{N}-ResourceGroup`, `apiManagementOperation-{N}-ServiceName`, `apiManagementOperation-{N}-BaseUrl`
3. Add app setting for subscription key to `local.settings.json`

### New Service Provider Connection Template (MSI)

```json
"{connectionName}": {
    "displayName": "{descriptive-name}",
    "parameterSetName": "ManagedServiceIdentity",
    "parameterValues": {
        "authProvider": { "Type": "ManagedServiceIdentity" },
        "{endpointParam}": "@appsetting('{CONNECTION_ENDPOINT}')"
    },
    "serviceProvider": { "id": "/serviceProviders/{providerName}" }
}
```

**Required additions when adding a Service Provider connection:**
1. Add the connection entry to `connections.json`
2. Add app setting for endpoint to `local.settings.json`
3. Add role assignment in deployment Bicep (if needed)

## Rules

- **Always use Managed Service Identity** for Azure resources — never connection strings or keys
- **API Management connections** use subscription keys stored in `@appsetting()`
- **Increment the suffix** for new APIM connections: `apiManagementOperation`, `apiManagementOperation-1`, `apiManagementOperation-2`, etc.
- **Never duplicate** an existing connection name
- **Always ask user for confirmation** before adding a new connection

---

## `local.settings.json` — Dev App Settings

Placed at `LogicApps/logic-zm-esb-{integration}/local.settings.json`. Contains app settings needed to run the Logic App locally. Each `@appsetting(...)` reference in `connections.json` and workflow actions must have a matching key here.

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "node",
    "WORKFLOWS_TENANT_ID": "{tenant-id}",
    "WORKFLOWS_SUBSCRIPTION_ID": "{subscription-id}",
    "WORKFLOWS_RESOURCE_GROUP_NAME": "rg-zm-esb-{integration}-dev",
    "COMMON_RESOURCE_GROUP_NAME": "rg-zm-esb-common-tst",
    "WORKFLOWS_LOCATION_NAME": "westeurope",
    "WORKFLOWS_MANAGEMENT_BASE_URI": "https://management.azure.com/",
    "AzureBlob_endpoint": "https://stzmesbcommontst.blob.core.windows.net/",
    "serviceBus_fullyQualifiedNamespace": "sb-zm-esb-common-tst.servicebus.windows.net",
    "azureTables_tableStorageEndpoint": "https://stzmesbcommontst.table.core.windows.net/",
    "AzureResourceNameForLogging": "logic-zm-esb-{integration}-tst",
    "{SYSTEM}_APIM_BASEUrl": "https://apim-zm-esb-common-tst.azure-api.net/{system}/v1",
    "{SYSTEM}_APIM_SUBSCRIPTION_KEY": "{subscription-key}",
    "APIM_RESOURCE_NAME": "apim-zm-esb-common-tst"
  }
}
```

### App Setting Reference

| App Setting Key | Maps to | Purpose |
|---|---|---|
| `AzureBlob_endpoint` | `connections.json` → `AzureBlob.blobStorageEndpoint` | Blob storage MSI endpoint |
| `serviceBus_fullyQualifiedNamespace` | `connections.json` → `serviceBus.fullyQualifiedNamespace` | Service Bus MSI endpoint |
| `azureTables_tableStorageEndpoint` | `connections.json` → `azureTables.tableStorageEndpoint` | Table storage MSI endpoint |
| `WORKFLOWS_SUBSCRIPTION_ID` | `connections.json` → APIM `apiId` construction | Current Azure subscription |
| `{SYSTEM}_APIM_BASEUrl` | `parameters.json` → `apiManagementOperation-BaseUrl` | APIM base URL for target system |
| `{SYSTEM}_APIM_SUBSCRIPTION_KEY` | `connections.json` → APIM `subscriptionKey` | APIM subscription key |
| `AzureResourceNameForLogging` | `parameters.json` → `AzureResourceNameForLogging` | Logic App name for log messages |

### Rules for `local.settings.json`
- **Excluded from git** via `.gitignore` — never commit secrets
- Use **TST environment values** for local development (point to TST resources)
- Add one entry per new `@appsetting(...)` reference added to `connections.json` or workflows
- `slotSetting: false` is sometimes present as a root property — it is informational only
