# Changelog

All notable changes to the USecVisLib Skill are documented in this file.

## [Unreleased]

For usecvislib 0.7.3 and the next usecvislib-mcp release.

### Added
- Control flow graphs: a selection-table row, a "Control Flow Graphs" section (radare2 / rizin / Ghidra import, blocks and edges, large functions, sinks and sources, the "reachability, not data flow" wording for any finding, patch drift, `cf_*` styles), a code step in the binary triage workflow, and `examples/control_flow_parse_packet.json`. REFERENCE.md lists `generate_control_flow`, `import_control_flow`, `validate_control_flow`, `get_control_flow_stats`, `find_control_flow_paths` and the `usecvislib://schemas/control-flow` resource (84 tools)
- `render_drift` and `get_interactive_model` take control flow graphs

## [1.7] - 2026-12-02

For usecvislib 0.7.2 and usecvislib-mcp 0.7.0.

### Added
- Trend charts: a selection-table row and a "Trend Chart" section (config, styles, Matplotlib only, using `get_trend_stats` as the answer); REFERENCE.md lists `generate_trend_chart`, `validate_trend_chart`, `get_trend_stats` and the `usecvislib://schemas/trend` resource (79 tools, 22 resources)
- `compare_series` for more than two versions: a selection-table row and a "Series of Versions" section (what the net change leaves out); REFERENCE.md lists it

## [1.6] - 2026-12-02

For usecvislib 0.7.1 and usecvislib-mcp 0.6.2.

### Changed
- `shine` is deprecated (usecvislib and usecvislib-mcp): SKILL.md, REFERENCE.md and README say so and point to `render_engine="svg"`; the skill no longer suggests `shine` for new work

## [1.5] - 2026-12-02

For usecvislib 0.7.0 and usecvislib-mcp 0.6.0. Also ships the 1.4 changes below (1.4 was not released on its own).

### Added
- Interactive output: `format="html"` (the offline interactive page) with the `details` option (`full` / `minimal`, and when to use minimal), and `get_interactive_model` (66 tools) to answer questions about a picture from its JSON model: selection-table rows, a Render Engines bullet, and an "Interactive Page and Model" section
- REFERENCE.md: `get_interactive_model` in the utility tools, the `details` engine option, `html` in the format list
- Engagements and HTML reports (75 tools): "HTML Reports" and "Engagements" sections (client-facing options, redaction, linking pictures, `ignore_labels`), a delivery step in the incident response workflow; REFERENCE.md lists `generate_engagement`, `validate_engagement`, `generate_html_report`
- Matrix / scorecard: a selection-table row, a "Matrix / Scorecard" configuration section (default hardening states, cells, `default_state`, `worst_state`, letter cells) and `examples/matrix_hardening_scorecard.json`; REFERENCE.md lists `generate_matrix`, `validate_matrix`, `get_matrix_stats`
- Section maps: a selection-table row, a "Section Maps" section (regions, bands, verdict, the packing hint) with `examples/section_map_packed_elf.json`, and a step in the binary triage workflow; REFERENCE.md lists `generate_section_map`, `validate_section_map`, `get_section_map_stats`
- Incident timelines of short runs: `axis` (relative, ordinal) and `time_format`, lanes instead of prefixes in titles, and event `attrs` for linking back to records
- Kill chains: `killchain.legend` when "detected" means "observed" rather than a defender's coverage
- REFERENCE.md: 21 MCP resources (matrix and section-map schemas); `get_interactive_model` modules and options; `matrix` in `batch_process` and `detect_config_type`

### Changed
- Requires usecvislib 0.7.0 or later

## [1.4] - Not released separately (shipped in 1.5)

For usecvislib 0.6.1 and usecvislib-mcp 0.5.0.

