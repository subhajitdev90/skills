# Pipeline Reference

Azure DevOps YAML pipeline scaffolding for ESB integrations. Every integration has exactly **5 pipeline files** plus optional reusable steps. All pipelines share a deployment repository that provides common templates.

---

## 1. Shared Deployment Repository

All pipelines reference a shared `esb-deployment` repository:

```yaml
resources:
  repositories:
    - repository: deployment
      type: git
      name: esb-deployment
      ref: refs/heads/release/v4.1.2
```

> Always verify the latest `release/v*.*.*` branch before scaffolding.

---

## 2. File Overview

| File | Trigger | Pool | Purpose |
|---|---|---|---|
| `variables.yml` | (included by others) | — | Pipeline variable definitions |
| `azure-pipelines.yml` | `main` + `feature/*` (infra paths only) | `Self-Hosted` | Deploys full infrastructure (Bicep, Complete mode) |
| `ci.yml` | All branches except `main` (code paths) | `ubuntu-latest` | CI: unit tests + TST Incremental deploy |
| `publish-pipelines.yml` | `main` + `feature/*` (code paths) | `Self-Hosted` | Publishes Logic App workflow zip |
| `{integration}-pipelines.yml` | (extended by others) | — | Reusable integration-specific template |
| `steps/deploy-bicep.yml` | (called explicitly) | — | Reusable step: `az deployment group create` |

---

## 3. `variables.yml`

```yaml
variables:
  resourceGroupTags: '"environment=$(suffix)" "application={integration}"'
  resourceGroup: 'rg-zm-esb-{integration}-$(suffix)'
  logicAppFolderName: 'logic-zm-esb-{integration}'
  logicAppName: 'logic-zm-esb-{integration}-$(suffix)'
  commonResourceGroupName: 'rg-zm-esb-common-$(suffix)'   # include if Key Vault needed
  keyVaultName: 'kv-zm-esb-common-$(suffix)'              # include if Key Vault needed
```

**Rules:**
- `resourceGroup` must exactly match the Bicep deployment target
- `logicAppFolderName` must match the folder name under `LogicApps/`
- `logicAppName` is used for Logic App restart post-deploy and by publish pipeline

---

## 4. `{integration}-pipelines.yml` — Reusable Integration Template

This file is the central reusable template. Both `azure-pipelines.yml` and `ci.yml` extend it.

```yaml
resources:
  repositories:
    - repository: deployment
      type: git
      name: esb-deployment
      ref: refs/heads/release/v4.1.2

parameters:
  - name: nonMainDeploy
    displayName: Deploy from a feature branch
    type: boolean
    default: false

  - name: environments
    type: object

  - name: artifactName
    type: string
    default: {integration}

  - name: createResourceGroup
    type: boolean
    default: false

  - name: postBuild
    type: jobList

extends:
  template: pipelines/stages/azure-deploy.yml@deployment
  parameters:
    artifactName: ${{ parameters.artifactName }}
    nonMainDeploy: ${{ parameters.nonMainDeploy }}
    createResourceGroup: ${{ parameters.createResourceGroup }}
    useEnvironmentParameterFiles: true
    parameterFileType: bicepparam
    environments: ${{ parameters.environments }}
    postBuild: ${{ parameters.postBuild }}

    preValidate:
      - template: pipelines/steps/find-workflows.yml@deployment
        parameters:
          logicAppFolder: LogicApps/$(logicAppFolderName)
          workflowSettingsOutputPath: {integration}/logicApp/workflows.json

    preDeploy:
      - template: pipelines/steps/list-logicapp-workflows.yml@deployment
        parameters:
          resourceGroup: "$(resourceGroup)"
          logicAppName: "$(logicAppName)"
          subscriptionId: "$(subscriptionId)"

      # Include ONLY if main.bicep requires Key Vault secrets as parameters:
      - task: AzureKeyVault@2
        inputs:
          azureSubscription: $(connectionName)
          KeyVaultName: $(keyVaultName)
          SecretsFilter: '{secret-name-1},{secret-name-2}'
          RunAsPreJob: false
        displayName: Retrieve secrets from Key Vault

    templateFiles:
      $(resourceGroup):
        - name: {integration}/main
          deploymentMode: Complete
          # Include overrideParameters only when KV secrets are required:
          overrideParameters: >
            secret1=$(secret-name-1)
            secret2=$(secret-name-2)

    postDeploy:
      - template: pipelines/steps/update-workflows-status.yml@deployment
        parameters:
          resourceGroup: "$(resourceGroup)"
          logicAppName: "$(logicAppName)"

      - task: AzureCLI@2
        displayName: Restart the logic app
        inputs:
          azureSubscription: $(connectionName)
          scriptType: 'pscore'
          scriptLocation: 'inlineScript'
          inlineScript: |
            az webapp restart --name $(logicAppName) --resource-group $(resourceGroup)
```

