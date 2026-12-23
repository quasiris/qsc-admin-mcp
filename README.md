# QSC Admin for AI agents

Work with [Quasiris Search Cloud](https://qsc.quasiris.de) (QSC) from your AI agent: create search apps, feed data, upload files, run searches and change the configuration, in plain language.

This repository contains plugins for Claude Code, Codex and Cursor. They connect the agent to the QSC Admin MCP server and add a skill that teaches it how to use QSC. ChatGPT connects to the same server without a plugin.

**You need** a Quasiris account with access to a QSC tenant. The agent can only do what your account is allowed to do.

## Install

| Agent | Guide |
|---|---|
| ChatGPT | [Connect ChatGPT](#connect-chatgpt) |
| Claude Code | [claude-code/README.md](claude-code/README.md) |
| Codex | [codex/README.md](codex/README.md) |
| Cursor | [cursor/README.md](cursor/README.md) |

For any other agent that supports remote MCP servers with OAuth, use:

| Setting | Value |
|---|---|
| Server URL | `https://qsc.quasiris.de/qsc-admin-mcp` |
| Transport | Streamable HTTP |
| OAuth client ID | `qsc-admin-mcp` (no client secret) |
| Scopes | `openid profile email` |

The login works only if QSC allows the redirect URL of that agent.

### Connect ChatGPT

You do this once, in the browser.

1. On [chatgpt.com](https://chatgpt.com) open **Plugins**, click **Add** and select **Add custom MCP server**.
2. Fill in:
   - **Name**: `QSC Admin`
   - **Connection**: **Server URL** `https://qsc.quasiris.de/qsc-admin-mcp`
   - **Authentication**: **OAuth**
3. Open **Advanced OAuth settings** and set:
   - **Registration method**: **User-Defined OAuth Client**
   - **OAuth client ID**: `qsc-admin-mcp`
   - **OAuth client secret**: leave empty
   - **Token endpoint auth method**: `none`
   - **Default scopes**: `openid`, `profile` and `email` are ticked

   Leave everything else as it is.
4. Tick **I understand and want to continue** and click **Create as a plugin**.
5. Click **Connect QSC Admin** and log in with your Quasiris account.
6. In a new chat type `@QSC`, pick **QSC Admin** and write your request.

If **Add custom MCP server** is missing, turn on **Developer mode** in the ChatGPT settings. In a company workspace an admin may have to allow it.

## Try it

> Using the qsc-admin tools, create a search app called `animals`. Feed 20 search documents about animals (name, species, habitat, diet, short description). Then run a test search for "big cats" and give me the search URL.

This creates a real search app in your tenant. Other things to ask:

- "List the search apps in my tenant."
- "Upload the PDF files in this folder to the search app `manuals`." (needs an agent that can read your files)
- "Show the feeding progress."

If you have access to several tenants, name the one you mean.

## Two kinds of documents

"Document" means two things in QSC. Say which one you mean, so that the agent picks the right way:

- **Asset documents** are files: PDF, DOCX, PPTX, XLSX, TXT, images, scans. QSC extracts their text, and each file becomes one search document.
- **Search documents** are JSON records in the search index. They are what a search returns.

Loading a data file of search documents into a search app replaces **all** search documents in that app.

## Security

- You log in on the Quasiris login page. The plugins contain no passwords or keys.
- The agent can change and delete data in your tenant. Read what it wants to do before you confirm.
