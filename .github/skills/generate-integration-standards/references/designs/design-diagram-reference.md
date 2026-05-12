# Design Diagram Reference

Component-based high-level design (HLD) diagram generation for ESB integrations using draw.io MCP server.

---

## 1 — Prerequisites

### 1.1 — `designs/` Folder

Before generating any diagram, ensure the `designs/` folder exists at the workspace root.

```
IF designs/ folder does NOT exist → create it
```

### 1.2 — Reference Diagram

First check `github/skills/generate-integration-standards/references/assets/designs` for an existing integration design reference (e.g., `integrationDesign.drawio`). If found, read its XML to use as the **style reference**.

```
IF assets/integrationDesign.drawio exists → use it as style reference
ELSE → scan designs/ for any existing .drawio file
```

If a reference is found, read its XML to extract:
- Boundary sizes, positions, and C4 `<object>` patterns
- Logic App group structure (box + icon + name + type)
- Edge label styling (`labelBackgroundColor`, numbered labels)
- Azure/Web divider pattern
- Decorative icons (subnet, resource group)

If no reference exists in either location, use the canonical patterns documented in §4 below.

### 1.3 — MCP Servers

Two MCP servers are required. Search for each tool before calling:

| Server | Tool | Purpose |
|---|---|---|
| Azure DevOps MCP | `mcp_ado_wiki_get_page_content` | Fetch HLD wiki content |
| draw.io MCP | `mcp_drawio-mcp_create_diagram` | Render diagram (accepts `xml` param only) |
| draw.io MCP | `mcp_drawio-mcp_search_shapes` | Search shape libraries by keyword |

> **Important:** `mcp_drawio-mcp_create_diagram` renders inline only — it does NOT accept a `filePath` parameter. Save the generated XML to file separately using `create_file`.

---

## 2 — Design Input Acquisition

### 2.1 — Wiki Content

Ask the user for the Azure DevOps Wiki page URL if not already available in the chat session. If the URL was provided earlier in the conversation, retrieve it from context — do not re-ask.

```
IF wiki URL available in chat context → use it directly
ELSE → ask: "Provide the Azure DevOps Wiki page URL for the technical design"
```

Fetch via ADO MCP:

```
Tool: mcp_ado_wiki_get_page_content
Params: { "wikiUrl": "<user-provided-url>" }
```

On failure: tell the user and offer to paste content manually.

### 2.2 — Extract Design Elements

Parse the wiki content to identify all components for the diagram:

| Extract | Maps To |
|---|---|
| Integration name | Diagram filename (`{integration}01.drawio`) and diagram title |
| Logic App name | LA group: box, icon, name label, type label |
| Workflow names | Workflow icons inside LA box |
| Transformations (XSLT) | XSLT icon inside LA box |
| Service Bus topics | SB Topic icon in common RG |
| Service Bus subscriptions | SB Subscription icon in common RG |
| Service Bus queues | SB Queue icon in common RG |
| Storage accounts + containers | Storage icon (voyado RG and/or common RG) |
| External systems (sFTP, SOAP, REST) | External system box in Web zone |
| APIM (if applicable) | APIM box in common RG |
| Data flow steps (numbered) | Numbered edge labels |

### 2.3 — Existing Diagram Check

```
IF designs/{integration}01.drawio exists → redesign (overwrite) with fresh wiki content
ELSE → create new diagram
```

---

## 3 — Layout Rules

These are **mandatory** layout constraints. Violating any rule produces a clumsy diagram.

### 3.1 — Canvas & Zones

| Element | Value |
|---|---|
| Canvas model | `pageWidth="900" pageHeight="1500"` |
| Azure label | `fontSize=24; fontStyle=1` — centered over Azure zone |
| Web label | `fontSize=24; fontStyle=1` — centered over Web zone |
| Azure/Web divider | Dashed vertical line separating the two zones |

### 3.2 — Logic App Box

| Rule | Constraint |
|---|---|
| Minimum width | **750px** (or wider if >3 workflow icons) |
| Minimum height | **270px** |
| Style | `rounded=1;arcSize=32;absoluteArcSize=1;strokeWidth=1.5` |
| Internal components | Workflow icons and XSLT icon placed as `parent="1"` (absolute), NOT as children of the LA group |
| Header | IoT Logic Apps icon + bold name + "Logic App" type label |
| Bottom row | Storage account + App Service Plan icons as children of `la-group` |

