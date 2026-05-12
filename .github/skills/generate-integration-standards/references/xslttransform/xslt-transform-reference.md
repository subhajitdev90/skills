# XSLT Transform Reference

Authoritative rules for generating and validating Azure Logic App (Standard) XSLT maps. **The mapping definition must be acquired and followed before any XSLT is generated or modified.**

---

## Section 1 — Mandatory Input: Mapping Definition

A mapping definition is required before producing or validating any `ZM{Entity}.xslt`. It defines the contract between source and target.

### 1.1 — Standard Mapping Definition Table Format

| Column | Meaning |
|---|---|
| **Level** | Nesting depth of the target field (1 = root, 2 = property) |
| **Target field** | JSON key in the output payload |
| **Source value** | XPath-style expression against the input message |
| **Examples** | Sample source data to validate against |
| **Added/Changed** | Audit marker (optional) |

### 1.2 — Acquiring the Mapping Definition

```
Priority order:
1. Attached file (e.g. {Entity}-input.json + mapping image/table)
2. Azure DevOps Wiki page containing the mapping table
3. HLD document section titled "Data Mapping" or "Field Mapping"
```

If a mapping definition is not available, **halt and ask** before generating any XSLT.

---

## Section 2 — XSLT Generation Rules

### 2.1 — Stylesheet Skeleton

Every XSLT map must follow this Azure Data Mapper skeleton exactly:

```xml
<xsl:stylesheet
  xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
  xmlns:xs="http://www.w3.org/2001/XMLSchema"
  xmlns:math="http://www.w3.org/2005/xpath-functions/math"
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xmlns:dm="http://azure.workflow.datamapper"
  xmlns:ef="http://azure.workflow.datamapper.extensions"
  xmlns="http://www.w3.org/2005/xpath-functions"
  exclude-result-prefixes="xsl xs math dm ef"
  version="3.0"
  expand-text="yes">

  <xsl:output indent="yes" media-type="text/json" method="text" omit-xml-declaration="yes"/>

  <xsl:template match="/">
    <xsl:variable name="xmlinput" select="json-to-xml(/)"/>
    <xsl:variable name="xmloutput">
      <xsl:apply-templates select="$xmlinput" mode="azure.workflow.datamapper"/>
    </xsl:variable>
    <xsl:value-of select="xml-to-json($xmloutput, map{'indent': true()})"/>
  </xsl:template>

  <xsl:template match="/" mode="azure.workflow.datamapper">
    <!-- variables and map here -->
  </xsl:template>

</xsl:stylesheet>
```

### 2.2 — Root Variable Extraction

Extract high-frequency paths into named variables at the top of the `azure.workflow.datamapper` template. Derive variable names directly from the mapping definition source paths:

```xml
<!-- Root object — key matches the top-level entity name from the mapping definition -->
<xsl:variable name="root" select="/*/*[@key='{RootObject}']"/>

<!-- Filtered array element — array item selected by a sibling Type value -->
<xsl:variable name="{filteredVar}"
  select="$root/*[@key='{ArrayField}']/*[*[@key='Type']='{TypeValue}']"/>

<!-- Nested object inside a filtered array item -->
<xsl:variable name="{nestedVar}"
  select="$root/*[@key='{ArrayField}']/*[*[@key='Type']='{TypeValue}']/*[@key='{NestedObject}']"/>
```

**Rule:** Every source path that is used by 2+ target fields must become a variable.

### 2.3 — JSON Array Traversal Rules (Critical)

`json-to-xml()` represents JSON arrays as `<array key="...">` containing unnamed `<map>` children. **Direct key access on an array returns nothing.**

| JSON structure | Correct XPath |
|---|---|
| `"Country": [{ "ISOCode": "NL" }]` | `*[@key='Country']/*[1]/*[@key='ISOCode']` |
| `"GeneralStatus": [{ "Code": "A" }]` | `*[@key='GeneralStatus']/*[1]/*[@key='Code']` |
| Typed array — filter by sibling value | `*[@key='LocationAddress']/*[*[@key='Type']='VisitingAddress']` |

