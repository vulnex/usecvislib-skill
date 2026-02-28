# Contributing to USecVisLib Skill

Thank you for your interest in contributing. This guide covers how to add new content, submit changes, and maintain consistency.

## Ways to Contribute

### Add a New Agent Adapter

1. Create `agents/<agent-name>.md` (or `.yaml` for declarative formats)
2. Include:
   - MCP server configuration for that agent
   - How the agent loads skill knowledge (equivalent of ingesting `SKILL.md`)
   - How the agent connects to tools
3. No changes to `SKILL.md` or `REFERENCE.md` are needed — they are agent-agnostic
4. Update the agent table in `README.md`

### Add or Improve Examples

- Place example configs in `examples/` as JSON files
- Name format: `{viz_type}_{scenario}.json` (e.g., `attack_tree_web_app.json`)
- Use realistic but fictional data (RFC 1918 IPs, placeholder CVEs)
- Ensure configs validate successfully against their type's `validate_*` tool
- Reference new examples from the relevant section in `SKILL.md`

### Improve Documentation

- **SKILL.md**: Domain knowledge, best practices, and workflows
- **REFERENCE.md**: Tool signatures, integration methods, and MCP resources
- Keep content agent-agnostic — avoid referencing specific agent features in SKILL.md or REFERENCE.md

## Guidelines

### Style

- Use concise, technical language
- Prefer tables for structured comparisons
- Include JSON snippets inline for config guidance (keep them short — full examples go in `examples/`)
- Use present tense and active voice

### JSON Examples

- All JSON must be valid (no trailing commas, no comments)
- Use 2-space indentation
- Include all required fields; mark optional fields clearly
- Use descriptive IDs (`web_server`, not `n1`)

### Commit Messages

- Use imperative mood: "Add X", "Fix Y", "Update Z"
- Keep the subject line under 72 characters
- Reference the affected files or sections in the body if helpful

## Submitting Changes

1. Fork the repository at <https://github.com/vulnex/usecvislib-skill>
2. Create a feature branch from `main`
3. Make your changes
4. Verify all JSON examples are valid: `python3 -m json.tool examples/*.json`
5. Submit a pull request with a clear description of what changed and why

## Architecture Principles

- **Agent-agnostic core**: `SKILL.md` and `REFERENCE.md` must never contain agent-specific instructions
- **Agent adapters are thin**: Each `agents/*.md` file only covers connection setup, not domain knowledge
- **Examples are self-contained**: Each JSON file should work independently without external dependencies
- **Tool names are library-defined**: Never invent tool names — they come from the USecVisLib codebase

## License

By contributing, you agree that your contributions will be licensed under the Apache-2.0 license.
