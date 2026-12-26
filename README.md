# ReportUp Business Analyst MCP

ReportUp Business Analyst lets you read and manage your operational review workspace directly from your AI assistant. Browse spaces, projects, observations, document versions, and takeaways, and create or update findings within your existing ReportUp permissions using OAuth 2.1. Scoped strictly to ReportUp's Business Analyst capabilities.

## Remote MCP Endpoint

- **URL:** `https://app.reportup.gr/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** OAuth 2.1 (PKCE `S256`, Dynamic Client Registration, RBAC-scoped `mcp:read` and `mcp:write`)
- **OAuth Discovery:** `https://app.reportup.gr/.well-known/oauth-authorization-server`

## Quick Connect

### Cursor
Open in Cursor using the one-click install link from your ReportUp **Workspace -> Connected Apps** page, or add the server to `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "reportup-business-analyst": {
      "url": "https://app.reportup.gr/mcp"
    }
  }
}
```

### VS Code / GitHub Copilot
Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "reportup-business-analyst": {
      "type": "http",
      "url": "https://app.reportup.gr/mcp"
    }
  }
}
```

### ChatGPT
Open **Settings -> Connectors -> Create**, enter `https://app.reportup.gr/mcp`, choose **OAuth**, and approve your Business Analyst access.

### Claude
Open **Settings -> Connectors -> Add custom connector**, enter `https://app.reportup.gr/mcp`, and sign in with your ReportUp account.

### Grok
Add a remote MCP connector pointing to `https://app.reportup.gr/mcp` and complete OAuth sign-in to authorize Business Analyst access.

## Capabilities (Business Analyst Only)

- **Read:** `get_capabilities`, `list_spaces`, `get_space`, `list_projects`, `get_project`, `list_artifacts`, `list_artifact_versions`, `get_artifact_version`, `get_latest_artifact_version`, `list_take_aways`, `get_observation_context`, `get_project_context`
- **Write (requires `write:mcp` RBAC + `mcp:write` OAuth scope):** `create_space`, `update_space`, `create_project`, `update_project`, `create_artifact`, `update_artifact_title`, `create_artifact_version`, `upload_artifact_image`, `create_take_away`, `update_take_away`, `archive_take_away`

## Security & Network Disclosure

- Connects only to `https://app.reportup.gr/mcp` (and ReportUp OAuth 2.1 endpoints on `https://app.reportup.gr`).
- Runs zero local shell commands, scripts, or hooks.
- Every tool call enforces live ReportUp RBAC and per-space/project/observation access grants; connections can be scoped or revoked anytime from **Workspace -> Connected Apps**.

## License

MIT