**Never write** `*[@key='Country']/*[@key='ISOCode']` — the intermediate `<array>` element is unnamed and blocks the `@key` predicate.

**Decision rule:**

```
IF source path ends in an array (JSON value is [...])
  AND you want the first / only item  → append /*[1] before the property key
  AND you want a specific typed item  → use /*[*[@key='Type']='Value'] predicate
```

### 2.4 — Simple String Mapping

```xml
<string key="{targetField}">
  <xsl:value-of select="$root/*[@key='{SourceField}']"/>
</string>
```

### 2.5 — Concat Mapping

```xml
<string key="{targetField}">
  <xsl:value-of select="concat(
    ${filteredVar}/*[@key='{Part1}'],
    ' ',
    ${filteredVar}/*[@key='{Part2}'],
    ${filteredVar}/*[@key='{Part3}']
  )"/>
</string>
```

### 2.6 — Conditional Mapping (`xsl:choose`)

Use when mapping definition states "If … then … else …":

```xml
<xsl:choose>
  <xsl:when test="${nestedVar}/*[@key='{ConditionField}'] = '{Value1}'">
    <string key="{targetField}">{MappedValue1}</string>
  </xsl:when>
  <xsl:when test="${nestedVar}/*[@key='{ConditionField}'] = '{Value2}'">
    <string key="{targetField}">{MappedValue2}</string>
  </xsl:when>
  <xsl:otherwise>
    <string key="{targetField}">{DefaultValue}</string>
  </xsl:otherwise>
</xsl:choose>
```

### 2.7 — Boolean Output

```xml
<boolean key="active">true</boolean>   <!-- inside xsl:when -->
<boolean key="active">false</boolean>  <!-- inside xsl:otherwise -->
```

Do **not** use `<string>` for boolean target fields.

---

## Section 3 — Validation Procedure

Validation is **mandatory** after every XSLT generation or modification.

### Step 3.1 — Require Inputs

```
Required:
  1. Mapping definition (table or document)
  2. Sample input JSON (e.g. {Entity}-input.json)

IF either is missing → ask before proceeding
```

### Step 3.2 — Trace Each Target Field

For every row in the mapping definition, trace the source path against the sample input:

1. Identify whether the path traverses a JSON array
2. Apply array traversal rules (§2.3) if needed
3. Confirm the value matches the **Examples** column in the mapping definition

Record result per field:

| Target field | Expected (from Examples) | Traced result | Status |
|---|---|---|---|
| `{targetField}` | "{ExampleValue}" | `{RootObject}.{SourceField}` = "{ExampleValue}" | ✅ |
| `{targetField}` | "{ExampleValue}" | `{ArrayField}` is array → `/*[1]/*[@key='{Property}']` = "{ExampleValue}" | ✅ |

### Step 3.3 — Common Failure Patterns

| Symptom | Root Cause | Fix |
|---|---|---|
| Field returns empty string | Missing `/*[1]` step on JSON array | Add `/*[1]` before the property key |
| Boolean field always `false` | Array not traversed for condition check | Add `/*[1]` in the `xsl:when` test |
| `concat` produces duplicated suffix | `Number` and `NumberAddition` hold same value in sample | Expected for test data — not a bug |
| Field returns first element of wrong type | Array filter predicate is wrong | Check `*[@key='Type']` value spelling matches input exactly |

### Step 3.4 — Validation Sign-off

All target fields must have **Status = ✅** before the XSLT is accepted. Report any ❌ fields with the fix applied.

---

## Section 4 — Checklist

- [ ] Mapping definition acquired before XSLT was generated or modified
- [ ] Sample input JSON provided and used for validation
- [ ] All JSON array paths use correct `/*[1]` or typed-predicate traversal
- [ ] Every target field traced and confirmed against Examples column
- [ ] Boolean target fields use `<boolean>` element (not `<string>`)
- [ ] Conditional mappings (`xsl:choose`) cover all branches including `xsl:otherwise`
- [ ] No hardcoded values that belong in the mapping (all derived from source paths)
- [ ] File named `ZM{Entity}.xslt` and placed in `{LogicAppFolder}/Artifacts/Maps/`
