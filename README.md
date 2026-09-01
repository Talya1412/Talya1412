<div align="center">

# Talya1412

Building dev tools that make supply chains less fragile.

</div>

---

## What I build

**[mcpdoctor](https://github.com/Talya1412/mcpdoctor)** - the `npm audit` for MCP server stacks. One command finds stale, insecure, missing, and unreachable servers in agent configurations.

**[repomark](https://github.com/Talya1412/repomark)** - an offline, evidence-first CLI for repository readiness and regression checks. It scans local files and Git metadata, explains every score with evidence, and produces terminal, Markdown, HTML, JSON, and SVG reports.

```sh
npx repomark .
```

**[nexus-mcp](https://github.com/Talya1412/nexus-mcp)** - 135 MCP tools for the Nexus Mods API (REST v1 + GraphQL v2), published on PyPI as [`nexus-mods-mcp`](https://pypi.org/project/nexus-mods-mcp/). TTL caching that respects API quotas, optional OAuth2 with auto-refresh, and checksum-verified mod downloads.

```sh
uvx --from nexus-mods-mcp nexus-mcp
```

## Focus

- Supply-chain and repository health tooling
- TypeScript and Node.js CLIs
- Python MCP servers and API integrations
- Offline-first developer workflows
- Evidence-based diagnostics and automation

## Selected projects

| Project | What it does | Stack |
| --- | --- | --- |
| [mcpdoctor](https://github.com/Talya1412/mcpdoctor) | Audit MCP server configurations | TypeScript, Node.js |
| [repomark](https://github.com/Talya1412/repomark) | Score repository readiness with local evidence | TypeScript, Node.js |
| [nexus-mcp](https://github.com/Talya1412/nexus-mcp) | Nexus Mods API as an MCP server (135 tools) | Python, FastMCP |

---

<div align="center">
<i>Tools should explain what they know, what they found, and what needs attention.</i>
</div>
