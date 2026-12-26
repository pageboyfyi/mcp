# Pagebeep MCP

Send a push notification to your iPhone or browser when an agent finishes a job, or ask for approval before it continues. Pagebeep is in public beta. You can install the server and inspect its tools without an account. Sending a Beep requires Pagebeep access.

Version 0.2.0 uses [API v2](https://pagebeep.fyi/docs/api) for Beeps and decisions. Existing source keys still work.

## Install in Cline

Use Node.js 20.19 or later with npm. In a terminal, sign in through your browser, then register the local stdio server with the Cline CLI.

```sh
npx -y @pagebeep/mcp@latest login
cline mcp add --yes pagebeep -- npx -y @pagebeep/mcp@latest
```

To inspect the tools before signing in, run just the second command. Restart Cline and check that Pagebeep exposes both tools below.

## Configure another MCP client

Run the login command above, then merge this entry into your client's MCP settings and restart the client.

```json
{
  "mcpServers": {
    "pagebeep": {
      "command": "npx",
      "args": ["-y", "@pagebeep/mcp@latest"]
    }
  }
}
```

For unattended use, supply `PAGEBEEP_KEY` from a secret manager instead of using browser login. Never paste a key into chat or commit it to a repository.

## Try the tools

- `pagebeep_notify` sends a one-way Beep. Try “Send me a Pagebeep notification when the tests finish.”
- `pagebeep_ask` requests a decision. Try “Ask me through Pagebeep before starting the deployment.” The default choices are Allow and Deny.

Both tools accept a message and an optional title. Message contents go to Pagebeep for delivery. Keep secrets out of notifications. Set the client timeout above the default 120-second request timeout. Proceed only on an explicit, resolved approval for the expected action. A timeout is never approval.

[Published npm package](https://www.npmjs.com/package/@pagebeep/mcp) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/fyi.pagebeep%2Fmcp/versions/latest)
