# USecVisLib Tool Reference

Complete tool catalog and integration reference for the USecVisLib library ecosystem.

---

## Generation Tools (9)

| Function | Description | Input | Output |
|---|---|---|---|
| `generate_attack_tree` | Generate attack tree visualization | Config dict with `tree`, `nodes`, `edges` | Image file path |
| `generate_attack_graph` | Generate attack graph visualization | Config dict with `graph`, `hosts`, `vulnerabilities`, `exploits` | Image file path |
| `generate_threat_model` | Generate threat model DFD | Config dict with `model`, `processes`, `datastores`, `dataflows` | Image file path |
| `generate_cloud_diagram` | Generate cloud architecture diagram | Config dict with `diagram`, `nodes`, `edges`, `clusters` | Image file path |
| `generate_privilege_gradient` | Generate privilege gradient map | Config dict with `gradient`, `zones`, `components`, `influences` | Image file path |
| `generate_component_diagram` | Generate layered component diagram | Config dict with `diagram`, `layers`, `components`, `connections` | Image file path |
| `generate_dependency_graph` | Generate module dependency graph | Config dict with `graph`, `modules`, `dependencies` | Image file path |
| `generate_custom_diagram` | Generate freeform custom diagram | Config dict with `diagram`, `nodes`, `edges`, `groups` | Image file path |
| `analyze_binary_all` | Generate all binary analysis visualizations | `file_path`, optional `style` | Dict with paths to entropy, distribution, heatmap images + stats |

All generation tools accept an optional `style` parameter (e.g., `"at_corporate"`, `"ag_dark"`).

---

## Analysis Tools (24)

### Attack Tree Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_attack_tree` | Validate attack tree config structure | Config dict | Validation result with errors/warnings |
| `get_attack_tree_stats` | Get tree statistics | Config dict | Node count, depth, gate distribution |
| `build_attack_tree_from_spec` | Build tree config from text specification | Text spec string | Config dict |

### Attack Graph Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `find_attack_paths` | Find all paths between two nodes | Config dict, `source`, `target` | List of paths with cumulative CVSS |
| `analyze_critical_nodes` | Identify critical infrastructure nodes | Config dict | Ranked list of critical nodes |
| `find_chokepoints` | Find defensive chokepoint positions | Config dict | List of chokepoint nodes with impact scores |
| `analyze_centrality` | Calculate node centrality metrics | Config dict | Betweenness, closeness, degree centrality per node |

### Threat Model Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `analyze_stride_threats` | STRIDE threat analysis per element | Config dict | Threats grouped by STRIDE category per element |
| `get_threat_model_stats` | Get model statistics | Config dict | Element counts, flow counts, boundary coverage |

### Binary Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `analyze_binary_entropy` | Entropy analysis visualization | `file_path`, optional `block_size`, `style` | Image file path |
| `analyze_binary_distribution` | Byte frequency distribution | `file_path`, optional `style` | Image file path |
| `analyze_binary_heatmap` | 2D byte pattern heatmap | `file_path`, optional `style` | Image file path |
| `get_binary_stats` | Basic binary file statistics | `file_path` | File size, type, sections, metadata |

### Cloud Diagram Discovery

| Function | Description | Input | Output |
|---|---|---|---|
| `search_cloud_icons` | Search for cloud provider icons | `query`, optional `provider` | List of matching icon paths |
| `list_cloud_providers` | List supported cloud providers | None | List of provider names |
| `list_cloud_icons` | List all icons for a provider | `provider` | List of icon paths |

### Privilege Gradient Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `detect_privilege_inversions` | Find trust boundary violations | Config dict | List of inversions with severity |
| `analyze_zone_influence` | Analyze cross-zone influence patterns | Config dict | Influence matrix with zone-pair metrics |

### Component Diagram Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_component_diagram` | Validate component diagram config | Config dict | Validation result with errors/warnings |
| `get_component_diagram_stats` | Get diagram statistics | Config dict | Layer count, component count, connection metrics |

