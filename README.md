# Sequential Thinking Planner MCP (`sequential-thinking`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version](https://img.shields.io/badge/Version-v1.0.0-brightgreen.svg)](./CHANGELOG.md)
[![Type](https://img.shields.io/badge/Type-mcp-7c3aed.svg)](https://marketplace.ostrojs.com/mcp/sequential-thinking)
[![Category](https://img.shields.io/badge/Category-reasoning-f59e0b.svg)](https://marketplace.ostrojs.com/mcp/sequential-thinking)
[![Marketplace](https://img.shields.io/badge/Marketplace-Ostro%20Cowork-0ea5e9.svg)](https://marketplace.ostrojs.com/mcp/sequential-thinking)
[![Team](https://img.shields.io/badge/Team-%40OstroCowork%2Fmcp-1f2937.svg)](https://github.com/OstroCowork/sequential-thinking)

Structured multi-step reasoning, hypothesis branching, and architecture revision MCP server.

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`mcp.json`](./mcp.json) | Canonical MCP server manifest, `stdio` launch configuration, and repository metadata |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history (`1.0.0` baseline) |
| [`README.md`](./README.md) | Package overview and documentation |

---

## Server Configuration

- **Extension Type:** `mcp` (`reasoning`)
- **Publisher Tier:** `official_optional` · **Audience:** `agent_callable` · **Removable:** `true`
- **Transport:** `stdio`

| Field | Value |
| :--- | :--- |
| **Command** | `npx` |
| **Arguments** | `["-y", "@modelcontextprotocol/server-sequential-thinking"]` |
| **Required Environment** | None (`requiredEnv: []`) |

---

## Capabilities & Usage

- **Iterative Thought Chains:** Enables dynamic multi-step problem decomposition, explicit hypothesis branching, and backtracking/revision before committing to an implementation plan.
- **Chat Invocation:** Attach explicitly in chat via `@mcp:sequential-thinking` or rely on automatic on-demand MCP discovery.

### Example Prompts
- `@mcp:sequential-thinking Decompose the migration from synchronous IPC handlers to streamed plugin workers and evaluate rollback branches.`
- `@mcp:sequential-thinking Step through competing cache invalidation strategies for the multi-provider model registry.`

---

## Install & Links

- **Ostro Marketplace:** [https://marketplace.ostrojs.com/mcp/sequential-thinking](https://marketplace.ostrojs.com/mcp/sequential-thinking)
- **Repository:** [https://github.com/OstroCowork/sequential-thinking](https://github.com/OstroCowork/sequential-thinking)
- **Issues:** [https://github.com/OstroCowork/sequential-thinking/issues](https://github.com/OstroCowork/sequential-thinking/issues)

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
