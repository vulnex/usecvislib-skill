# USecVisLib Skill

[![GitHub](https://img.shields.io/github/license/vulnex/usecvislib-skill)](https://github.com/vulnex/usecvislib-skill)

Domain knowledge and workflow guidance for [USecVisLib](https://github.com/vulnex/usecvislib) security visualizations — usable by any AI agent or as a standalone reference.

See every template and style preset rendered in the **[USecVisLib gallery](https://vulnex.github.io/usecvislib-gallery/)**.

## Contents

| File | Description |
|------|-------------|
| `SKILL.md` | Core skill — visualization selection, config best practices, workflows |
| `REFERENCE.md` | Complete tool catalog (75 tools), render engines, style discovery, integration methods, CI/CD examples |
| `examples/` | Sample JSON configs for 12 visualization types plus a binary-triage workflow; each validates and renders with usecvislib 0.6 |
| `CHANGELOG.md` | Version history and release notes |
| `CONTRIBUTING.md` | Contribution guidelines for examples and documentation |

## Quick Start

### 1. Install prerequisites

```bash
# Skill (https://github.com/vulnex/usecvislib-skill — this repo)
# Clone or install via your agent's skill mechanism (see step 2)

# Library (https://github.com/vulnex/usecvislib), 0.7.0 or later
pip install "usecvislib>=0.7.0"

# MCP server (https://github.com/vulnex/usecvislib-mcp), 0.5.0 or later
pip install "usecvislib-mcp>=0.5.0"

# Graphviz (required for rendering)
brew install graphviz        # macOS
# apt install graphviz       # Linux
# choco install graphviz     # Windows

# Optional: Mermaid CLI (only needed for render_mermaid)
npm install -g @mermaid-js/mermaid-cli
```

### 2. Configure your agent

See the [usecvislib-mcp](https://github.com/vulnex/usecvislib-mcp) repo for agent-specific MCP server setup (Claude Code, Cursor, Windsurf, OpenAI Codex, OpenClaw).

### 3. Verify

```bash
# Confirm the MCP server starts (stdio transport; Ctrl+C to stop)
usecvislib-mcp
```

Once your agent connects, all 75 tools (e.g., `generate_attack_tree`, `generate_maestro_threat_model`) are available.

## Supported Agents

| Agent | Integration |
|-------|-------------|
| Claude Code | MCP server + skill install |
| Cursor | MCP server + rules file |
| Windsurf | MCP server + Cascade rules |
| OpenAI Codex | MCP dependency declaration |
| OpenClaw | MCP config or ClawHub |
| Any AgentSkills-compatible | Load `SKILL.md` as knowledge, connect tools via MCP |

Agent-specific MCP configuration lives in the [usecvislib-mcp](https://github.com/vulnex/usecvislib-mcp) repo.

## Architecture

```
┌─────────────────────────────────────────────────┐
│  USecVisLib (Python library)                    │
│  Core engine: 13 visualization types, styles,   │
│  analysis algorithms, export formats            │
└───────────┬──────────┬──────────┬───────────────┘
            │          │          │
     ┌──────▼──┐  ┌────▼────┐  ┌─▼──────┐
     │MCP Server│  │   CLI   │  │REST API│  ← Integration layer
     │(75 tools)│  │         │  │        │  (agent setup in usecvislib-mcp)
     └──────┬───┘  └────┬────┘  └─┬──────┘
            │          │          │
     ┌──────▼──────────▼──────────▼───────┐
     │  This Skill (SKILL.md + REFERENCE) │  ← Domain knowledge
     │  Agent-agnostic guidance            │
     └──────┬──────────┬──────────┬───────┘
            │          │          │
     ┌──────▼──┐  ┌────▼────┐  ┌──▼───┐  ┌───▼────┐  ┌─▼────────┐
     │  Claude  │  │  Codex  │  │Cursor│  │Windsurf│  │ OpenClaw  │  ← Agents
     │  Code    │  │         │  │      │  │        │  │           │
     └─────────┘  └─────────┘  └──────┘  └────────┘  └───────────┘
```

**Key insight:** Tool function names (e.g., `generate_attack_tree`) are library-defined, not agent-defined. Every agent connecting to the same USecVisLib backend sees the same function names. The skill's tool references are universal — only the connection method differs per agent.

## What the Skill Provides

- **Visualization Selection Guide** — maps security questions to the right visualization type and tools
- **Configuration Best Practices** — per-type guidance for 13 visualization types (including kill chains, incident timelines, vulnerability dependency trees and MAESTRO agentic-AI threat models) with inline JSON snippets
- **Style Recommendations and Render Engines** — style presets matched to audience, when to use the built-in SVG engine (`render_engine="svg"`; `shine` is deprecated), and interactive output (`format="html"`, `get_interactive_model`)
- **Workflow Orchestration** — 7 multi-step workflows: Comprehensive Security Assessment, Binary Triage Pipeline, Cloud Security Review, Attack Surface Mapping, Incident Response Report, Software Supply-Chain Review, Agentic AI Threat Model
- **Export and Output Guidance** — data export formats, report generation, batch processing, Mermaid conversion
- **Auto-Detection Guidance** — config type detection, CVSS version detection, style fallback behavior
- **Validation and Error Handling** — validation tools and common error resolution
- **Performance Guidance** — config size limits, processing expectations, memory considerations
- **Troubleshooting** — MCP connection issues, generation failures, config debugging

## Using Without an Agent

The skill files work as standalone documentation:

- **SKILL.md** — read for visualization best practices, config schemas, and workflow patterns
- **REFERENCE.md** — look up tool signatures, style IDs, and integration options
- **examples/** — copy and adapt JSON configs for any USecVisLib interface (Python API, CLI, REST)

No AI agent is required. The knowledge applies to any USecVisLib integration method.

## Adding Support for a New Agent

Agent-specific MCP setup guides live in the [usecvislib-mcp](https://github.com/vulnex/usecvislib-mcp) repo. To add a new agent:

1. Add a setup guide in the `usecvislib-mcp` repo with MCP connection instructions
2. Document how the agent loads skill knowledge (equivalent of `SKILL.md` as a prompt)
3. No changes to `SKILL.md` or `REFERENCE.md` needed — they are agent-agnostic

## Links

| Resource | URL |
|----------|-----|
| This skill repo | <https://github.com/vulnex/usecvislib-skill> |
| USecVisLib library | <https://github.com/vulnex/usecvislib> |
| MCP server | <https://github.com/vulnex/usecvislib-mcp> |
| Render gallery | <https://vulnex.github.io/usecvislib-gallery/> |

## License

Apache-2.0
