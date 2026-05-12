# Unit Test Reference

Patterns and rules for generating unit tests for every Logic App workflow. Tests live in a separate `LogicAPP.UnitTest` project that runs independently of the workflow runtime.

---

## 1. File Locations

```
LogicAPP.UnitTest/
├── Constants.cs                         ← workflow path constants (one per workflow)
├── WorkflowTestBase.cs                  ← shared base class (pre-existing, do not modify)
└── {Entity}/
    └── {Entity}Test.cs                  ← test class for this entity
```

**Rules:**
- One test class per entity / workflow
- Do **not** modify `WorkflowTestBase.cs` — it provides shared setup
- Add all new workflow constants to `Constants.cs` (safe merge — never remove existing)

---

## 2. Constants.cs Entry

```csharp
// In LogicAPP.UnitTest/Constants.cs — ADD, do not overwrite existing entries
public static string {Entity} = "wf-{direction}-{entitylowercase}-{integration}-001";
```

**Example:**
```csharp
public static string ArticleInformation = "wf-in-articleinformation-voyado-001";
public static string Order              = "wf-out-order-sap-001";
```

---

## 3. Standard Test Class Template

```csharp
[TestClass]
public class {Entity}Test : WorkflowTestBase
{
    private static readonly string workflowPath =
        Path.Combine(Constants.LOGIC_APP_BASE_PATH, Constants.{Entity}, "workflow.json");

    // ── Structural ─────────────────────────────────────────────────────────

    [TestMethod("{Entity}: No unwanted chars in workflow")]
    public void Test_NoUnwantedChars()
    {
        // Validates no @{true} or @{false} literals exist in workflow.json
        // (these cause Logic App parse failures)
        var json = File.ReadAllText(workflowPath);
        Assert.IsFalse(json.Contains("@{true}"),  "Found @{true} in workflow");
        Assert.IsFalse(json.Contains("@{false}"), "Found @{false} in workflow");
    }

    [TestMethod("{Entity}: Workflow is Stateful")]
    public void Test_WorkflowKind()
    {
        var workflow = LoadWorkflow(workflowPath);
        Assert.AreEqual("Stateful", workflow.Kind);
    }

    // ── Service Bus (inbound workflows only) ───────────────────────────────

    [TestMethod("{Entity}: ServiceBus trigger concurrency and batch size")]
    public void Test_ServiceBusTriggerConfig()
    {
        // expectedConcurrency = 25, expectedBatchSize = 5
        var trigger = LoadTrigger(workflowPath);
        Assert.AreEqual(25, trigger.RuntimeConfiguration.Concurrency.Runs,
            "Trigger concurrency must be 25");
        Assert.AreEqual(5, trigger.Inputs.MaxMessageBatchSize,
            "Trigger batch size must be 5");
    }

    [TestMethod("{Entity}: ServiceBus message lifecycle — defer, complete, dead-letter")]
    public void Test_ServiceBusMessageLifecycle()
    {
        var actions = LoadActions(workflowPath);
        Assert.IsTrue(actions.ContainsKey("deferTopicMessageV2"),   "Missing defer action");
        Assert.IsTrue(actions.ContainsKey("completeTopicMessageV2"), "Missing complete action");
        Assert.IsTrue(actions.ContainsKey("deadLetterTopicMessageV2"), "Missing dead-letter action");
    }

    // ── Error Handling ─────────────────────────────────────────────────────

    [TestMethod("{Entity}: Try-Catch-Finally scope structure present")]
    public void Test_TryCatchFinallyPresent()
    {
        var actions = LoadActions(workflowPath);
        Assert.IsTrue(actions.ContainsKey("Try_Scope"),     "Missing Try_Scope");
        Assert.IsTrue(actions.ContainsKey("Finally_Scope"), "Missing Finally_Scope");
        // Catch_Scope is inbound-only; skip assertion for outbound
    }

    [TestMethod("{Entity}: TerminateResult variable initialized")]
    public void Test_TerminateResultInitialized()
    {
        var actions = LoadActions(workflowPath);
        Assert.IsTrue(actions.ContainsKey("Initialize_TerminateResult"),
            "Missing Initialize_TerminateResult action");
    }

    // ── Referencing ────────────────────────────────────────────────────────

    [TestMethod("{Entity}: No hardcoded infrastructure names")]
    public void Test_NoHardcodedNames()
    {
        // Validates that infrastructure values use @parameters(...) not literals
        var json = File.ReadAllText(workflowPath);
        // Extend with project-specific known resource name literals if needed
        Assert.IsFalse(json.Contains("\"sbq-logmessages\""),
            "Service Bus queue name must use @parameters(), not a hardcoded string");
    }
}
```

---

## 4. Test Method Inventory

Every test class must include at minimum:

| Method | Applies To | Validates |
|---|---|---|
| `Test_NoUnwantedChars` | All | No `@{true}` / `@{false}` literals |
| `Test_WorkflowKind` | All | `kind == "Stateful"` |
| `Test_TryCatchFinallyPresent` | All | Scope structure exists |
| `Test_TerminateResultInitialized` | All | Variable initialized |
| `Test_ServiceBusTriggerConfig` | Inbound only | concurrency=25, batchSize=5 |
| `Test_ServiceBusMessageLifecycle` | Inbound only | defer + complete + dead-letter |
| `Test_NoHardcodedNames` | All | Infrastructure referenced via `@parameters(...)` |

Add entity-specific tests for any complex branching logic in the workflow business logic.

---

## 5. Safe Merge Rules

When adding tests for a new entity to an existing test project:

1. Read `Constants.cs` first — only add new entries, never remove or rename existing ones
2. Create a new folder `{Entity}/` — never modify an existing entity's test folder
3. If `{Entity}Test.cs` already exists → ask the user before overwriting
