# PubMed Plugin Setup & Configuration

## Prerequisites

- **Node.js ≥ 20.0.0** — required by `@cyanheads/pubmed-mcp-server`
- **npm** — available with Node.js
- **NCBI API Key** — optional but strongly recommended for production use

## NCBI API Key

Without an API key, NCBI enforces a rate limit of **3 requests/second**. With a key, the limit is **10 requests/second**. For systematic reviews or large batch fetches, the key is effectively required.

### Obtaining a Key

1. Create a free NCBI account at https://www.ncbi.nlm.nih.gov/
2. Navigate to **Account Settings → API Key Management**
3. Click **Create an API Key**
4. Copy the generated key (32-character hex string)

### Setting the Environment Variable

Add to your shell profile (`~/.zshrc`, `~/.bashrc`, or `~/.profile`):
```bash
export NCBI_API_KEY="your_api_key_here"
```

Then reload: `source ~/.zshrc`

Alternatively, set it project-specifically in a `.env` file (never commit this to git).

The MCP server reads `NCBI_API_KEY` automatically from the environment via the `.mcp.json` configuration.

## MCP Server Configuration

The plugin's `.mcp.json` configures the server:

```json
{
  "pubmed": {
    "command": "npx",
    "args": ["-y", "@cyanheads/pubmed-mcp-server"],
    "env": {
      "MCP_TRANSPORT_TYPE": "stdio",
      "NCBI_API_KEY": "${NCBI_API_KEY}",
      "NODE_ENV": "production",
      "MCP_LOG_LEVEL": "warning"
    }
  }
}
```

**`MCP_LOG_LEVEL`** — set to `"debug"` for troubleshooting, `"warning"` or `"error"` for quiet operation.

**`NODE_ENV`** — set to `"production"` for cleaner output; `"development"` enables verbose logging from the server.

## Verifying the Setup

Run `/pubmed:setup` in Claude Code to:
1. Check Node.js version
2. Confirm `NCBI_API_KEY` is set
3. Verify the MCP server starts correctly

To manually verify the MCP server appears in Claude Code, use the `/mcp` command. You should see `pubmed` listed with its five tools.

## Troubleshooting

### MCP server not appearing in `/mcp`

- Restart Claude Code after enabling the plugin
- Check that Node.js ≥ 20 is installed: `node --version`
- Run `npx -y @cyanheads/pubmed-mcp-server` manually in a terminal to see startup errors
- Check the Claude Code debug logs: `claude --debug`

### Rate limit errors during searches

- Set `NCBI_API_KEY` (see above)
- Batch PMID fetches: pass comma-separated PMIDs to `pubmed_fetch_contents` in one call
- Reduce `maxResults` for exploratory searches

### `npx` not found

Ensure npm/npx is in your PATH. Test with: `which npx`. If missing, reinstall Node.js from https://nodejs.org/.

### Server crashes on startup

- Ensure Node.js version: `node --version` (must be ≥ 20.0.0)
- Check for npm network issues: `npm install -g @cyanheads/pubmed-mcp-server` then test with `pubmed-mcp-server`
- Review crash output with `MCP_LOG_LEVEL=debug`

## Advanced Configuration

### Pinning the server version

To use a specific version instead of always pulling latest:
```json
"args": ["-y", "@cyanheads/pubmed-mcp-server@1.2.3"]
```

Replace `1.2.3` with the desired version from https://www.npmjs.com/package/@cyanheads/pubmed-mcp-server

### Log file output

To capture server logs:
```json
"env": {
  "MCP_LOG_LEVEL": "debug",
  "LOGS_DIR": "/path/to/logs"
}
```