### Added
- Kill chain / MITRE ATT&CK, incident timeline, vulnerability dependency tree and MAESTRO (agentic AI) coverage: selection-table rows, configuration sections with JSON snippets, and examples (`kill_chain_apt_intrusion.json`, `incident_timeline_ransomware.json`, `vuln_tree_log4shell.json`, `maestro_multi_agent_support.json`)
- Render engines section: the built-in SVG engine (`render_engine="svg"`, `sv_*` presets) and `shine`
- Workflows 5-7: Incident Response Report, Software Supply-Chain Review, Agentic AI Threat Model
- Links to the render gallery (https://vulnex.github.io/usecvislib-gallery/)
- Drift: `render_drift` (usecvislib-mcp 0.5.0, 65 tools) in the selection table, a "Drift Picture" section next to comparing versions, Workflow 8 (Re-assessment), and the reference
- Grouping for large graphs: `group_by`, `collapse`, `max_nodes` on attack graphs and privilege gradients, `keep` / `keep_ids` on privilege gradients, per-group statistics (`group_by` on the stats tools); a grouping options table in REFERENCE.md
- Privilege gradients with the SVG engine (`render_engine`), and `render_engine` on `batch_process`
- Kill chains: the `atlas` framework (MITRE ATLAS); inferred (hypothesis) techniques, exploits and edges; multi-source findings (`sources`, `source_count`)
- REFERENCE.md: the CLI grouping, keep and drift flags
- REFERENCE.md: the 14 new MCP tools (63 total), engine options, 19 MCP resources, CLI modes and flags

### Fixed
- Privilege gradient zones used `level`, which the library ignores (it reads `trust_level`): every zone sat at trust 0, so no inversion was ever found. The configuration snippet and `examples/privilege_gradient_web.json` now use `trust_level` (the example now shows 5 inversions instead of none)
- Inversions were described as flows from higher to lower trust; they are influences from a lower-trust zone into a higher-trust one, with severity from the trust gap
- Examples that did not work with the library: `component_diagram_layered.json` (old dict format, rendered empty), `custom_diagram_flowchart.json` (not schema-driven, crashed), `cloud_aws_three_tier.json` (nested `children` clusters, which the library does not support). All 12 config examples now validate and render; `dependency_graph_modules.json` moved to the canonical `title`/`modules` list format
- Component diagram, dependency graph, custom diagram and cloud cluster sections documented formats the library does not read
- Style prefixes: component diagrams use `cd`, not `cmp`; added `kc`, `tl`, `vt`, `ma` and `sv`
- Style discovery: removed a nonexistent Python module (`usecvislib.styles`) and CLI subcommand (`usecvislib styles list`), and the claim that an invalid style ID returns the valid list (it falls back to the default with a warning)
- Integration and CI/CD examples used CLI subcommands that do not exist (`usecvislib validate`, `batch`, `report`, `serve`); they now use the real `usecvis` CLI, verified against the bundled templates
- Quick start: `usecvislib-mcp` takes no `serve` argument
- `convert_to_mermaid`, `detect_config_type`, `generate_report` and `compare_visualizations` now document every type they support (usecvislib-mcp 0.5.0); added a section on comparing versions
- Binary analysis: the byte-pair digraph (`analyze_binary_digraph`) in the selection table, binary section, triage workflow and reference (64 tools); `analyze_binary_all` returns five charts; the binary tools take `format` and `style`, not `block_size`

## [1.3] - 2026-03-01

### Changed
- Moved agent adapter files (`agents/`) to the [usecvislib-mcp](https://github.com/vulnex/usecvislib-mcp) repo — MCP connection setup belongs with the MCP server package
- Updated README.md and CONTRIBUTING.md to link to usecvislib-mcp for agent setup

### Fixed
- Binary analysis style prefix in example: `ba_default` → `bv_default` to match the actual library prefix
- `generate_cloud_diagram` input in REFERENCE.md: marked `clusters` as optional (was incorrectly implied as required)
- Added version field to SKILL.md YAML frontmatter
- Linked MCP prompts claim in REFERENCE.md to usecvislib-mcp repo (prompts are defined there, not here)

## [1.2] - 2026-02-28

### Added
- Validation and error handling guide (SKILL.md section 7) with common errors table
- Performance guidance (SKILL.md section 8) covering config size limits, processing expectations, and memory considerations
- Troubleshooting section (SKILL.md section 9) for MCP connection, generation failures, and config debugging
- Optional field documentation for all visualization types in SKILL.md
- CI/CD integration examples (GitHub Actions + generic shell script) in REFERENCE.md
- CONTRIBUTING.md with contribution guidelines
- This CHANGELOG.md

### Fixed
- Clarified generation tool parameter note in REFERENCE.md — `analyze_binary_all` and `render_mermaid` have different signatures from the config-based generators
- Added REFERENCE.md mention to `agents/claude.md` for consistency with other agent configs

## [1.1] - 2025-01-15

### Added
- Agent-agnostic framing — SKILL.md and REFERENCE.md are now universal across all agents
- Cursor agent adapter (`agents/cursor.md`)
- Windsurf agent adapter (`agents/windsurf.md`)
- Complete tool catalog in REFERENCE.md (49 tools, 15 MCP resources)
- Style discovery section with per-integration methods
- Integration methods comparison table
- 9 example JSON configurations covering all visualization types

### Changed
- Expanded SKILL.md with configuration best practices, workflow orchestration, export guidance, and auto-detection guidance
- Restructured from Claude Code-specific to agent-agnostic architecture

### Fixed
- Tool catalog entries corrected against actual USecVisLib codebases
- Style prefixes aligned with library module naming
- MCP resource URIs validated against server implementation

## [1.0] - 2024-12-01

### Added
- Initial release of USecVisLib Skill
- Core visualization selection guide
- Claude Code agent adapter (`agents/claude.md`)
- OpenAI Codex adapter (`agents/openai.yaml`)
- OpenClaw adapter (`agents/openclaw.md`)
