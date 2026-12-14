# RelayShield Screen GitHub Action

Screen an MCP server, URL, wallet, or email against RelayShield live threat intel in CI. Free, no account, no API key. The step fails when the verdict is flagged (exit 1), when the check did not run (exit 2), or when quarantined (exit 3). The best verdict is unknown; nothing is ever called safe.

```yaml
- name: Screen the MCP server
  uses: relayshield/relayshield-screen-action@v1
  with:
    target: "https://example-mcp-server.com/mcp"
    type: "mcp-server"
```

CLI and docs: https://github.com/relayshield/relayshield-firewall. If this saves you from one poisoned server, star that repo so other MCP builders find it.
