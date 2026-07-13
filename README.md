# mulesoft-dev

A Claude Code plugin for MuleSoft / Anypoint Platform development: Mule 4 flows, DataWeave, MUnit testing, and API-led connectivity.

## Structure

```
.claude-plugin/plugin.json   Plugin manifest
commands/                    Slash commands
  mule-create-flow.md          /mule-create-flow — scaffold a Mule 4 flow
  mule-deploy.md                /mule-deploy — deploy to Anypoint Platform
  mule-test.md                  /mule-test — run/scaffold MUnit tests
  dataweave-transform.md        /dataweave-transform — write/debug DataWeave
agents/
  mulesoft-reviewer.md         Subagent for reviewing Mule XML, DataWeave, and API specs
skills/
  dataweave-scripting/         DW 2.0 syntax and patterns
  mule4-connectors/            Connector config, reconnection, pooling
  munit-testing/               MUnit suite structure and mocking
  api-led-design/              Experience/Process/System API layering
  mule-flows-design/           Flow/file structure, naming, and docs for agent-readable projects
.mcp.json                    Placeholder MCP server config for Anypoint Platform APIs
```

## Setup

1. Install locally for development:
   ```
   /plugin marketplace add <path-to-this-directory>
   /plugin install mulesoft-dev@<marketplace-name>
   ```
2. `.mcp.json` is a placeholder — it has no working server configured. Either remove it if you don't need live Anypoint Platform access, or point `command`/`args` at an MCP server that wraps the Anypoint Platform REST APIs, supplying credentials via environment variables (`ANYPOINT_CLIENT_ID`, `ANYPOINT_CLIENT_SECRET`, `ANYPOINT_ORG_ID`) — never commit real secrets.

## Notes

- Commands assume a standard Mule 4 Maven project layout (`src/main/mule`, `src/main/resources/dw`, `src/test/munit`).
- The `mulesoft-reviewer` agent is read-only (Read/Grep/Glob) and intended to be invoked proactively after changes to Mule config, DataWeave, or API spec files.
