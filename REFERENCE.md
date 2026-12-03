# USecVisLib Tool Reference

Complete tool catalog and integration reference for the USecVisLib library ecosystem. Tool names match the [usecvislib-mcp](https://github.com/vulnex/usecvislib-mcp) server (84 tools).

Rendered examples of every template, engine and style preset: **[USecVisLib gallery](https://vulnex.github.io/usecvislib-gallery/)**.

---

## Generation Tools (17)

| Function | Description | Input | Output |
|---|---|---|---|
| `generate_attack_tree` | Generate attack tree visualization | Config dict with `tree`, `nodes`, `edges` | Image file path |
| `generate_attack_graph` | Generate attack graph visualization | Config dict with `graph`, `hosts`, `vulnerabilities`, `exploits`; optional grouping (below) | Image file path |
| `generate_threat_model` | Generate threat model DFD | Config dict with `model`, `processes`, `datastores`, `externals`, `dataflows`; optional `engine` (usecvislib or pytm) | Image file path |
| `generate_cloud_diagram` | Generate cloud architecture diagram | Config dict with `diagram`, `nodes`, `edges`, optional `clusters` | Image file path |
| `generate_privilege_gradient` | Generate privilege gradient map | Config dict with `gradient`, `zones` (each with `trust_level`), `components`, `influences`; optional grouping (below) | Image file path |
| `generate_component_diagram` | Generate layered component diagram | Config dict with `title`, `layers` (each with `components`), `connections` | Image file path |
| `generate_dependency_graph` | Generate module dependency graph | Config dict with `title`, `modules`, `dependencies`, optional `circular` | Image file path |
| `generate_custom_diagram` | Generate schema-driven custom diagram | Config dict with `diagram`, `schema`, `nodes`, `edges`, optional `clusters` | Image file path |
| `generate_kill_chain` | Generate kill chain / MITRE ATT&CK view | Config dict with `killchain` (optional `legend` to rename the coverage wording), `techniques`, optional `incidents` | Image file path |
| `generate_incident_timeline` | Generate incident timeline | Config dict with `incident`, `events` (optional `attrs`), optional `phases`; `mode` (swimlane, gantt, vertical, compact), `axis` (time, relative, ordinal), `time_format` (clock, relative, none, strftime) | Image file path |
| `generate_vuln_tree` | Generate vulnerability dependency tree | Config dict with `vulntree`, `dependencies`; `mode` (tree, vulnerable_only, critical_path) | Image file path |
| `generate_matrix` | Generate matrix / scorecard (SVG engine only) | Config dict with `matrix`, optional `states`, `rows` (cells: a state or `{state, tooltip, attrs}`) | Image file path |
| `generate_section_map` | Generate a binary's section / segment entropy map (SVG engine only; entropy supplied by you) | Config dict with `sections` (title, verdict), `regions`, optional `bands` | Image file path |
| `generate_control_flow` | Generate a control flow graph (blocks of one function, or the call graph) | Config dict with `cfg`, `functions` (`blocks`, `edges`), optional `calls`, `analysis`; `view` (function, callgraph), `function`, `code` (auto, full, short, none), `focus` (all, sinks, a block), `radius`, `group_by`, `collapse`, `max_nodes` | Image file path |
| `generate_maestro_threat_model` | Generate MAESTRO agentic-AI threat model | Config dict with `meta`, `architecture`, `agents`, `assets`; `view` (layered, graph, heatmap) | Image file path |
| `analyze_binary_all` | Generate all binary analysis visualizations | `file_path`, optional `format`, `style` | `{"charts": [...]}`: entropy, distribution, wind rose, heatmap and digraph, each with its file path (or base64 data) |
| `render_mermaid` | Render Mermaid diagram syntax to image | `source` (Mermaid text), optional `format`, `theme`, `background`, `width`, `height` | Image file path |

Visualization generators accept optional `format` (png, svg, pdf, dot for Graphviz output, and html for the interactive page with the SVG engine) and `style` (e.g. `"at_corporate"`, `"ag_dark"`). Cloud diagrams use provider icons instead of style presets.

**Engine options**:

| Parameter | Values | Available on |
|---|---|---|
| `render_engine` | `graphviz` (default) or `svg` (built-in SVG engine, `sv_*` styles, no dot output) | attack tree, attack graph, threat model, privilege gradient, component diagram, dependency graph, kill chain, incident timeline, vulnerability tree, control flow graph, MAESTRO (graph view), `batch_process`, `render_drift` |
| `details` | `full` (default) or `minimal`: what the `format="html"` page embeds (minimal: labels, kinds, severity, structure) | the SVG-engine generate tools (including `generate_matrix`, `generate_section_map`) |
| `shine` | Deprecated (use `render_engine="svg"`). `true` restyles Graphviz SVG (fonts, shadows, hover); needs `format="svg"` | attack tree, attack graph, threat model, privilege gradient, component diagram, dependency graph, MAESTRO |

**Grouping options** (attack graph, privilege gradient, `render_drift`):

| Parameter | Values | Notes |
|---|---|---|
| `group_by` | a host field (e.g. `zone`), `ip/24` or `ip6/64` for attack graphs; a component field (e.g. `role`) for privilege gradients | An element's own `group` field also groups it. Privilege-gradient groups never span zones (ids `<zone>/<value>`) |
| `collapse` | `"all"` / `true`, `"auto"`, `"none"`, or a list of group ids | Collapsed groups become one summary card with member counts (and inversion counts for gradients); merged edges read `×N` |
| `max_nodes` | 1-10000, default 300 | Node target for `collapse="auto"` |
| `keep` | `"inversions"` | Privilege gradients only: keep every inversion endpoint drawn next to its collapsed group |
| `keep_ids` | list of component ids | Privilege gradients only: keep these components drawn next to their collapsed group |

---

## Analysis Tools (51)

### Attack Tree Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_attack_tree` | Validate attack tree config structure | Config dict | Validation result with errors |
| `get_attack_tree_stats` | Get tree statistics | Config dict | Node count, depth, gate distribution |
| `build_attack_tree_from_spec` | Build and render a tree from structured parts | `name`, `root`, `nodes` list, `edges` list, optional `format`, `style` | Image file path |

### Attack Graph Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_attack_graph` | Validate attack graph config structure | Config dict | Validation result with errors |
| `get_attack_graph_stats` | Get graph statistics | Config dict, optional `group_by` | Node/edge counts, zone distribution; per-group counts under `groups` with `group_by` |
| `find_attack_paths` | Find all paths between two nodes | Config dict, `source`, `target`, optional `max_paths`, `max_depth` | List of paths with cumulative CVSS |
| `analyze_critical_nodes` | Identify critical infrastructure nodes | Config dict, optional `top_n` | Ranked list of critical nodes |
| `find_chokepoints` | Find defensive chokepoint positions | Config dict, optional `top_n` | List of chokepoint nodes with impact scores |
| `analyze_centrality` | Calculate node centrality metrics | Config dict, optional `top_n` | Betweenness centrality per node |

### Threat Model Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_threat_model` | Validate threat model config structure | Config dict | Validation result with errors |
| `analyze_stride_threats` | STRIDE threat analysis per element | Config dict | Threats grouped by STRIDE category per element |
| `get_threat_model_stats` | Get model statistics | Config dict | Element counts, flow counts, boundary coverage |

### Binary Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `analyze_binary_entropy` | Entropy analysis visualization | `file_path`, optional `format`, `style` | Image file path |
| `analyze_binary_distribution` | Byte frequency distribution | `file_path`, optional `format`, `style` | Image file path |
| `analyze_binary_heatmap` | 2D byte pattern heatmap | `file_path`, optional `format`, `style` | Image file path |
| `analyze_binary_digraph` | Byte-pair plot: how often byte B follows byte A (256x256, log scale) | `file_path`, optional `format`, `style` | Image file path |
| `get_binary_stats` | Basic binary file statistics | `file_path` | File size, entropy, byte statistics |

### Cloud Diagram

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_cloud_diagram` | Validate cloud diagram config structure | Config dict | Validation result with errors |
| `get_cloud_diagram_stats` | Get diagram statistics | Config dict | Node/edge/cluster counts |
| `search_cloud_icons` | Search for cloud provider icons | `query`, optional `limit` | List of matching icon paths |
| `list_cloud_providers` | List supported cloud providers | None | List of provider names |
| `list_cloud_icons` | List all icons for a provider | `provider`, optional `category` | List of icon paths |

### Privilege Gradient Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_privilege_gradient` | Validate privilege gradient config structure | Config dict | Validation result with errors |
| `get_privilege_gradient_stats` | Get gradient statistics | Config dict, optional `group_by` | Zone count, component count, influence metrics; per-group members and inversions under `groups` with `group_by` |
| `detect_privilege_inversions` | Find trust boundary violations | Config dict | List of inversions with severity |
| `analyze_zone_influence` | Analyze cross-zone influence patterns | Config dict | Influence matrix with zone-pair metrics |

### Component Diagram Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_component_diagram` | Validate component diagram config | Config dict | Validation result with errors |
| `get_component_diagram_stats` | Get diagram statistics | Config dict | Layer count, component count, connection metrics |

### Dependency Graph Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_dependency_graph` | Validate dependency graph config | Config dict | Validation result with errors |
| `get_dependency_graph_stats` | Get graph statistics | Config dict | Module count, edge count, connectivity metrics |

### Custom Diagram

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_custom_diagram` | Validate custom diagram config | Config dict | Validation report with errors and warnings |
| `get_custom_diagram_stats` | Get diagram statistics | Config dict | Node/edge counts |
| `list_shapes` | List available node shapes | Optional `category` | List of shape names with categories |

### Kill Chain Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_kill_chain` | Validate kill chain config | Config dict | Validation result with errors |
| `get_kill_chain_stats` | Get kill chain statistics | Config dict | Technique counts, detection and mitigation coverage, active phases |
| `analyze_kill_chain_coverage` | Find defense gaps | Config dict | Undetected, unmitigated and critical-gap technique IDs |

### Incident Timeline Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_incident_timeline` | Validate incident timeline config | Config dict | Validation result with errors |
| `get_incident_timeline_stats` | Get timeline statistics | Config dict | Event and phase counts, lanes, time span, severity distribution, time to detect/contain/resolve |

### Trend Chart

| Function | Description | Input | Output |
|---|---|---|---|
| `generate_trend_chart` | Metrics over time across snapshots (Matplotlib) | Config dict (`trend`, `series` or `rows`, optional `panels`), `format` (png/pdf/svg), `style` (`tr_*`) | Image |
| `validate_trend_chart` | Validate trend chart config | Config dict | Validation result with errors |
| `get_trend_stats` | Get trend statistics | Config dict | Series, panels, points, time span; per series first, last, min, max, change |

### Vulnerability Tree Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_vuln_tree` | Validate vulnerability tree config | Config dict | Validation result with errors |
| `get_vuln_tree_stats` | Get tree statistics | Config dict | Direct/transitive/vulnerable counts, exploited CVEs, max CVSS, exposed roots, fixed versions |

### Matrix Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_matrix` | Validate matrix config | Config dict | Validation result with errors |
| `get_matrix_stats` | Get matrix statistics | Config dict | Rows, columns, cells, cells per state / column / row, worst state, weakest columns |

### Section Map Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_section_map` | Validate section map config | Config dict | Validation result with errors |
| `get_section_map_stats` | Get section map statistics | Config dict | Regions, sections, segments, regions per entropy band, small-sample and too-small counts, max entropy, top-band regions |

### Control Flow Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `import_control_flow` | radare2 / rizin JSON output to a config (parsed, never run) | `export` (text of `aaa; aflj; afbj @@F; pdfj @@F`), optional `tool` (radare2, rizin), `functions`, `runtime` | `config`, `entry`, `functions`, `external` |
| `validate_control_flow` | Validate control flow config | Config dict | Validation result with errors |
| `get_control_flow_stats` | Get control flow statistics | Config dict | Per function complexity, loops, unreachable blocks, indirect jumps, tail calls; call graph; sinks, sources, fortified calls; paths to sinks |
| `find_control_flow_paths` | Paths between blocks (or functions); control-flow reachability, not data flow | Config dict, `source`, `target`, optional `function`, `avoid`, `max_paths` (≤ 50), `max_length` (≤ 1000) | `paths`, `truncated`, `kind` |

### MAESTRO Analysis

| Function | Description | Input | Output |
|---|---|---|---|
| `validate_maestro_threat_model` | Validate MAESTRO config | Config dict | Validation result with errors |
| `get_maestro_stats` | Get threat model statistics | Config dict | Agents, assets, threats by layer and severity, unmitigated threats, patterns |
| `export_maestro` | Convert to another USecVisLib config | Config dict, `target` (stride, attack_graph, privilege_gradient) | Config dict for the matching generate tool |

---

## Utility Tools (12)

| Function | Description | Input | Output |
|---|---|---|---|
| `convert_to_mermaid` | Convert config to Mermaid diagram syntax | Config dict of any type except binary analysis; optional `viz_type` check | Mermaid string and detected `viz_type` |
| `calculate_cvss_score` | Calculate CVSS score from vector | CVSS vector string (v3.0, v3.1, or v4.0) | Score, severity, parsed components |
| `detect_config_type` | Auto-detect visualization type from config (every config-file type, including `matrix`) | Config dict | Type name with confidence level |
| `export_data` | Export visualization data | Config dict, `format` (json/yaml/csv/md) | Formatted string or file path |
| `generate_report` | Generate multi-format report | Config dict, `viz_type` (any file-based type), optional `formats` | Report directory and the files written |
| `batch_process` | Process multiple configs in parallel | `module_type` (any file-based type, including `matrix`), list of config dicts, optional `format`, `style`, `max_workers`, `render_engine` | Summary with successes and failures |
| `compare_visualizations` | Diff two visualizations | Two config dicts of the same type, `viz_type` (any file-based type) | Diff report with added/removed/changed elements |
| `compare_series` | Diff an ordered series of versions | `configs` (2 to 20, oldest first), `viz_type`, optional `labels`, `ignore_paths` | `summary` (per-step and net counts), `steps` with their changes, `overall` (net change first → last) |
| `get_interactive_model` | Interactive model of an SVG-engine picture (usecvislib 0.7.0) | `module` (attack_tree, threat_model, attack_graph, privilege_gradient, component_diagram, dependency_graph, kill_chain, incident_timeline, vuln_tree, maestro, matrix, section_map, control_flow), config dict, optional `style`, `details` (`full` / `minimal`), `options` (`mode`, `axis`, `time_format`, `group_by`, `collapse`, `max_nodes`, `keep`, `keep_ids`; control flow `view`, `function`, `code`, `focus`, `radius`) | JSON: `nodes`, `edges`, `groups`, `facets`, `views` (attack paths, critical nodes, STRIDE, coverage, impact, inversions, cycles, chains, metrics, matrix states, entropy bands, `facet_labels`) |
| `generate_engagement` | Build several pictures of one assessment and link what they share | `name`, `pictures` (each `id`, `module`, inline `config`, optional `title`, `style`, `options`), optional `description`, `link_labels`, `ignore_labels`, `format` (`html` / `json`), `details` | One HTML page with a tab per picture, or JSON with every model and the shared references |
| `validate_engagement` | Validate an engagement | Same as `generate_engagement` without `format` / `details` | Validation result with errors |
| `generate_html_report` | A picture as an HTML report with findings | `module`, config dict, optional `title`, `classification`, `footer`, `redact` (labels), `findings` (bool), `logo` (data URI only), `style`, `details`, `options` | HTML file path |
| `render_drift` | Draw what changed between two versions | `old_config`, `new_config`, `viz_type` (`attack_graph`, `privilege_gradient` or `control_flow`); optional `view`, `function` (control flow), `format`, `render_engine`, `style`, `show_unchanged` (default true), `ignore_paths`, `diff_colors`, grouping options | Image with `summary`, `has_changes`, `changes`; for gradients `inversions` (`new`, `fixed`, `changed`) |

---

## Style Discovery

Methods for discovering available style IDs, by integration:

| Method | How to List Styles |
|---|---|
| **MCP Server** | Read resource `usecvislib://styles/list` (all styles) or `usecvislib://styles/{type}` (per type, e.g. `kill-chain`, `maestro`) |
| **REST API** | `GET /styles` returns the presets per visualization type |
| **Library files** | Each module's presets are the top-level tables in `usecvislib/models/config_<module>.tml` |
| **Visually** | The [render gallery](https://vulnex.github.io/usecvislib-gallery/) shows every preset under each module's "_styles (all presets)" section |

Style ID format: `{module_prefix}_{style}` — e.g., `at_corporate`, `ag_dark`, `tm_neon`, `bv_default`.

Module prefixes: `at` (attack tree), `ag` (attack graph), `tm` (threat model), `bv` (binary visualization), `cd` (custom diagram and component diagram), `pg` (privilege gradient), `dg` (dependency graph), `kc` (kill chain), `tl` (incident timeline), `vt` (vulnerability tree), `ma` (MAESTRO). SVG-engine presets use `sv_` (e.g. `sv_default`, `sv_dark`); matrices and section maps have only `sv_*` presets. Cloud diagrams use provider icon styling and do not have style presets.

---

## Integration Methods

| Method | Best For | Setup | Tool Access |
|---|---|---|---|
| **MCP Server** | AI agents (Claude Code, Codex, OpenClaw) | `pip install usecvislib-mcp` + [agent setup](https://github.com/vulnex/usecvislib-mcp) | 79 tools, 22 resources, [10 prompts](https://github.com/vulnex/usecvislib-mcp) |
| **Python API** | Scripts, notebooks, custom apps | `pip install usecvislib` | Classes such as `AttackTrees`, `KillChain`, `MaestroThreatModel`, plus builders and `process_batch()` |
| **CLI** | Shell scripts, CI/CD pipelines | `pip install usecvislib` | `usecvis -m <mode> -i <config> -o <output> -f <format>` |
| **REST API** | Web apps, language-agnostic clients | `docker compose up -d` from the USecVisLib repo (or `uvicorn main:app` in `api/`) | HTTP endpoints, OpenAPI docs at `/docs` |

CLI modes: 0 attack tree, 1 threat model, 2 binary, 3 attack graph, 4 Mermaid, 5 cloud, 6 privilege gradient, 7 component diagram, 8 dependency graph, 9 kill chain, 10 incident timeline, 11 vulnerability tree, 12 MAESTRO. Useful flags: `-s <style>`, `-v <view>` (binary charts incl. `digraph`, timeline mode, vulnerability tree mode, MAESTRO view), `--render-engine svg`, `--shine` (deprecated), `--convert toml|json|yaml|mermaid`, `--group-by` / `--collapse` / `--max-nodes` (modes 3 and 6), `--keep` / `--keep-ids` (mode 6), `--diff <old file>` with `--changes-only` / `--diff-colors` (drift, modes 3 and 6).

---

## CI/CD Integration

Use the `usecvis` CLI to render security diagrams in CI/CD pipelines. The CLI exits non-zero when a config is invalid or rendering fails.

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
          sudo apt-get install -y graphviz
          pip install usecvislib

      - name: Render diagrams
        run: |
          mkdir -p security/diagrams
          for f in security/attack-trees/*.toml; do
            usecvis -m 0 -i "$f" -o "security/diagrams/$(basename "$f" .toml)" -f svg
          done
          for f in security/threat-models/*.toml; do
            usecvis -m 1 -i "$f" -o "security/diagrams/$(basename "$f" .toml)" -f svg -r
          done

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

OUT="./security/output"
mkdir -p "$OUT"

# Kill chain coverage view and SBOM vulnerability tree for the release report
usecvis -m 9 -i security/killchain.toml -o "$OUT/killchain" -f svg -s kc_coverage
usecvis -m 11 -i security/dependencies.toml -o "$OUT/vulntree" -f svg -v critical_path

# Interactive SVG for the docs site
usecvis -m 0 -i security/attack_tree.toml -o "$OUT/attack_tree" -f svg --render-engine svg
```

For many files of one type from Python, use `usecvislib.process_batch(module_type, input_files, output_dir)`.

---

## MCP Resource Endpoints (21)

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
| `usecvislib://schemas/kill-chain` | Kill chain / MITRE ATT&CK configuration schema |
| `usecvislib://schemas/incident-timeline` | Incident timeline configuration schema |
| `usecvislib://schemas/vuln-tree` | Vulnerability dependency tree configuration schema |
| `usecvislib://schemas/maestro` | MAESTRO agentic-AI threat model configuration schema |
| `usecvislib://schemas/matrix` | Matrix / scorecard configuration schema |
| `usecvislib://schemas/section-map` | Section map configuration schema |
| `usecvislib://schemas/trend` | Trend chart configuration schema |
| `usecvislib://schemas/control-flow` | Control flow graph configuration schema |
| `usecvislib://styles/list` | List all style presets grouped by visualization type |
| `usecvislib://styles/{visualization_type}` | List style presets for a specific visualization type |
| `usecvislib://templates/list` | List all template categories and template counts |
| `usecvislib://templates/{category}/list` | List templates in a specific category |
| `usecvislib://templates/{category}/{name}` | Get content of a specific template |