### Hook Explanations

| Hook | Template | Purpose |
|---|---|---|
| `preValidate` | `find-workflows.yml@deployment` | Scans `LogicApps/$(logicAppFolderName)` → writes discovered workflow names to `deployment/{integration}/logicApp/workflows.json` |
| `preDeploy` | `list-logicapp-workflows.yml@deployment` | Captures currently deployed workflows (used by update-workflows-status) |
| `preDeploy` | `AzureKeyVault@2` | Retrieves secrets needed as Bicep override parameters — **omit if not needed** |
| `postDeploy` | `update-workflows-status.yml@deployment` | Enables/disables workflows after deploy |
| `postDeploy` | `AzureCLI@2` restart | Mandatory — picks up new workflow code |

---

## 5. `azure-pipelines.yml` — Infrastructure Pipeline

Deploys full ARM/Bicep infrastructure. Fires when **infrastructure** files change, not Logic App code.

```yaml
parameters:
  - name: nonMainDeploy
    displayName: Deploy from a feature branch
    type: boolean
    default: 'true'

trigger:
  branches:
    include:
      - main
      - feature/*
  paths:
    exclude:
      - LogicApps/*
      - LogicAPP/*
      - deployment/**/publish*
      - deployment/scripts/*
      - pipelines/publish-pipelines.yml

variables:
  - template: variables.yml

pool:
  name: Self-Hosted

extends:
  template: ./{integration}-pipelines.yml
  parameters:
    nonMainDeploy: ${{ parameters.nonMainDeploy }}
    createResourceGroup: true
    postBuild: []
    environments:
      - name: esb-tst
        variableGroup: esb-ais-tst
        stageName: TST
        suffix: tst
        connectionName: sub-zm-esb-devtst
        deploymentMode: Complete
      - name: esb-acc
        variableGroup: esb-ais-acc
        stageName: ACC
        suffix: acc
        connectionName: sub-zm-esb-acc-csp
        deploymentMode: Complete
      - name: esb-prd
        variableGroup: esb-ais-prd
        stageName: PRD
        suffix: prd
        connectionName: sub-zm-esb-prd-csp
        deploymentMode: Complete
```

**Key behaviours:**
- Path **excludes** `LogicApps/*` — code changes do NOT trigger infra pipeline
- Path **excludes** `deployment/**/publish*` — publish Bicep changes don't trigger infra pipeline
- `createResourceGroup: true` — creates the RG on first deploy
- All 3 environments use **Complete** mode — removes orphaned resources

---

## 6. `ci.yml` — CI Pipeline

Deploys to TST only in Incremental mode and runs unit tests. Fires on **feature branches only**, when code changes.

```yaml
trigger:
  batch: true
  branches:
    include:
      - '*'
    exclude:
      - main
  paths:
    include:
      - LogicApps/*
      - LogicAPP/*
      - deployment/**/publish*
      - pipelines/ci.yml
      - pipelines/{integration}-pipelines.yml

pool:
  vmImage: ubuntu-latest

variables:
  - template: variables.yml

extends:
  template: ./{integration}-pipelines.yml
  parameters:
    environments:
      - name: esb-tst
        variableGroup: esb-ais-tst
        stageName: TST
        suffix: tst
        connectionName: sub-zm-esb-devtst
        deploymentMode: Incremental

    postBuild:
      - template: pipelines/jobs/run-unit-test.yml@deployment
        parameters:
          solutionname: '**/*UnitTest.sln'
          projectname: '**/*.UnitTest.csproj'
```

**Key behaviours:**
- Triggers on ALL branches EXCEPT `main`
- INCLUDES `LogicApps/*` — fires on workflow code changes
- Pool: `ubuntu-latest` (Microsoft-hosted — cheaper for CI)
- TST only, **Incremental** mode — safe for CI validation
- `postBuild` runs unit tests **after** deployment succeeds

---

## 7. `publish-pipelines.yml` — Workflow Publish Pipeline

Packages and deploys Logic App workflow code. Does NOT deploy infrastructure.

