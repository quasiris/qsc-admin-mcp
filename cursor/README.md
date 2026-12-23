# QSC Admin plugin for Cursor

Connects Cursor to QSC Admin. You need a Quasiris account with access to a QSC tenant.

## Install

Choose one way.

### Only the connection

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "qsc-admin": {
      "url": "https://qsc.quasiris.de/qsc-admin-mcp",
      "auth": {
        "CLIENT_ID": "qsc-admin-mcp",
        "scopes": ["openid", "profile", "email"]
      }
    }
  }
}
```

### The full plugin, with the QSC skill

On macOS or Linux:

```bash
git clone https://github.com/quasiris/qsc-admin-mcp.git
mkdir -p ~/.cursor/plugins/local
cp -R qsc-admin-mcp/cursor ~/.cursor/plugins/local/qsc-admin
```

Then run **Developer: Reload Window** in Cursor. The plugin `qsc-admin` appears in **Customize**.

For a team, an admin can import this repository in the Cursor dashboard under **Plugins → Add Marketplace**.

## Log in

1. In Cursor open **Settings**, type `mcp` in the settings search and click **Open MCPs**.
2. Click the login button next to `qsc-admin`.
3. Log in with your Quasiris account in the browser window that opens.

Then ask, for example: "List the search apps in my tenant."

## Update

Run `git pull` in the `qsc-admin-mcp` folder, delete `~/.cursor/plugins/local/qsc-admin`, copy the `cursor` folder again and reload the window.

## Settings

The plugin setting **Admin MCP URL** is `https://qsc.quasiris.de/qsc-admin-mcp` by default. Change it only if you use another QSC installation.
