---
name: usecvislib
version: "1.8"
description: Expert guidance for generating security visualizations with the USecVisLib library ecosystem
---

# USecVisLib Security Visualization Skill

Expert guidance for generating security visualizations with the USecVisLib library ecosystem.

---

## 1. Visualization Selection Guide

Match the security question to the right visualization type and tools.

| Security Question | Visualization Type | Primary Tool | Analysis Tools |
|---|---|---|---|
| What are the attack paths to a target? | Attack Tree | `generate_attack_tree` | `validate_attack_tree`, `get_attack_tree_stats`, `build_attack_tree_from_spec` |
| How do attackers traverse the network? | Attack Graph | `generate_attack_graph` | `validate_attack_graph`, `get_attack_graph_stats`, `find_attack_paths`, `analyze_critical_nodes`, `find_chokepoints`, `analyze_centrality` |
| What threats exist in data flows? | Threat Model (DFD) | `generate_threat_model` | `validate_threat_model`, `analyze_stride_threats`, `get_threat_model_stats` |
| What does the binary look like inside? | Binary Analysis | `analyze_binary_entropy` | `analyze_binary_distribution`, `analyze_binary_heatmap`, `analyze_binary_digraph`, `analyze_binary_all`, `get_binary_stats` |
| What's the cloud architecture? | Cloud Diagram | `generate_cloud_diagram` | `validate_cloud_diagram`, `get_cloud_diagram_stats`, `search_cloud_icons`, `list_cloud_providers`, `list_cloud_icons` |
| Where are trust boundary violations? | Privilege Gradient | `generate_privilege_gradient` | `validate_privilege_gradient`, `get_privilege_gradient_stats`, `detect_privilege_inversions`, `analyze_zone_influence` |
| What's the system architecture? | Component Diagram | `generate_component_diagram` | `validate_component_diagram`, `get_component_diagram_stats` |
| How do modules depend on each other? | Dependency Graph | `generate_dependency_graph` | `validate_dependency_graph`, `get_dependency_graph_stats` |
| Custom topology or flowchart? | Custom Diagram | `generate_custom_diagram` | `validate_custom_diagram`, `get_custom_diagram_stats`, `list_shapes` |
| Where are our detection and mitigation gaps? | Kill Chain / MITRE ATT&CK | `generate_kill_chain` | `validate_kill_chain`, `get_kill_chain_stats`, `analyze_kill_chain_coverage` |
| What happened during the incident, and when? | Incident Timeline | `generate_incident_timeline` | `validate_incident_timeline`, `get_incident_timeline_stats` |
| Which dependencies expose us to known CVEs? | Vulnerability Dependency Tree | `generate_vuln_tree` | `validate_vuln_tree`, `get_vuln_tree_stats` |
| How hardened is each binary, or covered each system? (scorecards, control coverage) | Matrix / Scorecard | `generate_matrix` | `validate_matrix`, `get_matrix_stats` |
| Is this binary packed? Which sections look compressed or encrypted? | Section Map (entropy you measured) | `generate_section_map` | `validate_section_map`, `get_section_map_stats` |
| How does this function branch? Can the code reach `memcpy` / `system` without passing the check? | Control Flow Graph (blocks or call graph; radare2 / rizin / Ghidra) | `generate_control_flow` | `import_control_flow`, `validate_control_flow`, `get_control_flow_stats`, `find_control_flow_paths` |
| What can go wrong in our agentic AI system? | MAESTRO Threat Model | `generate_maestro_threat_model` | `validate_maestro_threat_model`, `get_maestro_stats`, `export_maestro` |
| What changed since the last assessment (or between two builds)? | Drift picture (attack graph, privilege gradient or control flow graph) | `render_drift` | `compare_visualizations` |
| How did it evolve over several snapshots? | Series diff (any file-based type) | `compare_series` | `render_drift` for one step |
| How did our metrics move over time (hosts, findings by severity, exploitable paths)? | Trend Chart | `generate_trend_chart` | `validate_trend_chart`, `get_trend_stats` |
| Share a picture people can explore (click, search, filter) | Interactive HTML page (any SVG-engine type) | the type's `generate_*` with `format="html"`, `render_engine="svg"` | `get_interactive_model` |
| Which elements of this picture match X (no detection, reach the DB, STRIDE "I")? | Interactive model (any SVG-engine type) | `get_interactive_model` | the type's `validate_*` / `*_stats` |

**Additional tools**: `render_mermaid` (render Mermaid syntax to image), `convert_to_mermaid`, `calculate_cvss_score`, `detect_config_type`, `export_data`, `generate_report`, `batch_process`, `compare_visualizations`, `generate_engagement` / `validate_engagement` (several pictures of one assessment, linked), `generate_html_report` (a picture with findings, banner and redaction). See [REFERENCE.md](REFERENCE.md) for the complete 84-tool catalog with parameters and return types.

