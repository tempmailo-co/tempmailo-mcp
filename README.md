# TempMailo MCP server

Temp mail for AI assistants. The TempMailo MCP server lets Claude, ChatGPT, Codex, Cursor, VS Code and other MCP clients create a temporary email address, wait for a message and read its text and links. It is made for testing the emails of apps you build or run yourself: sign-up, password reset and notification emails.

| | |
| --- | --- |
| Server address | `https://tempmailo.co/mcp` |
| Transport | Streamable HTTP (a remote server, nothing to install) |
| Sign-in | OAuth with a free TempMailo account, or an API key in the `X-Api-Key` header |
| Price | Free with an account |
| Limits | 100 new addresses a day and 60 requests a minute for an account |
| Address lifetime | 10 or 60 minutes, then the address and its mail are deleted |
| Mail | Receive only |

- Guide with the steps for every client: <https://tempmailo.co/mcp/>
- Claude connectors directory: <https://claude.ai/directory/connectors/tempmailo>
- Official MCP Registry: `co.tempmailo/tempmailo`

This is a hosted server. This repository holds its public description and the [`server.json`](server.json) published in the MCP Registry. The code of the server is not here.

## Connect

The address is the same everywhere. The first time, a TempMailo page opens and asks for your permission.

### Claude

TempMailo is in the [Claude connectors directory](https://claude.ai/directory/connectors/tempmailo). Open its page, connect it and sign in to your TempMailo account. It then works in the desktop and phone apps, in Claude Code and in Cowork.

### Claude Code

```
claude mcp add --transport http tempmailo https://tempmailo.co/mcp
claude mcp login tempmailo
```

### Codex

```
codex mcp add tempmailo --url https://tempmailo.co/mcp
codex mcp login tempmailo
```

### Cursor

Add the server to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "tempmailo": {
      "url": "https://tempmailo.co/mcp"
    }
  }
}
```

### VS Code

Run the command `MCP: Add Server`, choose HTTP and paste the address, or add it to `mcp.json`:

```json
{
  "servers": {
    "tempmailo": {
      "type": "http",
      "url": "https://tempmailo.co/mcp"
    }
  }
}
```

### ChatGPT

On chatgpt.com open Plugins, press the plus button and choose Add custom MCP server. Enter the address and leave OAuth as the sign-in. OpenAI opens custom MCP servers to Business, Enterprise and Edu workspaces.

### A program without a browser

A script or a test on a server cannot open the sign-in page. Give it the API key of your account in a header, and keep the key in the secrets of your CI:

```
claude mcp add --transport http tempmailo https://tempmailo.co/mcp \
  --header "X-Api-Key: YOUR_API_KEY"
```

## Tools

| Tool | What it does | Changes something |
| --- | --- | --- |
| `create_inbox` | Creates an address for 10 or 60 minutes. The name and the domain can be chosen. | Yes, it takes one address of the daily limit |
| `list_inboxes` | Shows the active addresses and how many messages each has. | No |
| `list_messages` | Shows who wrote, the subject and the first lines. It can wait up to 10 seconds for a new message. | No |
| `read_message` | Returns the text of a message, its links and the names of its attachments. | No |
| `delete_inbox` | Deletes an address and its mail at once. | Yes, and it cannot be undone |
| `list_domains` | Shows the domains for new addresses. | No |

`read_message` returns up to 20,000 characters of text and up to 40 links. Attached files are not handed over: the [TempMailo API](https://tempmailo.co/api/) returns them. There is no tool for sending mail.

## What to ask

- “Create a temporary address with TempMailo and tell me when something arrives.”
- “I will sign up on our test site with a new TempMailo address. Check that the welcome email came and that every link in it leads to the test site.”
- “Compare the password reset email in my TempMailo inbox with this draft and list the differences.”
- “Show my active TempMailo addresses and delete the ones without mail.”

## What the assistant sees

- **Only its own addresses.** The assistant works with addresses made by an assistant or with your API key. It does not see the ones you made on the website, your password or your settings.
- **The mail it reads leaves TempMailo.** The text goes to the company that runs the assistant and is kept by its rules. Do not use a temporary address for anything confidential.
- **Emails are written by strangers.** A message can hold words that try to give the assistant orders. The server marks email text as written by outside senders. Look at what the assistant is going to do before you agree.
- **You can end the access.** Press Disconnect on the API page of your account, and it stops at once. A new password ends the access of every assistant.

## Protocol

The server speaks MCP 2026-07-28, 2025-11-25, 2025-06-18 and 2025-03-26 over Streamable HTTP. The old HTTP+SSE transport is not supported.

## Related

- [TempMailo API](https://tempmailo.co/api/): the same inboxes from your own code, with an OpenAPI file and a Postman collection.
- [tempmailo-python](https://github.com/tempmailo-co/tempmailo-python): the Python client, `tempmailo` on PyPI.
- [tempmailo-js](https://github.com/tempmailo-co/tempmailo-js): the JavaScript and TypeScript client, `tempmailo-client` on npm.

## Support

Questions and problems: open an issue here or write to <support@tempmailo.co>.

[Privacy policy](https://tempmailo.co/privacy/) · [Terms of use](https://tempmailo.co/rules/) · [Contact](https://tempmailo.co/contact/)

The TempMailo MCP server is run by WOWLINK LTD, a company registered in Cyprus (HE 436805).