### 3.3 — Component Spacing

| Rule | Minimum Distance |
|---|---|
| Between workflow icons (horizontal) | **200px** center-to-center |
| Between workflow icon and XSLT icon | **200px** center-to-center |
| Between XSLT icon and next workflow icon | **200px** center-to-center |
| Workflow icon label clearance (below icon) | **60px** before any edge crosses |
| Edge label clearance from any component | **20px** |

### 3.4 — Boundary Sizing

Size boundaries to **contain all child components with padding**:

| Boundary | Width Formula | Padding |
|---|---|---|
| Integration RG | LA box width + 2 × 50px margin | 50px each side |
| VNet/Subnet (integration) | LA box width + 2 × 30px margin | 30px each side |
| Common RG | Enough for SB + Storage | 50px each side |
| VNet/Subnet (common) | Enough for Storage within common | 30px each side |

### 3.5 — Edge Routing

| Rule | Description |
|---|---|
| Orthogonal edges | All edges use `edgeStyle=orthogonalEdgeStyle` except direct horizontal connections (use `edgeStyle=none`) |
| No overlapping paths | When two edges go to the same target from different sources, route each at a **different y-level** (minimum 30px apart) |
| Waypoints | Use explicit `<Array as="points">` waypoints for orthogonal edges that must avoid components |
| Label background | `labelBackgroundColor=light-dark(#f7cfcf, #ededed)` for all numbered step labels |
| Numbering | Sequential `<b>N.</b> Description` format |
| Upward exits | For edges going from LA box to Service Bus (above), route through the top via waypoints at y < LA box top |
| Downward exits | For edges going from LA box to storage (below), route through the bottom via waypoints at y > LA box bottom |

### 3.6 — Non-Overlap Rules

These are the most critical rules to avoid visual clutter:

1. **No edge line may cross a component label** — route around using waypoints
2. **No two edge lines may share the same horizontal or vertical path** — offset by 30px minimum
3. **Edge labels must not overlap any component** — use `y` offset in `mxGeometry` if needed
4. **Workflow icon labels (below icons) must not be obscured by edges** — keep edges 60px below the icon's bottom

---

## 4 — Component Catalog

### 4.1 — C4 Boundary (Resource Group / VNet / Subnet)

```xml
<object placeholders="1" c4Name="{name}" c4Type="ContainerScopeBoundary"
        c4Application="{type}" label="..." id="{id}">
  <mxCell parent="1" style="rounded=1;fontSize=12;whiteSpace=wrap;html=1;dashed=1;
    arcSize=20;fillColor=none;strokeColor=#666666;fontColor=#333333;
    labelBackgroundColor=none;align=left;verticalAlign=bottom;
    dashPattern=8 4;metaEdit=1;rotatable=0;perimeter=rectanglePerimeter;
    absoluteArcSize=1;points=[[0.25,0,0],[0.5,0,0],[0.75,0,0],
    [1,0.25,0],[1,0.5,0],[1,0.75,0],[0.75,1,0],[0.5,1,0],
    [0.25,1,0],[0,0.75,0],[0,0.5,0],[0,0.25,0]];" vertex="1">
    <mxGeometry height="{h}" width="{w}" x="{x}" y="{y}" as="geometry" />
  </mxCell>
</object>
```

### 4.2 — Logic App Group

Consists of 5 elements in a `group`:

```xml
<!-- Group container -->
<mxCell id="la-group" parent="1" style="group" connectable="0" value="" vertex="1">
  <mxGeometry height="{h+40}" width="{w}" x="{x}" y="{y}" as="geometry" />
</mxCell>
<!-- Rounded box -->
<mxCell id="la-box" parent="la-group"
  style="rounded=1;whiteSpace=wrap;html=1;arcSize=32;absoluteArcSize=1;strokeWidth=1.5;container=0;"
  value="" vertex="1">
  <mxGeometry height="{h}" width="{w}" y="11" as="geometry" />
</mxCell>
<!-- IoT Logic Apps icon -->
<mxCell id="la-icon" parent="la-group"
  style="image;html=1;image=img/lib/azure2/internet_of_things/Logic_Apps.svg;
  spacingLeft=30;spacingBottom=30;resizable=0;" value="" vertex="1">
  <mxGeometry height="29" width="41" x="14" y="23" as="geometry" />
</mxCell>
<!-- Name label (bold, 15px) -->
<mxCell id="la-name" parent="la-group"
  style="text;html=1;fontSize=15;fontStyle=1;fontColor=#333333;resizable=0;"
  value="logic-zm-esb-{integration}-{env}" vertex="1">
  <mxGeometry height="33" width="270" x="75" y="13" as="geometry" />
</mxCell>
<!-- Type label -->
<mxCell id="la-type" parent="la-group"
  style="text;html=1;fontSize=12;fontColor=#333333;resizable=0;"
  value="Logic App" vertex="1">
  <mxGeometry height="33" width="58" x="75" y="34" as="geometry" />
</mxCell>
```

