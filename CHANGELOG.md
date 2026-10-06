# Changelog

All notable changes to the USecVisLib Skill are documented in this file.

## [1.4] - Unreleased

For usecvislib 0.6.0 and usecvislib-mcp 0.5.0.

### Added
- Kill chain / MITRE ATT&CK, incident timeline, vulnerability dependency tree and MAESTRO (agentic AI) coverage: selection-table rows, configuration sections with JSON snippets, and examples (`kill_chain_apt_intrusion.json`, `incident_timeline_ransomware.json`, `vuln_tree_log4shell.json`, `maestro_multi_agent_support.json`)
- Render engines section: the built-in SVG engine (`render_engine="svg"`, `sv_*` presets) and `shine`
- Workflows 5-7: Incident Response Report, Software Supply-Chain Review, Agentic AI Threat Model
- Links to the render gallery (https://vulnex.github.io/usecvislib-gallery/)
- REFERENCE.md: the 14 new MCP tools (63 total), engine options, 19 MCP resources, CLI modes and flags

### Fixed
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