### Dependency Graph Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_dependency_graph` | Validate dependency graph config | Config dict | Validation result with cycle detection |
| `get_dependency_graph_stats` | Get graph statistics | Config dict | Module count, edge count, connectivity metrics |

### Custom Diagram

| Function | Description | Input | Output |
|---|---|---|---|
| `list_shapes` | List available node shapes | None | List of shape names |
| `validate_custom_diagram` | Validate custom diagram config | Config dict | Validation result with dangling edge checks |

---

## Utility Tools (7)

| Function | Description | Input | Output |
|---|---|---|---|
| `convert_to_mermaid` | Convert config to Mermaid diagram syntax | Config dict (attack tree, attack graph, or threat model) | Mermaid string |
| `calculate_cvss_score` | Calculate CVSS score from vector | CVSS vector string (v3.0, v3.1, or v4.0) | Score, severity, parsed components |
| `detect_config_type` | Auto-detect visualization type from config | Config dict | Type name with confidence level |
| `export_data` | Export visualization data | Config dict, `format` (json/yaml/csv/md) | Formatted string or file path |
| `generate_report` | Generate multi-format report | Config dict, `type`, optional `formats` | Directory path with generated files |
| `batch_process` | Process multiple configs in parallel | List of config dicts, `type`, optional `max_workers` | Summary with success/failure counts |
| `compare_visualizations` | Diff two visualizations | Two config dicts of the same type | Diff report with added/removed/changed elements |

---

## Style Discovery

Methods for discovering available style IDs, by integration:

| Method | How to List Styles |
|---|---|
| **MCP Server** | Read resource `usecvislib://styles/list` (all styles) or `usecvislib://styles/{type}` (per type) |
| **Python API** | `from usecvislib.styles import list_styles; list_styles()` or `list_styles(module="attack_tree")` |
| **CLI** | `usecvislib styles list` or `usecvislib styles list --module attack_tree` |
| **REST API** | `GET /api/styles` or `GET /api/styles/{type}` |

Style ID format: `{module_prefix}_{style}` — e.g., `at_corporate`, `ag_dark`, `tm_neon`, `ba_default`.

Module prefixes: `at` (attack tree), `ag` (attack graph), `tm` (threat model), `ba` (binary analysis), `cd` (cloud diagram), `pg` (privilege gradient), `comp` (component diagram), `dg` (dependency graph), `cust` (custom diagram).

---

## Integration Methods

| Method | Best For | Setup | Tool Access |
|---|---|---|---|
| **MCP Server** | AI agents (Claude Code, Codex, OpenClaw) | `pip install usecvislib-mcp` + agent config | 49 tools, 15 resources, 6 prompts |
| **Python API** | Scripts, notebooks, custom apps | `pip install usecvislib` | Direct function calls |
| **CLI** | Shell scripts, CI/CD pipelines | `pip install usecvislib` | `usecvislib <command>` |
| **REST API** | Web apps, language-agnostic clients | `usecvislib serve --port 8080` | HTTP endpoints |

---

## MCP Resource Endpoints (15)

These resources are available when using the MCP server integration:

| Resource URI | Description |
|---|---|
| `usecvislib://styles/list` | List all available styles |
| `usecvislib://styles/{type}` | List styles for a specific visualization type |
| `usecvislib://examples/attack_tree` | Example attack tree config |
| `usecvislib://examples/attack_graph` | Example attack graph config |
| `usecvislib://examples/threat_model` | Example threat model config |
| `usecvislib://examples/binary_analysis` | Example binary analysis workflow |
| `usecvislib://examples/cloud_diagram` | Example cloud diagram config |
| `usecvislib://examples/privilege_gradient` | Example privilege gradient config |
| `usecvislib://examples/component_diagram` | Example component diagram config |
| `usecvislib://examples/dependency_graph` | Example dependency graph config |
| `usecvislib://examples/custom_diagram` | Example custom diagram config |
| `usecvislib://schema/{type}` | JSON schema for a visualization type |
| `usecvislib://providers/list` | List cloud providers |
| `usecvislib://icons/{provider}` | List icons for a cloud provider |
| `usecvislib://version` | Library version info |
