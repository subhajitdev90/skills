# Project Scaffold Reference

Complete folder structure and file templates for bootstrapping a new ESB integration repository from scratch. Use this reference when creating a **new integration project** — before generating workflow JSON, Bicep, or pipelines.

---

## 1. Full Repository Structure

```
esb-{integration}/                                   ← Git repository root
├── .gitignore
├── README.md
├── designs/                                         ← draw.io HLD diagrams (optional)
│   └── {integration}-architecture.drawio
├── LogicApps/                                       ← Logic App Standard application
│   ├── logic-zm-esb-{integration}-ws.code-workspace ← VS Code workspace file
│   └── logic-zm-esb-{integration}/                  ← Logic App project root
│       ├── .funcignore
│       ├── connections.json                          ← connection definitions (MSI, APIM)
│       ├── host.json                                 ← runtime config + extension bundle
│       ├── local.settings.json                       ← dev environment app settings
│       ├── parameters.json                           ← workflow parameter values
│       ├── Artifacts/
│       │   └── Maps/
│       │       └── ZM{Entity}.xslt                  ← XSLT DataMapper transforms
│       ├── wf-{in|out}-{entity}-{integration}-{seq}/
│       │   └── workflow.json
│       └── workflow-designtime/
│           ├── host.json
│           └── local.settings.json
├── LogicAPP.UnitTest/                               ← .NET MSTest unit test project
│   ├── ESB.{INTEGRATION}.LogicAPP.UnitTest.csproj
│   ├── ESB.{INTEGRATION}.LogicAPP.UnitTest.sln
│   ├── Constants.cs
│   ├── Helper.cs
│   ├── testConfiguration.json
│   └── {Entity}/
│       └── {Entity}Test.cs
├── deployment/                                      ← Bicep infrastructure
│   ├── bicepconfig.json                             ← registry alias
│   ├── environment.bicep                            ← shared resource name outputs
│   ├── {integration}/                               ← integration-specific
│   │   ├── main.bicep                               ← full infrastructure deploy
│   │   ├── main.parameters.tst.bicepparam
│   │   ├── main.parameters.acc.bicepparam
│   │   ├── main.parameters.prd.bicepparam
│   │   ├── publish.bicep                            ← workflow code-only deploy
│   │   ├── publish.parameters.bicepparam
│   │   └── logicApp/
│   │       ├── workflows.json                       ← starts as {} — populated by pipeline
│   │       ├── apiConnections.bicep                 ← only if managed API connections needed
│   │       └── apiConnectionAuthorizations.bicep    ← only if managed API connections needed
│   └── common/
│       ├── apim/
│       │   ├── {integration}Inbound/                ← inbound APIM (if applicable)
│       │   │   ├── api-inbound.bicep
│       │   │   └── {system}-inbound-api/
│       │   │       └── (see apim-reference.md)
│       │   └── {integration}Outbound/               ← outbound APIM (if applicable)
│       │       ├── api-outbound.bicep
│       │       └── {system}-outbound-api/
│       │           └── (see apim-reference.md)
│       ├── serviceBus/
│       │   ├── topicSubscription.bicep              ← topics + subscriptions + SQL filters
│       │   └── roleAssignments.bicep                ← RBAC: SB receiver/sender for LA MSI
│       └── storage/
│           ├── storageContainerRoleAssignments.bicep ← Blob container RBAC for LA MSI
│           └── StorageTableRoleAssignments.bicep     ← Table RBAC (if tables used)
├── pipelines/
│   ├── variables.yml
│   ├── azure-pipelines.yml
│   ├── ci.yml
│   ├── publish-pipelines.yml
│   ├── {integration}-pipelines.yml
│   └── steps/
│       └── deploy-bicep.yml
└── postman/                                         ← Postman collections (optional)
    └── *.postman_collection.json
```

---

## 2. `bicepconfig.json`

