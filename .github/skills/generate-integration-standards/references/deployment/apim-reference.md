# APIM Reference

Full framework for scaffolding Azure API Management resources as part of an ESB integration. Covers both **outbound** (Logic App → APIM → external system) and **inbound** (external system → APIM → Logic App) API types.

---

## 1. Decision Gate

**Only proceed with this reference when `apimNeeded = true`.**

If not already captured in Phase 2, ask the user:

> **"Is this an Inbound or Outbound API?"**
> - `Outbound` — Logic App calls an external system through APIM
> - `Inbound` — External system calls the Logic App through APIM

Record:
- `apimApiType`: `outbound` | `inbound`
- `apimTargetSystem`: name of the target system (e.g., `{system}`)

---

## 2. API Spec Discovery

Before generating any Bicep, scan the workspace for an existing API specification:

```
Priority order:
1. Postman collection/    → *.json containing "schema": "https://schema.getpostman.com/..."
2. Workspace root         → swagger.json | openapi.yaml | openapi.json
3. Any subfolder          → *.postman_collection.json
```

**If found:** Parse and extract operations, then present to the user for confirmation:

| Operation ID (kebab-case) | Method | Path | Description |
|---|---|---|---|
| `{operation-id}` | `{METHOD}` | `/{resource}/{param}` | _{description}_ |

Ask: **"Are these the correct operations? Should any be excluded or renamed?"**

**If not found:** Ask the user to provide:
- A Swagger/OpenAPI URL or file upload, **or**
- A plain endpoint list: `METHOD /path — description`

---

## 3. Folder Convention

All APIM Bicep for a system lives under:
```
deployment/common/apim/{system}-api/
```

Always scan the workspace for an existing `deployment/common/apim/` folder first. If other systems already have API folders, use their file structure as the canonical reference.

---

## 4. Check Before Scaffold

```
IF deployment/common/apim/{system}-api/ already exists:
  → Read *-api.template.bicep
  → List existing operation resource names
  → Only ADD operations that are missing
  → Inform user: "X operations already present, adding Y new ones"

ELSE:
  → Scaffold full folder (see Section 5)
```

---

## 5. Full Folder Structure

```
{system}-api/
├── {system}api-master.template.bicep              ← module orchestrator
├── {system}api-apiVersionSets.template.bicep      ← API version set
├── {system}api-backends.template.bicep            ← backend (outbound only)
├── {system}api-globalServicePolicy.template.bicep ← global APIM policy
├── {system}api-namedvalues.bicep                  ← KV-backed secrets
├── {system}api-subscription.bicep                 ← subscription key
├── {system}api-api.template.bicep                 ← API + operations + diagnostics
└── policies/
    ├── globalServicePolicy.xml                    ← forward-request (service level)
    └── {system}api-apiPolicy.xml                  ← API-level auth + routing policy
```

> `*-backends.template.bicep` is **not required for inbound APIs** — use `serviceUrl` on the API resource directly.

---

## 6. File Generation Rules

### 6.1 `*-master.template.bicep` — Module Orchestrator

Chain modules in this dependency order:

```
globalServicePolicy
versionSet
backends           (outbound only)
namedValues
    ↓ dependsOn all above
apis
    ↓ dependsOn apis
subscription
```

Parameters accepted by master: `apimServiceName`, `apiDisplayName`, `apiName`, `keyVaultName`, `apiLoggerId` (object), `backendSettings` (object), `subscriptionKeyName`.

### 6.2 `*-apiVersionSets.template.bicep`

```bicep
resource {system}VersionSet 'Microsoft.ApiManagement/service/apiVersionSets@2021-08-01' = {
  name: '${apimServiceName}/{generate-new-guid}'
  properties: {
    displayName: apiDisplayName
    versioningScheme: 'Segment'
  }
}
```

Generate a new GUID for the resource name. Never reuse a GUID from another system.

### 6.3 `*-backends.template.bicep` (outbound only)

```bicep
resource {system}Backend 'Microsoft.ApiManagement/service/backends@2021-08-01' = {
  name: '${apimServiceName}/{system}-api'
  properties: {
    tls: {
      validateCertificateChain: true
      validateCertificateName: true
    }
    url: backendSettings.{system}api.url   // env-parameterized, never hardcoded
    protocol: 'http'
  }
}
```

### 6.4 `*-globalServicePolicy.template.bicep`

