# QSC Admin plugin for Codex

Connects Codex to QSC Admin. You need a Quasiris account with access to a QSC tenant.

To use QSC Admin in ChatGPT without a terminal, see [Connect ChatGPT](../README.md#connect-chatgpt).

## Install

If you do not have the `codex` command yet, install it on macOS or Linux with:

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
```

On Windows (PowerShell):

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://chatgpt.com/codex/install.ps1 | iex"
```

Then add the plugin:

```bash
codex plugin marketplace add quasiris/qsc-admin-mcp
codex plugin add qsc-admin@qsc
```

## Log in

```bash
codex mcp login qsc-admin
```

Log in with your Quasiris account in the browser window that opens. `codex mcp list` then shows `qsc-admin` as enabled.

Start `codex` and ask, for example: "List the search apps in my tenant."

## Update

```bash
codex plugin marketplace upgrade qsc
codex plugin add qsc-admin@qsc
```

## Remove

```bash
codex plugin remove qsc-admin@qsc
codex plugin marketplace remove qsc
```

## If something goes wrong

- **The agent does not know the QSC tools**: close Codex, open it again and start a new chat.
- **The agent cannot see or change something**: your Quasiris account may not have the rights for it in that tenant.
