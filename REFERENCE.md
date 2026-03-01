# USecVisLib Tool Reference

Complete tool catalog and integration reference for the USecVisLib library ecosystem.

---

## Generation Tools (10)

| Function | Description | Input | Output |
|---|---|---|---|
| `generate_attack_tree` | Generate attack tree visualization | Config dict with `tree`, `nodes`, `edges` | Image file path |
| `generate_attack_graph` | Generate attack graph visualization | Config dict with `graph`, `hosts`, `vulnerabilities`, `exploits` | Image file path |
| `generate_threat_model` | Generate threat model DFD | Config dict with `model`, `processes`, `datastores`, `externals`, `dataflows` | Image file path |
| `generate_cloud_diagram` | Generate cloud architecture diagram | Config dict with `diagram`, `nodes`, `edges`, optional `clusters` | Image file path |
| `generate_privilege_gradient` | Generate privilege gradient map | Config dict with `gradient`, `zones`, `components`, `influences` | Image file path |
| `generate_component_diagram` | Generate layered component diagram | Config dict with `diagram`, `layers`, `components`, `connections` | Image file path |
| `generate_dependency_graph` | Generate module dependency graph | Config dict with `graph`, `modules`, `dependencies` | Image file path |
| `generate_custom_diagram` | Generate freeform custom diagram | Config dict with `diagram`, `nodes`, `edges`, optional `groups` | Image file path |
| `analyze_binary_all` | Generate all binary analysis visualizations | `file_path`, optional `style` | Dict with paths to entropy, distribution, heatmap images + stats |
| `render_mermaid` | Render Mermaid diagram syntax to image | `source` (Mermaid text), optional `format`, `theme`, `background`, `width`, `height` | Image file path |

Visualization generators (rows 1-8) accept optional `format` (png/svg/pdf) and `style` parameters (e.g., `"at_corporate"`, `"ag_dark"`). Cloud diagrams use provider icons instead of style presets. `analyze_binary_all` accepts `file_path` and optional `style`. `render_mermaid` accepts Mermaid text with optional `format`, `theme`, `background`, `width`, and `height`.

---

## Analysis Tools (32)

### Attack Tree Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_attack_tree` | Validate attack tree config structure | Config dict | Validation result with errors/warnings |
| `get_attack_tree_stats` | Get tree statistics | Config dict | Node count, depth, gate distribution |
| `build_attack_tree_from_spec` | Build tree config from text specification | Text spec string | Config dict |

### Attack Graph Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_attack_graph` | Validate attack graph config structure | Config dict | Validation result with errors/warnings |
| `get_attack_graph_stats` | Get graph statistics | Config dict | Node/edge counts, zone distribution |
| `find_attack_paths` | Find all paths between two nodes | Config dict, `source`, `target`, optional `max_paths`, `max_depth` | List of paths with cumulative CVSS |
| `analyze_critical_nodes` | Identify critical infrastructure nodes | Config dict, optional `top_n` | Ranked list of critical nodes |
| `find_chokepoints` | Find defensive chokepoint positions | Config dict, optional `top_n` | List of chokepoint nodes with impact scores |
| `analyze_centrality` | Calculate node centrality metrics | Config dict, optional `top_n` | Betweenness centrality per node |

### Threat Model Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_threat_model` | Validate threat model config structure | Config dict | Validation result with errors/warnings |
| `analyze_stride_threats` | STRIDE threat analysis per element | Config dict | Threats grouped by STRIDE category per element |
| `get_threat_model_stats` | Get model statistics | Config dict | Element counts, flow counts, boundary coverage |

### Binary Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `analyze_binary_entropy` | Entropy analysis visualization | `file_path`, optional `block_size`, `style` | Image file path |
| `analyze_binary_distribution` | Byte frequency distribution | `file_path`, optional `style` | Image file path |
| `analyze_binary_heatmap` | 2D byte pattern heatmap | `file_path`, optional `style` | Image file path |
| `get_binary_stats` | Basic binary file statistics | `file_path` | File size, type, sections, metadata |

