# USecVisLib Skill

[![GitHub](https://img.shields.io/github/license/vulnex/usecvislib-skill)](https://github.com/vulnex/usecvislib-skill)

Domain knowledge and workflow guidance for [USecVisLib](https://github.com/vulnex/usecvislib) security visualizations — usable by any AI agent or as a standalone reference.

## Contents

| File | Description |
|------|-------------|
| `SKILL.md` | Core skill — visualization selection, config best practices, workflows |
| `REFERENCE.md` | Complete tool catalog (49 tools), style discovery, integration methods, CI/CD examples |
| `examples/` | Sample JSON configs for all 9 visualization types |
| `CHANGELOG.md` | Version history and release notes |
| `CONTRIBUTING.md` | Contribution guidelines for new agents, examples, and documentation |
| `agents/claude.md` | Claude Code setup (MCP config, resource URIs, permissions) |
| `agents/cursor.md` | Cursor setup (MCP config, rules file) |
| `agents/windsurf.md` | Windsurf setup (MCP config, Cascade rules) |
| `agents/openai.yaml` | OpenAI Codex MCP dependency declaration |
| `agents/openclaw.md` | OpenClaw setup (MCP config or ClawHub install) |

## Quick Start

### 1. Install prerequisites

```bash
# Skill (https://github.com/vulnex/usecvislib-skill — this repo)
# Clone or install via your agent's skill mechanism (see step 2)

# Library (https://github.com/vulnex/usecvislib)
pip install usecvislib

# MCP server (https://github.com/vulnex/usecvislib-mcp)
pip install usecvislib-mcp

# Graphviz (required for rendering)
brew install graphviz        # macOS
# apt install graphviz       # Linux
# choco install graphviz     # Windows

# Optional: Mermaid CLI (only needed for render_mermaid)
npm install -g @mermaid-js/mermaid-cli
```

### 2. Configure your agent

Follow the setup guide for your agent:

| Agent | Setup Guide |
|-------|-------------|
| Claude Code | [`agents/claude.md`](agents/claude.md) |
| Cursor | [`agents/cursor.md`](agents/cursor.md) |
| Windsurf | [`agents/windsurf.md`](agents/windsurf.md) |
| OpenAI Codex | [`agents/openai.yaml`](agents/openai.yaml) |
| OpenClaw | [`agents/openclaw.md`](agents/openclaw.md) |

### 3. Verify

```bash
# Confirm the MCP server starts
usecvislib-mcp serve
```

Once your agent connects, all 49 tools (e.g., `generate_attack_tree`, `analyze_binary_entropy`) are available.

## Supported Agents

| Agent | Setup File | Integration |
|-------|-----------|-------------|
| Claude Code | `agents/claude.md` | MCP server + skill install |
| Cursor | `agents/cursor.md` | MCP server + rules file |
| Windsurf | `agents/windsurf.md` | MCP server + Cascade rules |
| OpenAI Codex | `agents/openai.yaml` | MCP dependency declaration |
| OpenClaw | `agents/openclaw.md` | MCP config or ClawHub |
| Any AgentSkills-compatible | — | Load `SKILL.md` as knowledge, connect tools via MCP |

## Architecture

```
┌─────────────────────────────────────────────────┐
│  USecVisLib (Python library)                    │
│  Core engine: 9 visualization types, styles,    │
│  analysis algorithms, export formats            │
└───────────┬──────────┬──────────┬───────────────┘
            │          │          │
     ┌──────▼──┐  ┌────▼────┐  ┌─▼──────┐
     │MCP Server│  │   CLI   │  │REST API│  ← Integration layer
     │(49 tools)│  │         │  │        │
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
- **Configuration Best Practices** — per-type guidance for all 9 visualization types with inline JSON snippets
- **Style Recommendations** — style presets matched to audience (executive, SOC, pentest, academic)
- **Workflow Orchestration** — 4 multi-step workflows: Comprehensive Security Assessment, Binary Triage Pipeline, Cloud Security Review, Attack Surface Mapping
- **Export and Output Guidance** — data export formats, report generation, batch processing, Mermaid conversion
- **Auto-Detection Guidance** — config type detection, CVSS version detection, style fallback behavior

## Using Without an Agent

The skill files work as standalone documentation:

- **SKILL.md** — read for visualization best practices, config schemas, and workflow patterns
- **REFERENCE.md** — look up tool signatures, style IDs, and integration options
- **examples/** — copy and adapt JSON configs for any USecVisLib interface (Python API, CLI, REST)

No AI agent is required. The knowledge applies to any USecVisLib integration method.

## Adding Support for a New Agent

1. Create `agents/<agent-name>.md` (or `.yaml`) with connection instructions
2. Document how the agent loads skill knowledge (equivalent of `SKILL.md` as a prompt)
3. Document how the agent connects to tools (MCP server, direct API, etc.)
4. No changes to `SKILL.md` or `REFERENCE.md` needed — they are agent-agnostic

## Links

| Resource | URL |
|----------|-----|
| This skill repo | <https://github.com/vulnex/usecvislib-skill> |
| USecVisLib library | <https://github.com/vulnex/usecvislib> |
| MCP server | <https://github.com/vulnex/usecvislib-mcp> |

## License

Apache-2.0
