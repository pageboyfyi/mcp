# Pageboy MCP

Send a push notification to your iPhone or browser when an agent finishes a job, or ask for approval before it continues. Pageboy is in private beta. You can install the server and inspect its tools without an account. Sending a page requires Pageboy access.

## Install in Cline

Use Node.js 20.19 or later with npm. In a terminal, sign in through your browser, then register the local stdio server with the Cline CLI.

```sh
npx -y @pageboyfyi/mcp@0.1.2 login
cline mcp add --yes pageboy -- npx -y @pageboyfyi/mcp@0.1.2
```

To inspect the tools before signing in, run just the second command. Restart Cline and check that Pageboy exposes both tools below.

## Configure another MCP client

Run the login command above, then merge this entry into your client's MCP settings and restart the client.

```json
{
  "mcpServers": {
    "pageboy": {
      "command": "npx",
      "args": ["-y", "@pageboyfyi/mcp@0.1.2"]
    }
  }
}
```

For unattended use, supply `PAGEBOY_KEY` from a secret manager instead of using browser login. Never paste a key into chat or commit it to a repository.

## Try the tools

- `pageboy_notify` sends a one-way page. Try “Send me a Pageboy notification when the tests finish.”
- `pageboy_ask` requests a decision. Try “Ask me through Pageboy before starting the deployment.” The default choices are Allow and Deny.

Both tools accept a message and an optional title. Message contents go to Pageboy for delivery. Keep secrets out of notifications. Set the client timeout above the default 120-second request timeout. Proceed only on an explicit, resolved approval for the expected action. A timeout is never approval.

[Published npm package](https://www.npmjs.com/package/@pageboyfyi/mcp/v/0.1.2) · [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/fyi.pageboy%2Fmcp/versions/0.1.2)