Placed at `deployment/bicepconfig.json`. Configures the private module registry alias used by `environment.bicep` and `main.bicep`.

```json
{
    "moduleAliases": {
        "br": {
            "hso": {
                "registry": "crzmesbdeploymentdev.azurecr.io",
                "modulePath": "avm/ptn/ais"
            }
        }
    },
    "cloud": {
        "currentProfile": "AzureCloud",
        "profiles": {
            "AzureCloud": {
                "resourceManagerEndpoint": "https://management.azure.com",
                "activeDirectoryAuthority": "https://login.microsoftonline.com"
            }
        },
        "credentialPrecedence": [
            "AzureCLI",
            "AzurePowerShell"
        ]
    }
}
```

---

## 3. `environment.bicep` — Naming Module

Central Bicep module that outputs all shared resource names **and** fully resolved infrastructure parameters (subnets, scale settings, IP restrictions, common app settings). Every `main.bicep` imports this module. The actual implementation lives at `deployment/environment.bicep` — read that file for the authoritative template; the summary below covers the expected outputs.

### Key output groups

| Output | Type | Purpose |
|---|---|---|
| `logicAppName` | string | `logic-zm-esb-{integration}-{env}` |
| `logicAppServicePlanName` | string | `asp-zm-esb-{integration}-{env}` |
| `logicAppStorageAccountName` | string | `st...` storage for the LA |
| `commonKeyVaultName` | string | Common KV for secret refs |
| `servicebusNamespace` | string | SB namespace name |
| `commonStorageAccountName` | string | Shared storage for blobs/tables |
| `apiManagementInstanceName` | string | APIM instance name |
| `appInsightsName` | string | App Insights name |
| `logAnalyticsName` | string | Log Analytics name |
| `vnetName` | string | VNet name |
| `subnetName` | string | App Service integration subnet |
| `privateEndpointSubnetName` | string | Private endpoint subnet |
| `tags` | object | `{ Application, Environment }` |
| `zoneRedundancy` | bool | Passed through from param |
| `appInsightResourceId` | string | Resource ID for App Insights (cross-RG `existing`) |
| `logAnalyticsResourceId` | string | Resource ID for Log Analytics (cross-RG `existing`) |
| `subnetResourceIdForAppService` | string | Full resource ID for integration subnet |
| `subnetResourceIdForPrivateEndpoints` | string | Full resource ID for PE subnet |
| `scaleSettings` | object | `{ minimumElasticInstanceCount, maximumElasticWorkerCount }` |
| `logicAppIpSecurityRestrictions` | array | Allow APIM IP, deny all |
| `appSettings` | object | Common app settings for `union()` in `main.bicep` |
| `commonApiManagementManagedIdentity` | string | APIM managed identity principal ID |

> Always call `union(modEnvironment.outputs.appSettings, { ...integration-specific... })` in `main.bicep` to merge common + integration-specific app settings.

---

## 4. `{integration}/logicApp/workflows.json`

Starts as an empty object. The `find-workflows.yml@deployment` pipeline step populates it at runtime during CI/CD by scanning the `LogicApps/` folder.

```json
{}
```

> **Do not manually edit** this file. The pipeline overwrites it during every deploy.

---

## 5. `host.json`

Placed at `LogicApps/logic-zm-esb-{integration}/host.json`.

```json
{
  "version": "2.0",
  "extensionBundle": {
    "id": "Microsoft.Azure.Functions.ExtensionBundle.Workflows",
    "version": "[1.*, 2.0.0)"
  },
  "extensions": {
    "workflow": {
      "settings": {
        "Runtime.Backend.ForeachDefaultDegreeOfParallelism": 10,
        "Runtime.ServiceProviders.FunctionTriggers.ConcurrencySupported": "true",
        "Runtime.ApplicationInsightTelemetryVersion": "v2",
        "Runtime.Backend.VariableOperation.MaximumVariableSize": "1048576000",
        "ServiceProviders.ServiceBus.MessageSenderOperationTimeout": "00:05:00"
      }
    }
  }
}
```