```yaml
parameters:
  - name: nonMainDeploy
    displayName: Deploy from a feature branch
    type: boolean
    default: true

trigger:
  branches:
    include:
      - main
      - feature/*
  paths:
    include:
      - LogicApps/*
      - LogicAPP/*
      - deployment/**/publish*
      - deployment/scripts/*
      - pipelines/publish-pipelines.yml

variables:
  - template: variables.yml

pool:
  name: Self-Hosted

resources:
  repositories:
    - repository: deployment
      type: git
      name: esb-deployment
      ref: refs/heads/release/v4.1.2

extends:
  template: pipelines/webapp-deploy-template.yml@deployment
  parameters:
    artifactName: {integration}
    nonMainDeploy: ${{ parameters.nonMainDeploy }}
    useEnvironmentParameterFiles: false  # true if using publish.parameters.{env}.bicepparam
    parameterFileType: bicepparam
    environments:
      - name: esb-tst
        variableGroup: esb-ais-tst
        stageName: TST
        suffix: tst
        connectionName: sub-zm-esb-devtst
        deploymentMode: Incremental
      - name: esb-acc
        variableGroup: esb-ais-acc
        stageName: ACC
        suffix: acc
        connectionName: sub-zm-esb-acc-csp
        deploymentMode: Incremental
      - name: esb-prd
        variableGroup: esb-ais-prd
        stageName: PRD
        suffix: prd
        connectionName: sub-zm-esb-prd-csp
        deploymentMode: Incremental

    templateFiles:
      $(resourceGroup):
        - name: {integration}/publish
          deploymentMode: Incremental
          overrideParameters: >
            environment=$(suffix)

    logicApps:
      - name: {integration}
        resourceName: $(BICEP_logicAppName)
        sourceFolder: $(System.DefaultWorkingDirectory)/LogicApps/logic-zm-esb-{integration}
```

**Key behaviours:**
- INCLUDES `LogicApps/*` — only fires on workflow code changes
- `webapp-deploy-template.yml@deployment` handles zip packaging + Kudu deploy
- `BICEP_logicAppName` is an output variable from `publish.bicep` declared by the deployment template
- All 3 environments use **Incremental** mode — publish is code-only
- `useEnvironmentParameterFiles: false` → single `publish.parameters.bicepparam`; `true` → per-env files

---

## 8. `steps/deploy-bicep.yml` — Reusable Bicep Step

Used when a pipeline step needs to deploy a specific Bicep file directly (not via the shared template).

```yaml
parameters:
  - name: templateName
    type: string
  - name: parameterFile
    type: string
  - name: artifactName
    type: string
  - name: resourceGroup
    type: string
  - name: connectionName
    type: string
  - name: overrideParameters
    type: string
    default: ''

steps:
  - task: AzureCLI@2
    displayName: 'Deploy template "${{ parameters.templateName }}"'
    inputs:
      azuresubscription: ${{ parameters.connectionName }}
      scriptType: pscore
      scriptLocation: inlineScript
      inlineScript: |
        az deployment group create `
          --resource-group ${{ parameters.resourceGroup }} `
          --template-file $(Pipeline.Workspace)/${{ parameters.artifactName }}/${{ parameters.templateName }} `
          --parameters $(Pipeline.Workspace)/${{ parameters.artifactName }}/${{ parameters.parameterFile }} `
          ${{ if ne(parameters.overrideParameters, '') }}--parameters ${{ parameters.overrideParameters }}
```

---

## 9. Environment & Service Connection Reference

| Environment | `suffix` | ADO Environment | Variable Group | Service Connection |
|---|---|---|---|---|
| TST | `tst` | `esb-tst` | `esb-ais-tst` | `sub-zm-esb-devtst` |
| ACC | `acc` | `esb-acc` | `esb-ais-acc` | `sub-zm-esb-acc-csp` |
| PRD | `prd` | `esb-prd` | `esb-ais-prd` | `sub-zm-esb-prd-csp` |

**Variable group variables (set per environment in `esb-ais-{env}`):**
- `subscriptionId` — Azure subscription ID for this environment
- `BICEP_logicAppName` — Logic App resource name (output from publish.bicep)

---

## 10. Pipeline → Bicep File Mapping

| Pipeline | Bicep Template | Deployment Mode |
|---|---|---|
| `azure-pipelines.yml` (infra) | `deployment/{integration}/main.bicep` | Complete |
| `ci.yml` (CI) | `deployment/{integration}/main.bicep` | Incremental |
| `publish-pipelines.yml` (code) | `deployment/{integration}/publish.bicep` | Incremental |

---

## 11. Trigger Decision Matrix

| Changed Path | `azure-pipelines.yml` | `ci.yml` | `publish-pipelines.yml` |
|---|---|---|---|
| `LogicApps/**` (workflow JSON) | ❌ excluded | ✅ feature branches | ✅ main + feature |
| `deployment/{integration}/main.bicep` | ✅ main + feature | ❌ not included | ❌ not included |
| `deployment/{integration}/publish.bicep` | ❌ excluded | ✅ feature branches | ✅ main + feature |
| `deployment/common/**` | ✅ main + feature | ❌ not included | ❌ not included |
| `Artifacts/Maps/*.xslt` (inside LogicApps) | ❌ excluded | ✅ feature branches | ✅ main + feature |