To see what each type looks like before choosing, browse the **[render gallery](https://vulnex.github.io/usecvislib-gallery/)**: every bundled template rendered with every engine, view and style preset.

---

## 2. Configuration Best Practices

### Attack Trees

Structure: hierarchical goal decomposition with AND/OR gates.

- **Root**: Single top-level attacker goal
- **Sub-goals**: 3-5 levels of decomposition (depth 3-5 optimal)
- **Gates**: Use AND for multi-step attacks, OR for alternatives
- **Leaves**: Attach CVSS scores for quantitative risk
- **Config keys**: `tree` (name, root, params), `nodes` (styling), `edges` (connections with labels)
- **Optional fields**: `params.rankdir` (layout direction), node `fontcolor`, `style`, `penwidth`

```json
{
  "tree": {"name": "...", "root": "Root Goal", "params": {"rankdir": "TB"}},
  "nodes": {
    "Root Goal": {"shape": "oval", "fillcolor": "#e74c3c"},
    "Sub Goal": {"fillcolor": "#3498db", "cvss": 7.5}
  },
  "edges": {"Root Goal": [{"to": "Sub Goal", "label": "OR"}]}
}
```

See [examples/attack_tree_web_app.json](examples/attack_tree_web_app.json) for a full web application attack tree.

### Attack Graphs

Structure: network topology with hosts, vulnerabilities, exploits.

- **Hosts**: Include IP addresses and zone assignments (external/dmz/internal)
- **Vulnerabilities**: Link to specific hosts, include CVE IDs and CVSS scores
- **Exploits**: Define preconditions (vulnerabilities) and postconditions (privileges)
- **Services**: Map to hosts with port/protocol
- **Config keys**: `graph`, `hosts`, `vulnerabilities`, `exploits`
- **Optional fields**: `privileges` (privilege definitions), `services` (port/protocol mappings per host), `network_edges` (explicit network topology links between hosts)
- **Large networks**: `generate_attack_graph(group_by="zone")` clusters hosts by a host field (or a host's own `group`; `ip/24` groups by network). `collapse="all"`, `"auto"` (with `max_nodes`, default 300) or a list of group ids folds groups into one summary card with member and finding counts; merged edges read `×N`. `get_attack_graph_stats(group_by=...)` returns per-group counts
- **Hypotheses**: mark an exploit or network edge `inferred = true` (or `confidence = "hypothesis"`) when it is suspected, not observed; it is drawn dashed and faded
- **Several tools agree**: `sources = ["nuclei", "nessus"]` (or `source_count = 2`) on any host, vulnerability, privilege, service or exploit adds a "confirmed by N sources" mark

*Note: IP addresses in examples are fictional (RFC 1918 private ranges) and for illustration only.*

```json
{
  "graph": {"name": "..."},
  "hosts": [
    {"id": "web", "label": "Web Server", "ip": "10.0.1.10", "zone": "dmz"},
    {"id": "app", "label": "App Server", "ip": "10.0.2.20", "zone": "internal"},
    {"id": "db", "label": "Database", "ip": "10.0.2.30", "zone": "internal"}
  ],
  "vulnerabilities": [
    {"id": "v1", "label": "RCE - CVE-2024-1234", "cvss": 9.8, "affected_host": "web"},
    {"id": "v2", "label": "SQLi - CVE-2024-5678", "cvss": 8.6, "affected_host": "app"}
  ],
  "privileges": [
    {"id": "priv_web_shell", "label": "Web Shell", "host": "web", "level": "user"},
    {"id": "priv_db_read", "label": "DB Read", "host": "db", "level": "user"}
  ],
  "services": [
    {"id": "s1", "host": "web", "port": 443, "protocol": "https"},
    {"id": "s2", "host": "app", "port": 8080, "protocol": "http"}
  ],
  "exploits": [
    {"id": "e1", "label": "Exploit RCE", "preconditions": ["v1"], "postconditions": ["priv_web_shell"]},
    {"id": "e2", "label": "Exploit SQLi", "preconditions": ["v2", "priv_web_shell"], "postconditions": ["priv_db_read"]}
  ],
  "network_edges": [
    {"from": "web", "to": "app", "label": "HTTP 8080"},
    {"from": "app", "to": "db", "label": "SQL 3306"}
  ]
}
```

See [examples/attack_graph_network.json](examples/attack_graph_network.json) for a full network topology example.

### Threat Models

Structure: Data Flow Diagram with STRIDE analysis.

- **Format**: Dict-of-dicts (not lists) for processes, datastores, externals, dataflows
- **Processes**: Include `sanitizesInput`, `hasAccessControl` boolean properties
- **Datastores**: Include `isEncrypted`, `storesPII` properties
- **Dataflows**: Must reference valid `from`/`to` element IDs, include `isEncrypted`
- **Boundaries**: Group elements into trust zones
- **Config keys**: `model`, `processes`, `datastores`, `externals`, `dataflows`
- **Optional fields**: `boundaries` (trust zone groupings that cluster elements visually)

```json
{
  "model": {"name": "...", "description": "..."},
  "processes": {"web_app": {"label": "Web App", "sanitizesInput": true}},
  "datastores": {"db": {"label": "Database", "isEncrypted": true}},
  "externals": {"user": {"label": "User", "isTrusted": true}},
  "dataflows": {"f1": {"from": "user", "to": "web_app", "isEncrypted": true}}
}
```

See [examples/threat_model_microservice.json](examples/threat_model_microservice.json) for a full microservice DFD.

### Binary Analysis

Pipeline: entropy -> distribution -> heatmap -> digraph for triage.

- **Input**: Path to binary file on disk; every tool takes an optional `style` (`bv_*`, e.g. `bv_dark`)
- **Entropy**: Reveals packed/encrypted sections (high entropy regions)
- **Distribution**: Shows byte frequency patterns
- **Heatmap**: 2D visualization of byte patterns across file offset
- **Digraph**: `analyze_binary_digraph` plots how often byte B follows byte A (256x256, log scale). Machine code, ASCII text (a dense block in the printable square), UTF-16, compressed and encrypted data (uniform) each leave a distinct pattern, so it is the quickest format-recognition view
- **All-in-one**: `analyze_binary_all` returns all five charts (adding the wind rose, a polar histogram of byte values), one entry per chart

See [examples/binary_analysis_sample.json](examples/binary_analysis_sample.json) for a workflow config showing the analysis pipeline.

### Cloud Diagrams

Structure: nodes with provider icons, edges, optional clusters.

- **Providers**: AWS, GCP, Azure, etc. (use `list_cloud_providers` to discover)
- **Icons**: Provider-specific icon paths (use `search_cloud_icons` or `list_cloud_icons`)
- **Clusters**: Group nodes by VPC, subnet or region. A cluster holds its own node objects (not ID references), and clusters do not nest
- **Direction**: TB (top-bottom), LR (left-right)
- **Config keys**: `diagram`, `nodes` (with `icon` field), `edges`
- **Optional fields**: `clusters` (each with `id`, `label` and a `nodes` list of full node objects)

```json
{
  "diagram": {"title": "...", "direction": "TB"},
  "nodes": [{"id": "users", "icon": "aws.general.Users", "label": "Users"}],
  "clusters": [
    {"id": "public", "label": "Public Subnet",
     "nodes": [{"id": "lb", "icon": "aws.network.ELB", "label": "Load Balancer"}]}
  ],
  "edges": [{"from": "users", "to": "lb", "label": "HTTPS"}]
}
```

See [examples/cloud_aws_three_tier.json](examples/cloud_aws_three_tier.json) for a full AWS three-tier architecture.

### Privilege Gradient

Structure: trust zones with components and cross-zone influences.

- **Zones**: Give each a `trust_level` (0 = untrusted, higher = more trusted). The field is `trust_level`, not `level`: a zone without it sits at 0, and no inversion is found
- **Components**: Assign each to a zone
- **Influences**: Cross-zone data flows (from/to component IDs, optional `type`: `data`, `feedback`, `resource`, `control`)
- **Inversions**: `detect_privilege_inversions` finds influences from a lower-trust zone into a higher-trust one; severity follows the trust gap (1 medium, 2 high, 3+ critical)
- **Large estates**: `group_by="role"` (a component field, or a component's own `group`) groups components inside their zone (ids `<zone>/<value>`); `collapse` and `max_nodes` fold groups into summary cards that count members and inversions. `keep="inversions"` or `keep_ids=[...]` keeps chosen components drawn next to their collapsed group
- **Config keys**: `gradient`, `zones`, `components`, `influences`

```json
{
  "gradient": {"name": "...", "description": "..."},
  "zones": {
    "external": {"label": "External", "trust_level": 0},
    "dmz": {"label": "DMZ", "trust_level": 1}
  },
  "components": {
    "cdn": {"label": "CDN", "zone": "external"},
    "web_app": {"label": "Web App", "zone": "dmz"}
  },
  "influences": [{"from": "cdn", "to": "web_app", "label": "HTTPS"}]
}
```

See [examples/privilege_gradient_web.json](examples/privilege_gradient_web.json) for a full web application privilege gradient.

### Component Diagrams

Structure: ordered layers, each holding its components, plus typed connections.

- **Layers**: A list, drawn top to bottom by `order`; each layer lists its own `components`
- **Components**: `id`, `name`, `type` (frontend, service, database, cache, storage, queue, external_service, cli) and optional `tech`
- **Connections**: `from`/`to` component IDs with a `style`: sync, async, bidirectional or event
- **Validation**: `validate_component_diagram` reports undefined components, unknown types and styles
- **Config keys**: `title`, `layers`, `connections`

```json
{
  "title": "Three-Tier Web Application",
  "layers": [
    {"name": "Presentation", "order": 1,
     "components": [{"id": "web_ui", "name": "Web UI", "type": "frontend", "tech": "React"}]},
    {"name": "Business Logic", "order": 2,
     "components": [{"id": "api", "name": "API Server", "type": "service"}]}
  ],
  "connections": [
    {"from": "web_ui", "to": "api", "label": "REST", "style": "sync"}
  ]
}
```

See [examples/component_diagram_layered.json](examples/component_diagram_layered.json) for a full three-tier example.

### Dependency Graphs

Structure: modules with dependency relationships and metadata.

- **Modules**: A list of `id`, `name`, optional `group` (drawn as a cluster), `sloc` (node size) and `version`; mark third-party modules `external`
- **Dependencies**: `from`/`to` module IDs with a `type` (e.g. import, framework, runtime) and optional `weight` (light, medium, heavy)
- **Cycles**: List known cycles under `circular`; they are highlighted
- **Stats**: `get_dependency_graph_stats` returns module count, edge count, and connectivity metrics
- **Config keys**: `title`, `modules`, `dependencies`, optional `circular`

```json
{
  "title": "...",
  "modules": [
    {"id": "core", "name": "Core Library", "group": "app", "sloc": 2400},
    {"id": "api", "name": "API Layer", "group": "app", "sloc": 1800}
  ],
  "dependencies": [
    {"from": "api", "to": "core", "type": "import", "weight": "heavy"}
  ]
}
```

See [examples/dependency_graph_modules.json](examples/dependency_graph_modules.json) for a full multi-module example.

### Custom Diagrams

Structure: a schema of node and edge types, then typed nodes and edges, with optional clusters.

- **Schema**: `schema.nodes.<type>` sets `shape` (rectangle, ellipse, diamond, cylinder, parallelogram, note, and 100+ more via `list_shapes`), `style` (fillcolor, fontcolor), `required_fields` and `label_template`; `schema.edges.<type>` sets `style`, `color` and `label_field`
- **Nodes**: A list of `id`, `type` (a schema node type) and the fields the type requires
- **Edges**: A list of `from`, `to`, `type` (a schema edge type) and optional `label`
- **Clusters**: `id`, `label`, `nodes` (IDs) and optional `parent` for nesting
- **Layout**: `diagram.layout` (hierarchical, swimlane, force, circular, grid, radial, compact, sfdp) and `direction` (TB, BT, LR, RL)
- **Validation**: `validate_custom_diagram` checks nodes against the schema and edge references
- **Config keys**: `diagram`, `schema`, `nodes`, `edges`, optional `clusters`

```json
{
  "diagram": {"title": "...", "layout": "hierarchical", "direction": "TB"},
  "schema": {
    "nodes": {
      "step": {"shape": "rectangle", "required_fields": ["name"],
               "style": {"fillcolor": "#3498DB", "fontcolor": "white"}, "label_template": "{name}"},
      "decision": {"shape": "diamond", "required_fields": ["name"],
                   "style": {"fillcolor": "#F39C12", "fontcolor": "white"}, "label_template": "{name}"}
    },
    "edges": {"flow": {"style": "solid", "color": "#333333", "label_field": "label"}}
  },
  "nodes": [
    {"id": "triage", "type": "step", "name": "Triage"},
    {"id": "critical", "type": "decision", "name": "Critical?"}
  ],
  "edges": [{"from": "triage", "to": "critical", "type": "flow", "label": "classified"}],
  "clusters": [{"id": "detect", "label": "Detection", "nodes": ["triage", "critical"]}]
}
```

See [examples/custom_diagram_flowchart.json](examples/custom_diagram_flowchart.json) for a full incident response flowchart.

### Kill Chains / MITRE ATT&CK

Structure: techniques placed in phase columns, colored by detection and mitigation coverage.

- **Framework**: `kill_chain` (Lockheed Martin's 7 phases), `attack` (MITRE ATT&CK tactics), `atlas` (MITRE ATLAS tactics, for attacks on AI/ML systems) or `custom` with your own `phases` list
- **Hypotheses**: `inferred = true` (or `confidence = "hypothesis"`) on a technique you suspect but have not observed; it keeps its coverage color but is drawn faded and dashed, and `get_kill_chain_stats` counts it under `inferred_techniques`
- **Techniques**: Keyed by ID (e.g. `T1566.001`) with `name`, `phase`, `severity`, `detected`, `mitigated`, and optional `detection`/`mitigation` notes
- **Incidents**: Ordered technique IDs per incident draw the attack path across phases
- **Gaps**: `analyze_kill_chain_coverage` lists undetected, unmitigated and critical-gap techniques; `get_kill_chain_stats` returns coverage percentages
- **Honesty rule**: Mark a technique `detected` only if an alert would fire today
- **Other meanings of "detected"**: when the techniques are those a sample or a run was *seen using* rather than a defender's coverage, set `killchain.legend` (e.g. `{"detected": "observed", "full": "observed, mitigated", "partial": "observed", "none": "not observed", "chip_detected": "O"}`): the legend, chips, details, filter and report then say "observed" instead of implying a defensive assessment
- **Config keys**: `killchain`, `techniques`, optional `incidents`

```json
{
  "killchain": {"name": "...", "framework": "custom", "phases": ["Access", "Collection", "Exfiltration"]},
  "techniques": {
    "IN-01": {"name": "Valid Accounts", "phase": "Access", "severity": "high", "detected": true, "mitigated": false}
  },
  "incidents": [{"id": "INC-1", "name": "...", "techniques": ["IN-01"]}]
}
```

See [examples/kill_chain_apt_intrusion.json](examples/kill_chain_apt_intrusion.json) for a full APT intrusion mapped to ATT&CK.

### Incident Timelines

Structure: timestamped events in lanes, with response-phase bands.

- **Events**: ISO-8601 `timestamp`, `title`, `severity` (critical, high, medium, low, info), `lane` (actor or system); optional `duration` (e.g. `"45m"`), `technique` (ATT&CK ID) and `source`
- **Phases**: Bands with `name`, `start`, `end`, `color`. Phase names containing "detect", "contain" and "recover"/"eradicat"/"resolution" give `time_to_detect`, `time_to_contain` and `time_to_resolve`, measured from the first event
- **Modes**: `swimlane` (lanes), `gantt` (overlap), `vertical` (report-friendly), `compact` (dense)
- **Lanes**: Keep to 3-6 actors or systems
- **Short runs** (a program run of milliseconds to minutes): on the clock axis every event reads `10:00`. Pass `axis="relative"` (ticks on offsets from the first event: `+0 ms`, `+200 ms`, `+5 s`) or, for bursts milliseconds apart within minutes, `axis="ordinal"` (one slot per event in order; SVG engine). `time_format` sets the labels: `clock`, `relative` (`+0.42 s`), `none` or a strftime pattern. Put the process or actor in `lane`, not in the title
- **Linking back**: an event's `attrs` (e.g. `{"data-record": "evt-1"}`) are written onto the drawn event, so a page embedding the SVG can open the record on click
- **Config keys**: `incident` (optional `axis`, `time_format`), `events`, optional `phases`

```json
{
  "incident": {"name": "...", "id": "INC-2026-0088"},
  "phases": [{"name": "Detection", "start": "2026-02-03T14:00:00Z", "end": "2026-02-03T14:45:00Z"}],
  "events": [
    {"id": "E1", "timestamp": "2026-02-03T13:10:00Z", "title": "Phishing link clicked",
     "severity": "high", "lane": "Finance User", "technique": "T1566.002"}
  ]
}
```

See [examples/incident_timeline_ransomware.json](examples/incident_timeline_ransomware.json) for a full ransomware incident.

### Vulnerability Dependency Trees

Structure: package dependency tree with CVEs attached to the affected packages.

- **Dependencies**: Keyed by package ID with `name`, `version`, `direct` and the list of package IDs it depends on
- **Vulnerabilities**: Per package: `id` (CVE/GHSA), `severity`, `cvss`, `fixed_version`, `exploited` (known exploited) and `cwe`. SCA output from OSV-Scanner, Grype or npm audit maps onto these fields
- **Roots**: `root_packages`, or inferred as the packages nothing depends on
- **Modes**: `tree` (everything), `vulnerable_only` (paths to any CVE), `critical_path` (paths to high and critical CVEs; best for reports)
- **Prioritize**: `get_vuln_tree_stats` returns exposed roots, exploited CVEs, max CVSS and the fixed versions to upgrade to
- **Config keys**: `vulntree`, `dependencies`

```json
{
  "vulntree": {"name": "...", "root_packages": ["app"]},
  "dependencies": {
    "app": {"name": "app", "version": "1.0.0", "direct": true, "dependencies": ["log4j-core"]},
    "log4j-core": {"name": "log4j-core", "version": "2.14.1", "dependencies": [],
      "vulnerabilities": [{"id": "CVE-2021-44228", "severity": "critical", "cvss": 10.0,
                           "fixed_version": "2.17.1", "exploited": true}]}
  }
}
```

See [examples/vuln_tree_log4shell.json](examples/vuln_tree_log4shell.json) for a full Log4Shell exposure.

### MAESTRO (Agentic AI Threat Models)

Structure: agents and assets mapped onto MAESTRO's 7 layers, with threats from a built-in catalog.

- **Layers**: foundation-models, data-operations, agent-frameworks, infrastructure, observability, security, agent-ecosystem
- **Patterns**: `architecture.patterns` (e.g. single-agent, multi-agent, task-oriented) add pattern-specific threats
- **Agents**: `id`, `name`, `type`, `autonomy`, the `layers` each one touches, and its `tools`
- **Assets**: `id`, `name`, `layer`, `sensitivity`, optional `owner_agent`
- **Threats**: `catalog.mode = "auto"` populates them (tagged with MITRE ATT&CK, OWASP and NIST AI RMF); override catalog entries in `threats` with `target`, `severity`, `status` (identified, in-progress, mitigated, accepted, not-applicable) and `mitigations`
- **Views**: `layered` (the 7-layer stack), `graph` (agents and cross-layer attack chains), `heatmap` (layer x severity)
- **Hand-off**: `export_maestro` converts the model to a STRIDE threat model, attack graph or privilege gradient config
- **Config keys**: `meta`, `architecture`, `agents`, `assets`, optional `threats`, `mitigations`, `catalog`

```json
{
  "meta": {"name": "...", "owner": "Security Team"},
  "architecture": {"patterns": ["single-agent", "task-oriented"]},
  "agents": [{"id": "support_agent", "name": "Support Agent", "type": "task-oriented", "autonomy": "reactive",
              "layers": ["foundation-models", "data-operations", "agent-frameworks"], "tools": ["kb-retrieval"]}],
  "assets": [{"id": "kb", "name": "Knowledge Base", "layer": "data-operations", "sensitivity": "medium"}],
  "catalog": {"mode": "auto"}
}
```

See [examples/maestro_multi_agent_support.json](examples/maestro_multi_agent_support.json) for a full multi-agent customer support system.

### Matrix / Scorecard

Structure: rows by columns, each cell in one of a few named states with its own color. Always drawn by the SVG engine (no `dot`).

- **States**: omit `states` for the hardening-scorecard set (present, partial, absent, unknown, `na` shown "n/a"; cells may say `"n/a"`), or define your own best to worst with `label`, `color` and optional `text_color`
- **Cells**: a state string, or `{"state", "tooltip", "attrs"}`. Columns default to the rows' cells in first-seen order; give `matrix.columns` to fix the order, `column_labels` / `column_tooltips` for headers
- **Missing cells**: `default_state` fills cells a row leaves out (e.g. `"na"`); otherwise they are drawn empty
- **Findings**: `worst_state` (default: the last state that is not unknown or n/a) is what `get_matrix_stats` counts (`weakest_columns`) and the HTML report lists
- **Wide grids**: long column headers turn -45 degrees automatically; `cell_text = "letter"` gives compact single-letter cells
- **Config keys**: `matrix`, optional `states`, `rows`

```json
{
  "matrix": {"name": "Hardening scorecard", "row_header": "binary", "default_state": "na",
             "column_labels": {"pie": "PIE", "nx": "NX"}},
  "rows": [{"id": "bin-1", "label": "agent (x86_64)",
            "cells": {"pie": {"state": "present", "tooltip": "ET_DYN"}, "nx": "absent"}}]
}
```

See [examples/matrix_hardening_scorecard.json](examples/matrix_hardening_scorecard.json) for a full scorecard.

### Section Maps

Structure: one row per section or load segment of a binary, with an entropy bar (0-8 bits/byte) colored by band, under a verdict line. **You supply the entropy** (from your own analysis tool or sandbox); the library never reads the binary. SVG engine only; no CLI mode.

- **Regions**: `name`, `kind` (`section`, or `segment`, drawn bold), `offset`, `size`, `flags`, `entropy` (null or missing reads "too small"), `small_sample: true` for a lighter bar marked `*`
- **Bands** (default): below 4.0 padding/tables/strings, below 6.5 code and data, below 7.2 near-compressed, up to 8.0 compressed or encrypted. Override with `bands: [[upper, label, color], ...]` ascending to 8.0
- **Verdict**: a string, or `{"text", "status": "ok" | "warn" | "bad", "tooltip"}` (e.g. `bad` for "PACKED (signature): UPX")
- **Packing hint**: `get_section_map_stats` returns `top_band_regions` (the compressed-or-encrypted regions) and `max_entropy`
- **Config keys**: `sections`, `regions`, optional `bands`

See [examples/section_map_packed_elf.json](examples/section_map_packed_elf.json) for a UPX-packed binary.

### Control Flow Graphs

Structure: a binary's functions as basic blocks and edges (`view="function"`, one function) or the call graph (`view="callgraph"`). Calls to dangerous APIs (`memcpy`, `strcpy`, `system`, ...) are marked as **sinks**, input APIs (`recv`, `read`, ...) and `main`'s arguments (`argv`) as **sources**, from the library's API catalog (decorated names like `sym.imp.memcpy`, `__imp_memcpy`, `memcpy@plt` are normalized; fortified `__memcpy_chk` calls are not sinks unless `analysis.report_fortified`).

- **Get a config from a disassembler**: run `r2 -q -c 'aaa; aflj; afbj @@F; pdfj @@F' ./binary > export.json` (the same command works with `rizin`), then `import_control_flow` with the file's text; pass `functions=[...]` to keep a large binary small. The C runtime's start-up code (`_init`, `_start`, ...) and PLT stubs are left out unless `runtime=True`. Ghidra users run `scripts/ghidra/ExportControlFlow.py` from the usecvislib repository, which writes the config directly. The importers parse JSON only; they never run a tool
- **Blocks**: `id` (default the address), `address` (hex string), `instructions` (display text), `calls`, `indirect` (computed jump), `tail_call`. **Edges**: `true` / `false` (a conditional branch), `jump`, `fall`, `switch` (with `label`, e.g. `case 3`), `exception`. No call / return edges: calls are a block's `calls`
- **Large functions**: `code` (`auto`, `full`, `short`, `none`) sets the instruction lines; `focus="sinks"` keeps the blocks on the paths from the entry to dangerous calls; `focus="<block>"` with `radius` shows a neighbourhood. **Large call graphs**: `collapse="all"` (or `"auto"` with `max_nodes`, or group names) draws each group (imports by library by default) as one card
- **Paths are control-flow reachability, not data flow (not taint)**: `find_control_flow_paths` (with `avoid`) says the code *can* reach a sink without passing a check, not that attacker input does. Say so in any finding you write from it
- **Answers**: `get_control_flow_stats` gives complexity, loops, unreachable blocks, indirect jumps, sinks and sources per function, and paths to sinks
- **Patches**: `render_drift` with `viz_type="control_flow"` (and `function`) shows which blocks a patch changed (instructions, calls or out-edges)
- **Styles**: `cf_default`, `cf_dark`, `cf_print`, `cf_minimal`, `cf_ida` (IDA-like); `sv_*` with `render_engine="svg"`, which also gives the interactive page (`format="html"`; `details="minimal"` drops the instructions for sharing)
- **Config keys**: `cfg`, `functions` (with `blocks`, `edges`), optional `calls`, `analysis` (`sinks`, `sources`, `ignore`, `report_fortified`)

See [examples/control_flow_parse_packet.json](examples/control_flow_parse_packet.json) for a length check before a copy.

---

## 3. Style Recommendations

Choose styles based on the target audience:

| Audience | Recommended Styles | Rationale |
|---|---|---|
| Executive / Board | `*_corporate` | Clean, professional, muted colors |
| Security Team | `*_default`, `*_dark` | Standard technical detail, dark theme for SOC screens |
| Pentest Report | `*_neon` | High contrast, emphasizes severity |
| Academic / Research | `*_blueprint` | Technical blueprint aesthetic |

Style ID format: `{module_prefix}_{style}` (e.g., `at_corporate`, `ag_dark`, `tm_neon`). Prefixes: `at` attack tree, `ag` attack graph, `tm` threat model, `bv` binary, `cd` custom and component diagrams, `pg` privilege gradient, `dg` dependency graph, `kc` kill chain, `tl` timeline, `vt` vulnerability tree, `ma` MAESTRO, `cf` control flow. Matrices and section maps have only `sv_*` presets.

Not every module has every style. Read the MCP resource `usecvislib://styles/{type}` for the exact list, or compare them visually in the **[render gallery](https://vulnex.github.io/usecvislib-gallery/)**. An unknown style ID does not raise an error: the library logs a warning and falls back to the module's default.

### Render Engines

The graph tools render with Graphviz by default. Pass `render_engine="svg"` for USecVisLib's built-in SVG engine:

- **Use it for**: interactive, self-contained SVG to embed in web pages or reports (PNG and PDF are also available)
- **Styles**: `sv_*` presets (`sv_default`, `sv_dark`, `sv_corporate`, `sv_minimal`, plus `sv_security`, `sv_neon` or `sv_print` depending on the module). Leaving `style` at the tool default picks `sv_default`
- **Available for**: attack trees, attack graphs, threat models (DFD only), privilege gradients, component diagrams, dependency graphs, kill chains, incident timelines, vulnerability trees, control flow graphs, and the MAESTRO `graph` view. Matrices and section maps are drawn by the SVG engine only
- **Not available**: `dot` output, binary analysis, the MAESTRO `layered` and `heatmap` views
- **Interactive output** (usecvislib 0.7.0): `format="html"` writes one offline page with the picture and its interactive UI (details on click, search, filters, STRIDE / coverage / critical-node overlays, attack paths, attack-tree folding). See "Interactive Page and Model" in section 5

`shine=True` is deprecated and will be removed in a later release: use `render_engine="svg"` instead, and don't suggest `shine` for new work. It still restyles Graphviz SVG output (modern fonts, drop shadows, hover emphasis) and needs `format="svg"` with the Graphviz engine.

---

## 4. Workflow Orchestration

### Workflow 1: Comprehensive Security Assessment

Full threat analysis pipeline from DFD to actionable report.

1. **Threat Model DFD**: `generate_threat_model` with all processes, datastores, externals, dataflows, boundaries
2. **STRIDE Analysis**: `analyze_stride_threats` to identify threats per element
3. **Attack Trees**: `generate_attack_tree` for each high-risk STRIDE threat — decompose into sub-goals
4. **Attack Graph**: `generate_attack_graph` mapping exploits across the network
5. **Chokepoint Analysis**: `find_chokepoints` + `analyze_centrality` to prioritize defensive controls
6. **Report**: `generate_report` on the attack graph for a multi-format deliverable

### Workflow 2: Binary Triage Pipeline

Rapid binary analysis for malware/firmware review.

> **Safety note:** This workflow performs **static analysis only** — it reads byte patterns and metadata without executing the binary. However, always handle suspicious binaries in an isolated environment (VM/sandbox) and never execute them on production systems.

1. **Stats**: `get_binary_stats` for file size, type, section overview
2. **Entropy**: `analyze_binary_entropy` to identify packed/encrypted regions
3. **Distribution**: `analyze_binary_distribution` for byte frequency anomalies
4. **Heatmap**: `analyze_binary_heatmap` for spatial byte pattern visualization
5. **Format recognition**: `analyze_binary_digraph` to tell code, text, UTF-16 and encrypted data apart
6. Or simply: `analyze_binary_all` for all five charts in one call
7. **Per section**: if your tooling measured each section's entropy, `generate_section_map` shows which sections are near the 8 bits/byte ceiling (a packing or encryption hint); `get_section_map_stats` lists them
8. **Code**: export the disassembly with radare2 / rizin (`aaa; aflj; afbj @@F; pdfj @@F`) or the Ghidra script, `import_control_flow`, then `get_control_flow_stats` for the functions calling sinks and `generate_control_flow` with `focus="sinks"`; `find_control_flow_paths` with `avoid` checks whether a guard can be bypassed (reachability, not data flow)

### Workflow 3: Cloud Security Review

Architecture documentation with security analysis.

1. **Provider Discovery**: `list_cloud_providers` + `list_cloud_icons` to find correct icon paths
2. **Cloud Diagram**: `generate_cloud_diagram` with proper provider icons, VPC clusters
3. **Privilege Gradient**: Map cloud resources to trust zones, `generate_privilege_gradient`
4. **Inversion Detection**: `detect_privilege_inversions` to find misconfigured trust boundaries
5. **Threat Model**: `generate_threat_model` for the cloud data flows

### Workflow 4: Attack Surface Mapping

Network-centric attack surface analysis.

1. **Attack Graph**: `generate_attack_graph` with full host/vulnerability/exploit data
2. **Chokepoints**: `find_chokepoints` — critical defensive positions
3. **Centrality**: `analyze_centrality` — infrastructure bridge nodes
4. **Privilege Gradient**: Map network zones to trust levels, `generate_privilege_gradient`
5. **Inversions**: `detect_privilege_inversions` for trust boundary violations
6. **Comparison**: `compare_visualizations` to diff against previous assessment

### Workflow 5: Incident Response Report

From raw IR notes to an executive-ready chronology and gap analysis.

1. **Timeline**: `generate_incident_timeline` from the event log; `mode="vertical"` for reports, `swimlane` for the war room
2. **Metrics**: `get_incident_timeline_stats` for time to detect, contain and resolve
3. **Kill Chain**: Map the observed techniques with `generate_kill_chain` (`framework="attack"`), one incident path
4. **Gaps**: `analyze_kill_chain_coverage` to list what was not detected or mitigated
5. **Follow-up**: Use an attack tree (`generate_attack_tree`) for the critical gaps to plan controls
6. **Deliver**: `generate_engagement` with the timeline and the kill chain as two linked tabs, or `generate_html_report` per picture with `classification` and `redact` for the client

### Workflow 6: Software Supply-Chain Review

1. **Tree**: Build `dependencies` from your SCA tool output; `validate_vuln_tree`
2. **Exposure**: `get_vuln_tree_stats` for exposed roots, exploited CVEs and fixed versions
3. **Report**: `generate_vuln_tree` with `mode="critical_path"` to show only paths to high and critical CVEs
4. **Fix order**: Exploited CVEs in direct dependencies first, then exploited transitive ones, then by CVSS

### Workflow 7: Agentic AI Threat Model

1. **Model**: Describe agents, tools and data stores in a MAESTRO config; `validate_maestro_threat_model`
2. **Review**: `get_maestro_stats` for unmitigated threats by layer and severity
3. **Visualize**: `generate_maestro_threat_model` with `view="layered"` for the architecture, `graph` for cross-layer attack chains
4. **Hand off**: `export_maestro` with `target="stride"` and feed the result to `generate_threat_model`; `attack_graph` and `privilege_gradient` work the same way

### Workflow 8: Re-assessment (What Changed?)

1. **Keep versions**: Save each assessment's attack graph or privilege gradient config (week 1, week 2; Q1, Q2)
2. **List the changes**: `compare_visualizations` on the two configs for added, removed and modified paths
3. **Draw the drift**: `render_drift` with the older and newer config; on a large network add `group_by` and `collapse="all"` so groups show how many members changed
4. **Report the trust boundary**: for privilege gradients, read `inversions` from the result: new violations to fix, fixed ones to close, and changed ones whose severity moved

---

## 5. Export and Output Guidance

### Data Export (`export_data`)

| Format | Best For | Notes |
|---|---|---|
| `json` | API integration, archives | Returns string directly |
| `yaml` | Human-readable configs | Returns string directly |
| `csv` | Spreadsheets, tabular analysis | Writes file, returns path + row count |
| `md` | Documentation, reports | Returns markdown table string |

### Interactive Page and Model (`format="html"`, `get_interactive_model`)

- **Page**: any SVG-engine `generate_*` tool with `format="html"` and `render_engine="svg"` writes one offline HTML file: the picture, its data, and an interactive UI (details, search, filters, overlays, attack paths, folding, keyboard). Nothing is loaded from the network
- **`details`**: `full` (default) embeds everything from the config behind the picture (descriptions, threats, mitigations, CVEs), which can be more than the picture shows. Use `minimal` (labels, kinds, severity, structure) when the page leaves the team, and say so to the user
- **Model**: `get_interactive_model(module, config, style, details, options)` returns the same data as JSON: nodes, edges and groups as drawn, each with fields and lists, plus views (`attack_paths`, `critical`, `stride`, `coverage`, `impact`, `inversions`, `cycles`, `chains`, `metrics`). Use it to answer questions about a picture (which techniques are gaps, which hosts are critical, what threatens a data flow) instead of reading the SVG
- **Ids**: model ids are the picture's sanitized ids (`web.01` becomes `web_01`); two ids that sanitize alike are a validation error, so validate first

### HTML Reports (`generate_html_report`)

- **What**: the interactive page plus the module's findings tables (STRIDE threats, attack paths and critical nodes, coverage gaps, inversions, vulnerabilities, cycles, events, MAESTRO threats, attack-tree steps by CVSS, matrix cells in the worst state, high-entropy sections), each row selecting its element
- **For clients**: set `title`, `classification` (e.g. `CONFIDENTIAL`, shown top and bottom), `footer` (client, engagement, date) and a `logo` as a base64 `data:image/...` URI (the MCP refuses file paths)
- **Redaction**: `redact=["IP", "Owner"]` removes those field and list labels from the details, findings and embedded model; `"description"` drops descriptions. The drawn picture is not changed, so keep sensitive values out of labels. Combine with `details="minimal"` for the leanest page

### Engagements (`generate_engagement`)

- **What**: the pictures of one assessment (e.g. the threat model, the attack graph and the kill chain) built together on one page, a tab each. Elements that share a CVE, CWE, ATT&CK or ATLAS id, or the same name, link to each other (**Also in**)
- **Input**: `pictures=[{"id": "network", "module": "attack_graph", "config": {...}}, ...]` with each module's config inline; optional `title`, `style`, `options` per picture
- **Name clashes**: if a name means different things across pictures (e.g. "Internet"), pass it in `ignore_labels`; `link_labels=False` links by ids only
- **Check first**: `validate_engagement` reports bad ids, modules, options and each picture's config problems; `format="json"` returns every picture's model and the shared references instead of a page

### Report Generation (`generate_report`)

- Accepts every file-based visualization type: `attack_tree`, `attack_graph`, `threat_model`, `privilege_gradient`, `component_diagram`, `dependency_graph`, `kill_chain`, `incident_timeline`, `vuln_tree`, `maestro`
- Produces reports in multiple formats simultaneously: JSON and YAML of the config, a Markdown summary with the statistics, and one CSV per tabular section (e.g. `hosts`, `techniques`, `events`)
- Default formats: `["json", "csv", "md"]`
- Returns the report directory and the files actually written

### Batch Processing (`batch_process`)

- Process multiple configs of the same type in parallel
- **Maximum 100 configs per batch** — split larger sets into multiple calls
- Set `max_workers` based on system resources (default: 4, max: 8)
- Each config is subject to the same size limits as individual tool calls (10 MB max)
- Returns summary with success/failure counts per file
- Supported types: `attack_tree`, `attack_graph`, `threat_model`, `privilege_gradient`, `component_diagram`, `dependency_graph`, `kill_chain`, `incident_timeline`, `vuln_tree`, `maestro`

### Mermaid Export (`convert_to_mermaid`)

- Converts attack trees, attack graphs, threat models, kill chains, incident timelines, vulnerability trees, privilege gradients, component diagrams, dependency graphs, MAESTRO models and custom/cloud node-and-edge diagrams to Mermaid syntax
- Useful for embedding in Markdown documentation (GitHub, GitLab and most wikis render Mermaid)
- Auto-detects the visualization type and returns it as `viz_type`; pass `viz_type` to get an error instead of a wrong conversion when the config is not what you expect

### Comparing Versions (`compare_visualizations`)

- Diffs two versions of a config of the same type (`attack_tree`, `attack_graph`, `threat_model`, `privilege_gradient`, `component_diagram`, `dependency_graph`, `kill_chain`, `incident_timeline`, `vuln_tree`, `maestro`) and lists added, removed and modified paths
- Use it to review changes between assessments, e.g. new techniques detected in a kill chain or new CVEs in a vulnerability tree

### Series of Versions (`compare_series`)

- Diffs an ordered series of 2 to 20 versions of one config (oldest first), e.g. daily or weekly snapshots of an assessment: each step (v1 → v2, v2 → v3, ...) and the net change first → last
- Takes `configs`, `viz_type` (as `compare_visualizations`), optional `labels` (names for the versions, e.g. dates) and `ignore_paths`
- Returns `summary` (`versions`, per-step counts, net counts), `steps` (each with its `changes`) and `overall`. Something added in one step and removed in a later one shows in the steps but not in the net change: say so when you report it
- For the counts over time as a chart, put them into a trend chart (`generate_trend_chart`)

### Trend Chart (`generate_trend_chart`)

- Metrics over time across snapshots: one panel per metric on a shared time axis; series naming the same `panel` share it, and a panel can be `stacked` (e.g. findings by severity)
- Config: `trend` (`name`), `series` (`name`, `unit`, `kind` line / area / step / bar, `panel`, `severity` or `color`, `points` = `[{t, value}]` with ISO-8601 times), or tidy `rows` (`{t, metric, value}`), and optional `panels` by name (`stacked`, `unit`). Schema: `usecvislib://schemas/trend`
- Matplotlib only: `format` png, pdf or svg, `style` `tr_default`, `tr_light`, `tr_dark`, `tr_print`, `tr_minimal`, `tr_corporate`; no SVG engine and no interactive page
- `get_trend_stats` gives each series' first, last, min, max and change, which is often the answer itself ("critical findings went from 4 to 1")

### Drift Picture (`render_drift`)

- Draws the newer version of an attack graph, privilege gradient or control flow graph with what changed since the older one: added elements outlined with `+`, removed ones faded with `−`, modified ones outlined with `~`
- Takes `old_config`, `new_config` and `viz_type` (`attack_graph`, `privilege_gradient` or `control_flow`, with `view` / `function`), plus `format`, `render_engine`, `style`, `show_unchanged` (default `true`; `false` draws only the changes and their neighbours), `ignore_paths`, `diff_colors`, and the grouping options (`group_by`, `collapse`, `max_nodes`; `keep`, `keep_ids` for gradients)
- Returns the image with `summary` (added / removed / modified counts) and `changes`; for privilege gradients, `inversions` lists the `new`, `fixed` and `changed` (severity or trust gap) trust-boundary violations
- Use `compare_visualizations` for a list of changes on any type; use `render_drift` when you want the picture; use `compare_series` for more than two versions. Examples of both in the [gallery](https://vulnex.github.io/usecvislib-gallery/#drift)

---

## 6. Auto-Detection Guidance

### Config Type Detection (`detect_config_type`)

Pass any config dict to identify its visualization type, using the same detection USecVisLib uses for Mermaid export. Types: `attack_tree`, `attack_graph`, `threat_model`, `privilege_gradient`, `component_diagram`, `dependency_graph`, `kill_chain`, `incident_timeline`, `vuln_tree`, `maestro`, `cloud_diagram`, `custom_diagram`, `access_graph`, `mermaid`, or `unknown`. Confidence levels:

- **high**: Unique structural markers found (e.g., `tree.root` for attack trees, `killchain` + `techniques` for kill chains)
- **medium**: Probable match (e.g., a node-and-edge config without a custom diagram `schema`)
- **low**: Ambiguous, may need manual specification

### CVSS Version Detection (`calculate_cvss_score`)

Automatically detects CVSS version from vector prefix:
- `CVSS:3.0/...` → CVSS 3.0
- `CVSS:3.1/...` → CVSS 3.1
- `CVSS:4.0/...` → CVSS 4.0

Returns score, severity rating (None/Low/Medium/High/Critical), and parsed vector components.

### Style Fallback

If a specified style ID is not found, the library logs a warning and falls back to the module's default style. Check the ID against the MCP resource `usecvislib://styles/{type}` (see [REFERENCE.md](REFERENCE.md)) before generation.

---

## 7. Validation and Error Handling

Always validate configs before generation to catch structural issues early.

### Using Validation Tools

Each visualization type has a `validate_*` tool. Call it before `generate_*`:

```python
# Validate first
result = validate_attack_tree(config)
# result: {"valid": false, "errors": ["Missing required field: tree.root"], "warnings": ["Node 'x' has no edges"]}

# Fix errors, then generate
image_path = generate_attack_tree(config)
```

### Common Validation Errors

| Error | Cause | Fix |
|---|---|---|
| `Missing required field: tree.root` | Attack tree config lacks root node | Add `"root": "Goal Name"` to `tree` object |
| `Dangling edge reference: 'node_x'` | Edge references a node ID that doesn't exist | Check `from`/`to` values match defined node IDs |
| `Invalid dataflow: 'f1' references unknown element 'x'` | Dataflow `from` or `to` doesn't match a process/datastore/external ID | Ensure all element IDs in dataflows are defined |
| `Circular dependency detected: a -> b -> a` | Dependency graph has a cycle | Remove or restructure the circular dependency |
| `Unknown icon: 'aws.foo.Bar'` | Cloud diagram references a non-existent provider icon | Use `search_cloud_icons` to find the correct icon path |
| `Zone 'x' referenced by component but not defined` | Privilege gradient component points to undefined zone | Add the zone to the `zones` object or fix the zone reference |
| `Connection from 'x' references undefined component` | Component diagram connection points to a component no layer defines | Define the component inside a layer's `components` list |
| `Component 'x' has unknown type 'y'` | Component `type` is not a supported type | Use frontend, service, database, cache, storage, queue, external_service or cli |

### Warnings vs Errors

- **Errors** prevent generation — the config is structurally invalid
- **Warnings** allow generation but flag potential issues (e.g., orphan nodes, missing optional fields)

Always resolve errors before calling the generation tool. Warnings can be reviewed and addressed as needed.

---

## 8. Performance Guidance

### Config Size Limits

| Constraint | Limit | Notes |
|---|---|---|
| Max config size | 10 MB | Per individual tool call |
| Max batch size | 100 configs | Per `batch_process` call; split larger sets |
| Max attack graph nodes | ~500 hosts | Beyond this, rendering becomes slow; consider filtering by zone |
| Max attack tree depth | ~10 levels | Deep trees become unreadable; flatten sub-trees into separate diagrams |
| Max dependency graph modules | ~200 | Large graphs benefit from filtering by dependency type |

### Processing Expectations

- **Simple configs** (< 20 nodes): sub-second generation
- **Medium configs** (20-100 nodes): 1-5 seconds
- **Large configs** (100-500 nodes): 5-30 seconds depending on edge density
- **Binary analysis**: scales with file size — a 50 MB binary renders all five charts in about 15 seconds
- **Batch processing**: set `max_workers` based on available CPU cores (default: 4, max: 8)

### Memory Considerations

- Attack graphs with dense `network_edges` consume more memory than sparse topologies
- Binary heatmap generation loads the entire file into memory — avoid files > 100 MB
- SVG output is generally larger than PNG but allows lossless scaling
- PDF output embeds fonts and is the largest format

### Tips for Large Visualizations

- **Filter by zone/layer**: Generate separate diagrams per network zone or architectural layer rather than one massive diagram
- **Use `max_paths`/`max_depth`**: When calling `find_attack_paths`, limit results to avoid combinatorial explosion
- **Use `top_n`**: For `analyze_critical_nodes`, `find_chokepoints`, and `analyze_centrality`, use `top_n` to limit output
- **Split batch jobs**: Keep batches under 50 configs for predictable performance

---

## 9. Troubleshooting

### MCP Server Connection

| Symptom | Likely Cause | Solution |
|---|---|---|
| `usecvislib-mcp: command not found` | MCP server package not installed | Run `pip install usecvislib-mcp` |
| `Connection refused` on MCP | Server not running or wrong port | Check MCP config points to correct command; restart the agent |
| Tools appear but return errors | USecVisLib library not installed | Run `pip install usecvislib` (the MCP server depends on it) |
| `ModuleNotFoundError: graphviz` | Graphviz system package missing | Install via `brew install graphviz` (macOS), `apt install graphviz` (Linux), or `choco install graphviz` (Windows) |

### Generation Failures

| Symptom | Likely Cause | Solution |
|---|---|---|
| Empty or blank image output | Config is valid but contains no renderable elements | Check that nodes/components are defined, not just metadata |
| `FileNotFoundError` on binary analysis | Binary file path is wrong or inaccessible | Use an absolute path; verify the file exists and is readable |
| Style not applied | Invalid style ID, fell back to default | Use style discovery to list valid IDs (see [REFERENCE.md](REFERENCE.md)) |
| `StyleEngineMismatchError` | An `sv_*` style with the Graphviz engine, or a Graphviz style with `render_engine="svg"` | Pair `sv_*` styles with `render_engine="svg"` and module styles with Graphviz |
| `EngineNotSupportedError` | `render_engine="svg"` on a module or view it does not cover | See [Render Engines](#render-engines) for the supported list |
| `PermissionError` writing output | Output directory is not writable | Check directory permissions; ensure the working directory is writable |
| Mermaid rendering fails | `render_mermaid` requires a Mermaid CLI (`mmdc`) | Install via `npm install -g @mermaid-js/mermaid-cli` |

### Config Debugging Checklist

1. **Run the validator first** — `validate_*` catches most structural issues before generation
2. **Check ID references** — every `from`/`to` in edges/dataflows/dependencies must match a defined element ID
3. **Use `detect_config_type`** — if unsure which type a config matches, let auto-detection confirm
4. **Start from examples** — copy a working config from `examples/` and modify incrementally
5. **Check JSON syntax** — trailing commas and unquoted keys are common JSON errors (use a linter)
