# USecVisLib Skill

Domain knowledge and workflow guidance for [USecVisLib](https://github.com/vulnex/usecvislib) security visualizations.

This Skill teaches AI assistants **when** and **how** to use USecVisLib's visualization capabilities for security assessments. It covers tool selection, configuration best practices, style recommendations, and multi-step workflow orchestration.

## Contents

| File | Description |
|------|-------------|
| `SKILL.md` | Main skill prompt with domain knowledge, tool usage guides, and workflows |
| `examples/attack_tree_web_app.json` | Sample attack tree configuration |
| `examples/threat_model_microservice.json` | Sample microservice threat model (DFD + STRIDE) |
| `examples/cloud_aws_three_tier.json` | Sample AWS three-tier cloud architecture |

## What the Skill Provides

- **Visualization Selection Guide** — maps security questions to the right visualization type and MCP tools
- **Configuration Best Practices** — per-type guidance for attack trees, attack graphs, threat models, binary analysis, cloud diagrams, privilege gradients, and architecture diagrams
- **Style Recommendations** — style presets matched to audience (executive, security team, pentest report, academic, presentation)
- **Workflow Orchestration** — 4 multi-step workflows: Comprehensive Security Assessment, Binary Triage Pipeline, Cloud Security Review, Attack Surface Mapping
- **Export and Output Guidance** — data export formats, report generation, batch processing, Mermaid conversion
- **Auto-Detection Guidance** — config type detection, CVSS version detection, style fallback behavior

## Using with the MCP Server

The Skill is designed to work alongside the **[usecvislib-mcp](https://github.com/vulnex/usecvislib-mcp)** server, which provides the 49 MCP tools, 15 resources, and 6 prompt templates that the Skill references. Together they form a complete AI integration:

| Layer | Role |
|-------|------|
| **MCP Server** | Provides the tools (actions) and resources (data) — the "hands" |
| **Skill** | Provides domain expertise and workflow guidance — the "brain" |

**With both active**, the AI assistant:
1. Uses the Skill to understand the user's security question and select the right approach
2. Invokes MCP tools to generate visualizations, run analyses, and produce reports
3. Uses the Skill's context to interpret results and provide recommendations

### Setup (Skill + MCP)

1. Install and start the MCP server (see [usecvislib-mcp README](https://github.com/vulnex/usecvislib-mcp))
2. Point your AI client to this Skill's `SKILL.md` as a prompt/knowledge source

## Using Without the MCP Server

The Skill can be used standalone as a reference document for security visualization best practices, even without the MCP server running. The configuration examples and workflow patterns apply to any USecVisLib interface (Python API, CLI, REST API, Web UI).

## Using the MCP Server Without the Skill

The MCP server works independently. Without the Skill, AI assistants rely on tool descriptions and the 6 built-in MCP prompt templates for guidance. This mode is suitable for:
- Non-Claude AI clients that don't support Skills
- Automated pipelines where domain guidance isn't needed
- Developers who prefer explicit tool invocation

## License

Apache-2.0
