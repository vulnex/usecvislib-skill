# Changelog

All notable changes to the USecVisLib Skill are documented in this file.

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