---

## 6. `workflow-designtime/host.json`

Placed at `LogicApps/logic-zm-esb-{integration}/workflow-designtime/host.json`. Controls the Logic App local designer.

```json
{
  "version": "2.0",
  "extensionBundle": {
    "id": "Microsoft.Azure.Functions.ExtensionBundle.Workflows",
    "version": "[1.*, 2.0.0)"
  }
}
```

---

## 7. `workflow-designtime/local.settings.json`

```json
{
  "IsEncrypted": false,
  "Values": {
    "FUNCTIONS_WORKER_RUNTIME": "node",
    "AzureWebJobsStorage": "UseDevelopmentStorage=true"
  }
}
```

---

## 8. `.funcignore`

Placed at `LogicApps/logic-zm-esb-{integration}/.funcignore`. Excludes files from the zip package uploaded to Azure.

```
.git*
.vscode
local.settings.json
test
workflow-designtime
```

---

## 9. `logic-zm-esb-{integration}-ws.code-workspace`

VS Code workspace file for opening the Logic App project. Placed at `LogicApps/`.

```json
{
  "folders": [
    {
      "path": "logic-zm-esb-{integration}"
    }
  ],
  "settings": {}
}
```

---

## 10. Unit Test Project Files

### `ESB.{INTEGRATION}.LogicAPP.UnitTest.csproj`

```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <TargetFramework>net8.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <IsPackable>false</IsPackable>
    <RootNamespace>ESB.{INTEGRATION}.LogicAPP.UnitTest</RootNamespace>
    <AssemblyName>ESB.{INTEGRATION}.LogicAPP.UnitTest</AssemblyName>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="Microsoft.NET.Test.Sdk" Version="17.*" />
    <PackageReference Include="MSTest.TestAdapter" Version="3.*" />
    <PackageReference Include="MSTest.TestFramework" Version="3.*" />
    <PackageReference Include="LogicAppUnitTestLibrary" Version="*" />
  </ItemGroup>
  <ItemGroup>
    <None Update="testConfiguration.json">
      <CopyToOutputDirectory>PreserveNewest</CopyToOutputDirectory>
    </None>
  </ItemGroup>
</Project>
```

### `ESB.{INTEGRATION}.LogicAPP.UnitTest.sln`

Standard .NET solution file referencing the `.csproj` above.

### `testConfiguration.json`

Configuration for the `LogicAppUnitTestLibrary` runtime. Do not modify structure — only update values.

```json
{
  "azureWebJobsStorage": "UseDevelopmentStorage=true",
  "logicAppBaseUrl": "http://localhost:7071"
}
```

### `Helper.cs`

Shared test helper. **Do not modify.** Provided by `LogicAppUnitTestLibrary` or copied from an existing project.

---

## 11. `.gitignore` (Standard)

```gitignore
# Logic App local settings
LogicApps/**/local.settings.json

# Build outputs
bin/
obj/

# VS Code
.vscode/

# Node
node_modules/

# Azurite local storage
__blobstorage__
__queuestorage__
__azurite_db*__
```

---

## 12. Scaffold Decision Rules

| Situation | Action |
|---|---|
| New integration, no workflows yet | Create full structure; add first workflow folder and `workflow.json` |
| Adding a workflow to existing project | Add only `wf-{dir}-{entity}-{integration}-{seq}/workflow.json` + update `Constants.cs` + add unit test class |
| Adding a new APIM API | See `apim-reference.md` for the 8-file folder structure |
| Integration needs sFTP or managed connection | Add `apiConnections.bicep` + `apiConnectionAuthorizations.bicep` to `deployment/{integration}/logicApp/` |
| Adding a new entity/topic | Add SB subscription in `topicSubscription.bicep` + add RBAC in `roleAssignments.bicep` + add blob container in `storageContainerRoleAssignments.bicep` |