### 4.3 — Workflow Icon

```xml
<mxCell id="{id}" parent="1"
  style="image;aspect=fixed;html=1;points=[];align=center;fontSize=12;
  image=img/lib/azure2/integration/Logic_Apps.svg;"
  value="&amp;nbsp;{workflow-name}" vertex="1">
  <mxGeometry height="52" width="67" x="{x}" y="{y}" as="geometry" />
</mxCell>
```

> **Parent must be `"1"` (root)** not `la-group`. This keeps workflow icons absolutely positioned so edge routing works correctly.

### 4.4 — XSLT Icon

```xml
<mxCell id="xslt" parent="1"
  style="sketch=0;outlineConnect=0;fontColor=#232F3E;gradientColor=none;
  fillColor=#232F3D;strokeColor=none;verticalLabelPosition=bottom;
  verticalAlign=top;align=center;html=1;fontSize=12;aspect=fixed;
  pointerEvents=1;shape=mxgraph.aws4.json_script;"
  value="XSLT" vertex="1">
  <mxGeometry height="40" width="29" x="{x}" y="{y}" as="geometry" />
</mxCell>
```

### 4.5 — Service Bus (Topic / Queue)

```xml
<mxCell id="{id}" parent="1"
  style="image;aspect=fixed;html=1;points=[];align=center;fontSize=12;
  image=img/lib/azure2/integration/Service_Bus.svg;"
  value="sb-zm-esb-common-{env}&#xa;&#xa;&lt;b&gt;{Type}&lt;/b&gt;&#xa;{resource-name}"
  vertex="1">
  <mxGeometry height="50" width="56.67" x="{x}" y="{y}" as="geometry" />
</mxCell>
```

### 4.6 — Service Bus Subscription

```xml
<mxCell id="{id}" parent="1"
  style="image;sketch=0;aspect=fixed;html=1;points=[];align=center;fontSize=12;
  image=img/lib/mscae/Service_Bus.svg;"
  value="sb-zm-esb-common-{env}&#xa;&#xa;&lt;b&gt;Subscription&lt;/b&gt;&#xa;{subscription-name}"
  vertex="1">
  <mxGeometry height="50" width="50" x="{x}" y="{y}" as="geometry" />
</mxCell>
```

### 4.7 — Storage Account

```xml
<mxCell id="{id}" parent="1"
  style="image;aspect=fixed;html=1;points=[];align=center;fontSize=12;
  image=img/lib/azure2/storage/Storage_Accounts.svg;"
  value="{storage-name}&#xa;&#xa;&lt;b&gt;Containers&lt;/b&gt;&#xa;{container1}&#xa;{container2}"
  vertex="1">
  <mxGeometry height="42" width="52.5" x="{x}" y="{y}" as="geometry" />
</mxCell>
```

### 4.8 — APIM Box (if applicable)

```xml
<mxCell id="apim-box" parent="1"
  style="rounded=0;whiteSpace=wrap;html=1;labelPosition=center;
  verticalLabelPosition=middle;align=center;verticalAlign=middle;"
  value="&lt;b&gt;apim-zm-esb-common-{env}&lt;/b&gt;&lt;br&gt;Api Management"
  vertex="1">
  <mxGeometry height="300" width="120" x="{x}" y="{y}" as="geometry" />
</mxCell>
```

### 4.9 — External System

```xml
<mxCell id="{id}" parent="1"
  style="rounded=1;whiteSpace=wrap;html=1;"
  value="{SystemName}&#xa;({protocol})" vertex="1">
  <mxGeometry height="80" width="110" x="{x}" y="{y}" as="geometry" />
</mxCell>
```