### Cloud Diagram

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_cloud_diagram` | Validate cloud diagram config structure | Config dict | Validation result with errors/warnings |
| `get_cloud_diagram_stats` | Get diagram statistics | Config dict | Node/edge/cluster counts |
| `search_cloud_icons` | Search for cloud provider icons | `query`, optional `limit` | List of matching icon paths |
| `list_cloud_providers` | List supported cloud providers | None | List of provider names |
| `list_cloud_icons` | List all icons for a provider | `provider`, optional `category` | List of icon paths |

### Privilege Gradient Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_privilege_gradient` | Validate privilege gradient config structure | Config dict | Validation result with errors/warnings |
| `get_privilege_gradient_stats` | Get gradient statistics | Config dict | Zone count, component count, influence metrics |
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
| `validate_custom_diagram` | Validate custom diagram config | Config dict | Validation result with dangling edge checks |
| `get_custom_diagram_stats` | Get diagram statistics | Config dict | Node/edge counts |
| `list_shapes` | List available node shapes | Optional `category` | List of shape names with categories |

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

Style ID format: `{module_prefix}_{style}` — e.g., `at_corporate`, `ag_dark`, `tm_neon`, `bv_default`.

Module prefixes: `at` (attack tree), `ag` (attack graph), `tm` (threat model), `bv` (binary visualization), `cd` (custom diagram), `pg` (privilege gradient), `cmp` (component diagram), `dg` (dependency graph). Cloud diagrams use provider icon styling and do not have style presets.

---

## Integration Methods

| Method | Best For | Setup | Tool Access |
|---|---|---|---|
| **MCP Server** | AI agents (Claude Code, Codex, OpenClaw) | `pip install usecvislib-mcp` + [agent setup](https://github.com/vulnex/usecvislib-mcp) | 49 tools, 15 resources, [6 prompts](https://github.com/vulnex/usecvislib-mcp) |
| **Python API** | Scripts, notebooks, custom apps | `pip install usecvislib` | Direct function calls |
| **CLI** | Shell scripts, CI/CD pipelines | `pip install usecvislib` | `usecvislib <command>` |
| **REST API** | Web apps, language-agnostic clients | `usecvislib serve --port 8080` | HTTP endpoints |

---

## CI/CD Integration

Use the CLI interface to integrate USecVisLib into CI/CD pipelines.

### GitHub Actions Example

```yaml
name: Security Diagrams
on:
  pull_request:
    paths:
      - 'security/**'

jobs:
  generate-diagrams:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install dependencies
        run: |
          pip install usecvislib
          sudo apt-get install -y graphviz

      - name: Validate configs
        run: |
          for f in security/configs/*.json; do
            usecvislib validate "$f" || exit 1
          done

      - name: Generate diagrams
        run: |
          usecvislib batch security/configs/ \
            --output security/diagrams/ \
            --format svg

      - name: Upload artifacts
        uses: actions/upload-artifact@v4
        with:
          name: security-diagrams
          path: security/diagrams/
```

### Generic Pipeline (Shell Script)

```bash
#!/bin/bash
set -euo pipefail

CONFIG_DIR="./security/configs"
OUTPUT_DIR="./security/output"

# Validate all configs
usecvislib validate "$CONFIG_DIR"/*.json

# Generate diagrams in batch
usecvislib batch "$CONFIG_DIR" --output "$OUTPUT_DIR" --format svg

# Generate reports
for config in "$CONFIG_DIR"/*.json; do
  type=$(usecvislib detect-type "$config" --quiet)
  usecvislib report "$config" --type "$type" --output "$OUTPUT_DIR"
done
```

---

## MCP Resource Endpoints (15)

These resources are available when using the MCP server integration:

| Resource URI | Description |
|---|---|
| `usecvislib://schemas/attack-tree` | Attack tree configuration schema |
| `usecvislib://schemas/attack-graph` | Attack graph configuration schema |
| `usecvislib://schemas/threat-model` | Threat model DFD configuration schema |
| `usecvislib://schemas/mermaid` | Mermaid diagram rendering parameters schema |
| `usecvislib://schemas/binary-analysis` | Binary analysis parameters schema |
| `usecvislib://schemas/cloud-diagram` | Cloud diagram configuration schema |
| `usecvislib://schemas/privilege-gradient` | Privilege gradient configuration schema |
| `usecvislib://schemas/custom-diagram` | Custom diagram configuration schema |
| `usecvislib://schemas/component-diagram` | Component diagram configuration schema |
| `usecvislib://schemas/dependency-graph` | Dependency graph configuration schema |
| `usecvislib://styles/list` | List all style presets grouped by visualization type |
| `usecvislib://styles/{visualization_type}` | List style presets for a specific visualization type |
| `usecvislib://templates/list` | List all template categories and template counts |
| `usecvislib://templates/{category}/list` | List templates in a specific category |
| `usecvislib://templates/{category}/{name}` | Get content of a specific template |