```bicep
resource globalPolicy 'Microsoft.ApiManagement/service/policies@2021-08-01' = {
  name: '${apimServiceName}/policy'
  properties: {
    value: policyXML      // loaded via loadTextContent('policies/globalServicePolicy.xml')
    format: 'rawxml'
  }
}
```

### 6.5 `*-namedvalues.bicep`

One `namedValues` resource per KV-backed secret. Always `secret: true`. Never hardcode secret values.

```bicep
resource apimNamedValue{SecretPascal} 'Microsoft.ApiManagement/service/namedValues@2022-08-01' = {
  parent: apimService
  name: keyVault{SecretPascal}SecretName            // e.g., 'voyado-api-key'
  properties: {
    displayName: '{system}-{secret-description}'
    secret: true
    keyVault: {
      secretIdentifier: '${keyVault.properties.vaultUri}secrets/${keyVault{SecretPascal}SecretName}'
      identityClientId: null
    }
  }
}
```

**Auth scheme → secrets:**
| Auth Type | Secrets Needed |
|---|---|
| API key header | 1 secret: `{system}-api-key` |
| Basic Auth (SOAP) | 2 secrets: `{system}-username`, `{system}-password` |
| OAuth client credentials | 2 secrets: `{system}-client-id`, `{system}-client-secret` |
| Certificate | 1 secret: `{system}-client-cert` |

### 6.6 `*-subscription.bicep`

```bicep
resource subscription 'Microsoft.ApiManagement/service/subscriptions@2023-03-01-preview' = {
  parent: apimService
  name: subscriptionKeyName
  properties: {
    displayName: subscriptionKeyName
    scope: resourceId('Microsoft.ApiManagement/service/apis', apimService.name, '{system}-api')
    allowTracing: true
  }
}

output subscriptionId string = subscription.id
output subscriptionKey string = subscription.listSecrets(subscription.apiVersion).primaryKey
```

---

## 7. API Template (`*-api.template.bicep`)

### 7.1 API Resource

**REST (`type: 'http'`)** or **SOAP (`type: 'soap'`)** or **GraphQL / WebSocket** as determined from the spec.

```bicep
resource {system}Api 'Microsoft.ApiManagement/service/apis@2021-08-01' = {
  name: '${apimServiceName}/{system}-api'
  properties: {
    type: 'http'                                          // or 'soap'
    apiRevision: '1'
    apiVersion: '{version}'                               // e.g., 'v1', 'v2'
    apiVersionSetId: '${resourceId(...)}/apiVersionSets/{guid}'
    subscriptionKeyParameterNames: {
      header: 'x-api-key'
      query:  'apikey'
    }
    subscriptionRequired: false
    displayName: apiDisplayName
    serviceUrl: ''                                        // resolved by policy (outbound)
                                                          // Logic App HTTP trigger URL (inbound)
    path: apiName
    protocols: ['https']
  }
  dependsOn: []
}
```

### 7.2 Per-Operation Resource

```bicep
resource op{OperationPascalCase} 'Microsoft.ApiManagement/service/apis/operations@2021-08-01' = {
  parent: {system}Api
  name: '{operation-id-kebab-case}'
  properties: {
    displayName: '{Human Readable Name}'
    method: 'GET|POST|PATCH|PUT|DELETE'
    urlTemplate: '/path/{param}'
    templateParameters: [                                 // omit if no path params
      { name: 'param', required: true, type: 'string' }
    ]
    request: {
      queryParameters: [                                  // omit if no query params
        { name: 'filter', required: false, type: 'string' }
      ]
      headers: []
      representations: [                                  // omit for GET/DELETE
        { contentType: 'application/json' }
      ]
    }
    responses: []
  }
}
```

### 7.3 Diagnostics (mandatory)

Attach Application Insights diagnostics as a child of the API resource:

```bicep
resource diagnostics 'Microsoft.ApiManagement/service/apis/diagnostics@2021-08-01' = {
  parent: {system}Api
  name: 'applicationinsights'
  properties: {
    alwaysLog: 'allErrors'
    loggerId: apiLoggerId.{system}api.applicationinsights
    httpCorrelationProtocol: 'Legacy'
    verbosity: 'information'
    logClientIp: true
    sampling: { samplingType: 'fixed', percentage: 100 }
    frontend:  { request: { headers: [], body: { bytes: 0 } }, response: { headers: [], body: { bytes: 0 } } }
    backend:   { request: { headers: [], body: { bytes: 0 } }, response: { headers: [], body: { bytes: 0 } } }
  }
}
```

