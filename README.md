# dotCMS Agent Toolkit (archived)

The dotCMS agent skills now ship with the dotCMS MCP server. This repository is no longer maintained.

## Where things went

| What | Now |
|---|---|
| `dotcms-best-practices`, `dotcms-create-sites` | Served by [`@dotcms/mcp-server`](https://www.npmjs.com/package/@dotcms/mcp-server) through the [MCP Skills extension](https://modelcontextprotocol.io/extensions/skills/overview). Source: [`core-web/apps/mcp-server/src/skills`](https://github.com/dotCMS/core/tree/main/core-web/apps/mcp-server/src/skills) in `dotCMS/core`. |
| `npx skills add dotCMS/agent-toolkit` | Not needed. A client that supports the MCP Skills extension gets the skills when it connects to the server. |
| Claude Code, Cursor and Codex plugins | Replaced by `npx dotcms agent setup`, which mints a token and configures the server in your editor. |

## Set up

```bash
npx dotcms agent setup
```

Full guide: [dev.dotcms.com/docs/mcp-server](https://dev.dotcms.com/docs/mcp-server).

## License

MIT — see [LICENSE](LICENSE). The skills' history up to the move stays in this repository's commits.
