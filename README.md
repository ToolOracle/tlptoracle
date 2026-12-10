# 🎯 tlptOracle

> **Status (2026-12-10): on hold.** The tools of this server currently answer `tool_unavailable` (only the health check responds); they are not available for use and are not sold. The endpoint below is kept for reference. Current tool classes (FREE / PAID / HOLD): https://tooloracle.io/.well-known/x402.json (`routes[].commercial_class`)

**DORA Execution MCP Server** | Part of [ToolOracle](https://tooloracle.io)

![Tools](https://img.shields.io/badge/MCP_Tools-10-10B898?style=flat-square)
![Status](https://img.shields.io/badge/Status-On_hold-9E9E9E?style=flat-square)
![Bus](https://img.shields.io/badge/Oracle_Bus-Connected-00C853?style=flat-square)

## Quick Connect (on hold: tools answer `tool_unavailable`)

```bash
# Claude Desktop / Cursor / Windsurf
npx -y mcp-remote https://tooloracle.io/tlpt/mcp/
```

```json
// claude_desktop_config.json
{
  "mcpServers": {
    "tlptoracle": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://tooloracle.io/tlpt/mcp/"]
    }
  }
}
```

## Tools (10)

| Tool | Description |
|------|-------------|
| `register_exercise` | Register a TLPT/pentest exercise. |
| `phase_tracker` | Track TIBER-EU 8-phase lifecycle. |
| `threat_profile` | Define threat landscape for TLPT scoping. |
| `team_assignment` | Manage Red/Blue/White/Purple team assignments. |
| `finding_register` | Log a pentest/TLPT finding. |
| `remediation_plan` | Track remediation of TLPT findings. Set add=true to create. |
| `evidence_bundle` | Compile TLPT evidence for authority attestation. |
| `test_calendar` | Annual testing schedule and compliance check. |
| `tlpt_readiness` | Assess organizational readiness for a TLPT exercise. |
| `health_check` | Server status. |

## Pricing

Not available while on hold (no free tier, no paid tier). ToolOracle's paid endpoints (x402-v2, USDC on Base) are listed at https://tooloracle.io/.well-known/x402.

## Part of ToolOracle

tlptOracle is one of **42 specialized MCP servers** in the [ToolOracle](https://tooloracle.io) ecosystem.

### DORA Coverage

**Related Oracles:**
- [FeedOracle](https://feedoracle.io) — Evidence-grade compliance data infrastructure
- [ToolOracle](https://tooloracle.io) — MCP server platform

## Links

- 🌐 Endpoint (on hold): `https://tooloracle.io/tlpt/mcp/`
- 📚 Docs: [tooloracle.io/docs](https://tooloracle.io/docs)
- 🏠 Platform: [tooloracle.io](https://tooloracle.io)

---

*Built by [FeedOracle](https://feedoracle.io) — Evidence by Design*
