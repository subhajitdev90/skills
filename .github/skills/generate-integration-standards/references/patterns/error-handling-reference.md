# Error Handling Reference

Cross-cutting error handling rules that apply to every workflow regardless of direction or entity. These rules are **non-negotiable** — every generated workflow must satisfy all of them.

---

## 1. Try-Catch-Finally Scope Structure

Every workflow MUST use exactly this scope topology:

```
├─ Try_Scope
│   └─ (all business logic)
├─ Catch_Scope          ← inbound workflows only
│   ├─ runAfter: Try_Scope ["FAILED", "SKIPPED", "TIMEDOUT"]
│   └─ Dead-letter the Service Bus message
└─ Finally_Scope
    ├─ runAfter: Try_Scope (ALL statuses)
    │            AND Catch_Scope (ALL statuses, if present)
    ├─ Filter_Failed  — collect failed action results from scope outputs
    ├─ Compose_Log    — build structured log message
    ├─ Upload_Log_Blob
    ├─ Send_Log_to_Queue
    └─ Terminate      — @variables('TerminateResult')
```

### runAfter Rules

| Scope | Runs After | Status Filter |
|---|---|---|
| `Catch_Scope` | `Try_Scope` | `FAILED`, `SKIPPED`, `TIMEDOUT` |
| `Finally_Scope` | `Try_Scope` | `SUCCEEDED`, `FAILED`, `SKIPPED`, `TIMEDOUT` |
| `Finally_Scope` | `Catch_Scope` (if present) | `SUCCEEDED`, `FAILED`, `SKIPPED`, `TIMEDOUT` |

---

## 2. Mandatory Variables

Initialize these two variables **before** `Try_Scope` (at workflow start):

| Variable | Type | Initial Value | Updated |
|---|---|---|---|
| `TerminateResult` | String | `"Failed"` | Set to `"Succeeded"` at the last action in `Try_Scope` |
| `BusinessKeys` | Object | `{}` | Populated inside `Try_Scope` with entity-specific identifiers |

### BusinessKeys Population

- **Inbound**: `MessageId`, `Topic`, `Subscription` + entity-specific identifiers (e.g., ArticleId, OrderId)
- **Outbound**: `EntityId`, `EntityType` + entity-specific identifiers

---

## 3. Mandatory Logging (Finally_Scope)

### Filter Failed Actions

```json
"Filter_Failed": {
    "type": "Query",
    "inputs": {
        "from": "@result('Try_Scope')",
        "where": "@equals(item()['status'], 'Failed')"
    }
}
```

### Log Message Schema

```json
{
    "azureResource": "@parameters('AzureResourceNameForLogging')",
    "businessKeys": ["@variables('BusinessKeys')"],
    "context": "@json(string(workflow()))",
    "eventId": "@{utcNow()}",
    "result": "@body('Filter_Failed')",
    "tags": "@json(parameters('{Entity}TagsForLogging'))"
}
```

### Log Delivery (both targets are mandatory)

1. **Blob storage** — upload JSON to `{entitylowercase}` container  
   Path: `LogMessage-@{workflow()['run']['name']}.json`

2. **Service Bus queue** — send reference message to `sbq-logmessages`  
   Body: blob `containerName` + `fileName`

---

## 4. Service Bus Message Lifecycle (Inbound Only)

The peek-lock lifecycle MUST follow this exact sequence:

| Step | Operation ID | Location | Purpose |
|---|---|---|---|
| 1 | `deferTopicMessageV2` | Start of `Try_Scope` | Release lock; keep message in deferred state |
| 2 | `getDeferredMessageFromTopicV2` | End of `Try_Scope` | Re-acquire deferred message |
| 3 | `completeTopicMessageV2` | End of `Try_Scope` | Acknowledge successful processing |
| 4 | `deadLetterTopicMessageV2` | Inside `Catch_Scope` | Move to DLQ on failure |

**Never** complete or dead-letter in `Finally_Scope` — lifecycle must resolve in Try or Catch.

---

## 5. Termination

The last action in every workflow MUST be a `Terminate` action in `Finally_Scope`:

```json
"Terminate": {
    "type": "Terminate",
    "inputs": {
        "runStatus": "@variables('TerminateResult')"
    },
    "runAfter": {
        "Send_Log_to_Queue": ["SUCCEEDED", "FAILED", "SKIPPED", "TIMEDOUT"]
    }
}
```

---

## 6. Foreach Concurrency

All `For_each` loops inside business logic MUST be sequential but parallel excution :

```json
"runtimeConfiguration": {
    "concurrency": {
        "repetitions": 20
    }
}
```

Parallel foreach is only permitted with an explicit justification from the HLD.