### 4.10 — Private Endpoints Group

```xml
<mxCell id="pe-group" parent="1" style="group" connectable="0" value="" vertex="1">
  <mxGeometry height="70" width="166" x="{x}" y="{y}" as="geometry" />
</mxCell>
<!-- NIC icon + label -->
<mxCell id="pe-nic-icon" parent="pe-group"
  style="image;aspect=fixed;html=1;image=img/lib/azure2/networking/Network_Interfaces.svg;"
  value="" vertex="1">
  <mxGeometry height="20" width="22.67" x="3" y="5" as="geometry" />
</mxCell>
<mxCell id="pe-nic-label" parent="pe-group"
  style="text;html=1;whiteSpace=wrap;" value="network interfaces" vertex="1">
  <mxGeometry height="30" width="140" x="16" as="geometry" />
</mxCell>
<!-- PE icon + label -->
<mxCell id="pe-icon" parent="pe-group"
  style="image;aspect=fixed;html=1;image=img/lib/azure2/other/Private_Endpoints.svg;"
  value="" vertex="1">
  <mxGeometry height="24.68" width="25.95" x="2" y="28" as="geometry" />
</mxCell>
<mxCell id="pe-label" parent="pe-group"
  style="text;whiteSpace=wrap;html=1;" value="private endpoints" vertex="1">
  <mxGeometry height="40" width="130" x="36" y="27" as="geometry" />
</mxCell>
```

### 4.11 — Numbered Edge

```xml
<mxCell id="{id}" parent="1"
  style="edgeStyle=orthogonalEdgeStyle;rounded=0;orthogonalLoop=1;
  jettySize=auto;html=1;labelBackgroundColor=light-dark(#f7cfcf, #ededed);"
  value="&lt;b&gt;{N}.&lt;/b&gt; {description}" edge="1"
  source="{source-id}" target="{target-id}">
  <mxGeometry relative="1" as="geometry">
    <Array as="points">
      <!-- Add waypoints here to avoid component overlap -->
    </Array>
  </mxGeometry>
</mxCell>
```

### 4.12 — Decorative Icons

Place at the bottom-right corner of each boundary:

- **Subnet icon:** `image=img/lib/azure2/networking/Subnet.svg` (20×33.4)
- **Resource Group icon:** `image=img/lib/azure2/general/Resource_Groups.svg` (30×31.88)

---

## 5 — Generation Workflow

### Step 5.1 — Shape Discovery

Use `mcp_drawio-mcp_search_shapes` to confirm available shapes for any non-standard components (e.g., FTP, Scheduler, specific Azure services).

### Step 5.2 — Build XML

Assemble the full `<mxfile>` XML using the component catalog (§4), applying all layout rules (§3):

1. Start with `<mxfile>` → `<diagram>` → `<mxGraphModel>` → `<root>` wrapper
2. Add zone labels and divider
3. Add C4 boundaries (RG, VNet/Subnet) — sized per §3.4
4. Add Logic App group per §4.2
5. Place workflow icons and XSLT with ≥200px spacing per §3.3
6. Add Service Bus, Storage, external system components
7. Add Private Endpoints group and PE divider line
8. Add decorative icons
9. Add **all edges** with explicit waypoints per §3.5 and non-overlap rules per §3.6

### Step 5.3 — Render and Save

```
1. Call mcp_drawio-mcp_create_diagram with { xml: "<full-xml>" }
2. Save XML to designs/{integration}01.drawio via create_file (new) or write (overwrite)
```

### Step 5.4 — Validation Checklist

After generating, verify mentally:

- [ ] All components from the wiki HLD are represented
- [ ] LA box width ≥ 750px
- [ ] Component spacing ≥ 200px horizontally
- [ ] No two edges share the same routing path
- [ ] Edge labels don't overlap any component
- [ ] All numbered step labels match the wiki flow description
- [ ] Boundary boxes contain all their child components with padding
- [ ] External systems are in the Web zone (right of divider)

---

## 6 — Naming Conventions

| Artifact | Pattern | Example |
|---|---|---|
| Diagram file | `designs/{integration}01.drawio` | `designs/voyado01.drawio` |
| Diagram name | `{Integration} {Entity}` | `Voyado Article Information` |
| Diagram id | `{integration}-{entity-kebab}` | `voyado-article-info` |
