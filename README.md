# SynaptaGrid

Workspace Data and Automation through your own OAuth connection. This package includes one shared Agent Skills SKILL.md, portable plugin.json/mcp.json, and Claude Code/Codex adapters.

For Claude web/Desktop, add the remote connector shown in Portal > AI > Connect MCP and sign in, then upload the companion skill ZIP from https://www.synaptagrid.io/skills/synaptagrid.zip separately. A full plugin ZIP is not the standalone skill ZIP.

Claude Code: load this folder with `claude --plugin-dir <folder>` for local validation, then use `/mcp` to sign in. The same skill can be installed separately under `~/.claude/skills/synaptagrid/`. Codex: use the supported local-plugin marketplace workflow, or add the endpoint with `codex mcp add synaptagrid --url https://ai-api.synaptagrid.io/v1/egav-ai/mcp` and `codex mcp login synaptagrid`; install the same standalone skill under `~/.agents/skills/synaptagrid/`. Restart or begin a new chat after installing a skill.

Use your workspace account. Installing does not grant permissions. Platform operators need the separate SynaptaGrid Operator package.

This is a prepared public upload, not a submitted or approved listing. Review cases are planned. No demo URL, reviewer credentials or legal attestations are included. Publisher verification, policy coverage, current tool scans, dedicated reviewer access, demo and actual host review remain required before submission.