### 7.4 API-Level Policy (mandatory)

```bicep
resource apiPolicy 'Microsoft.ApiManagement/service/apis/policies@2021-08-01' = {
  parent: {system}Api
  name: 'policy'
  properties: {
    value: loadTextContent('policies/{system}api-apiPolicy.xml')
    format: 'rawxml'
  }
}
```

---

## 8. Policy Templates

### 8.1 `policies/globalServicePolicy.xml` (service level — forward-request only)

```xml
<policies>
    <inbound />
    <backend>
        <forward-request />
    </backend>
    <outbound />
</policies>
```

### 8.2 `policies/{system}api-apiPolicy.xml` — choose by auth scheme

**Outbound — API Key (header):**
```xml
<policies>
  <inbound>
    <base />
    <set-header name="{header-name}" exists-action="override">
      <value>{{{system}-api-key}}</value>
    </set-header>
    <set-backend-service backend-id="{system}-api" />
  </inbound>
  <backend><base /></backend>
  <outbound><base /></outbound>
  <on-error><base /></on-error>
</policies>
```

**Outbound — SOAP / Basic Auth:**
```xml
<policies>
  <inbound>
    <base />
    <authentication-basic username="{{{system}-username}}" password="{{{system}-password}}" />
    <set-backend-service backend-id="{system}-api" />
    <rewrite-uri template="/services/{soap-action}" />
  </inbound>
  <backend><base /></backend>
  <outbound><base /></outbound>
  <on-error><base /></on-error>
</policies>
```

**Outbound — OAuth 2.0 Client Credentials:**
```xml
<policies>
  <inbound>
    <base />
    <send-request mode="new" response-variable-name="tokenResponse" timeout="20" ignore-error="false">
      <set-url>{{${system}-token-endpoint}}</set-url>
      <set-method>POST</set-method>
      <set-header name="Content-Type" exists-action="override"><value>application/x-www-form-urlencoded</value></set-header>
      <set-body>@($"grant_type=client_credentials&client_id={{{{${system}-client-id}}}}&client_secret={{{{${system}-client-secret}}}}")</set-body>
    </send-request>
    <set-header name="Authorization" exists-action="override">
      <value>@("Bearer " + ((IResponse)context.Variables["tokenResponse"]).Body.As<JObject>()["access_token"].ToString())</value>
    </set-header>
    <set-backend-service backend-id="{system}-api" />
  </inbound>
  <backend><base /></backend>
  <outbound><base /></outbound>
  <on-error><base /></on-error>
</policies>
```

**Inbound — Subscription Key validation:**
```xml
<policies>
  <inbound>
    <base />
    <validate-azure-ad-token tenant-id="{tenant-id}" failed-validation-httpcode="401" failed-validation-error-message="Unauthorized" />
    <!-- OR subscription key check is handled by APIM natively when subscriptionRequired: true -->
  </inbound>
  <backend><base /></backend>
  <outbound><base /></outbound>
  <on-error><base /></on-error>
</policies>
```

---

## 9. Inbound API Specifics

When `apimApiType = inbound`:

- Create under `deployment/common/apim/{integration}-inbound-api/` (not `{system}-api`)
- **No** `*-backends.template.bicep` — set `serviceUrl` directly on the API resource to the Logic App HTTP trigger URL
- `serviceUrl` must be parameterized via `@appsetting('...')` in the Logic App; pass it as a Bicep parameter
- Policy must validate the caller (subscription key, JWT, or IP allowlist)
- Omit `*-backends.template.bicep` from the master module chain

---

## 10. Validation Checklist for APIM Artifacts

- [ ] API type (`inbound` / `outbound`) confirmed before generating
- [ ] OpenAPI/Postman scanned; operations confirmed with user
- [ ] Folder exists or scaffolded fresh — no overwrites of existing operations
- [ ] Unique GUID used for the version set resource name
- [ ] All named values are `secret: true` backed by KV — no inline secrets
- [ ] Backend URL comes from `backendSettings` parameter — not hardcoded
- [ ] Diagnostics child resource present on API
- [ ] API-level policy child resource present on API
- [ ] Auth scheme in policy matches what named values provide
- [ ] `subscriptionKey` output present on subscription module
