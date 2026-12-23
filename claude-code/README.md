# QSC Admin plugin for Claude Code

Connects Claude Code to QSC Admin. You need a Quasiris account with access to a QSC tenant.

## Install

In a terminal:

```bash
claude plugin marketplace add quasiris/qsc-admin-mcp
claude plugin install qsc-admin@qsc
```

Or inside Claude Code:

```text
/plugin marketplace add quasiris/qsc-admin-mcp
/plugin install qsc-admin@qsc
```

## Log in

1. Start `claude` and run `/mcp`.
2. Select `qsc-admin` and choose **Authenticate**.
3. Log in with your Quasiris account in the browser window that opens.

Then ask, for example: "List the search apps in my tenant."

## Update

```bash
claude plugin marketplace update qsc
claude plugin update qsc-admin@qsc
```

Restart Claude Code afterwards.

## Remove

```bash
claude plugin uninstall qsc-admin@qsc
claude plugin marketplace remove qsc
```

## Settings

**Admin MCP URL** is `https://qsc.quasiris.de/qsc-admin-mcp` by default. Change it only if you use another QSC installation: run `/plugin configure qsc-admin@qsc`.

## If something goes wrong

- **The login does not finish**: the login uses port 3118 on your computer. Close other Claude Code logins and try again.
- **The agent cannot see or change something**: your Quasiris account may not have the rights for it in that tenant.
