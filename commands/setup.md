---
name: setup
description: Verify that the PubMed plugin is correctly configured. Checks Node.js version, NCBI API key, and MCP server availability. Run this after installing the plugin or if PubMed tools are not responding.
allowed-tools: [Bash, mcp__plugin_pubmed_pubmed__pubmed_search_articles]
---

# PubMed Plugin Setup Check

Perform a sequential diagnostic of the PubMed plugin environment. Report each check result clearly to the user, then provide a summary and next steps.

## Steps

### 1. Check Node.js version

Run:
```bash
node --version 2>&1 || echo "NOT_FOUND"
```

- If output starts with `v` followed by a version number, parse the major version.
  - If major version ≥ 20: **PASS** — report version.
  - If major version < 20: **FAIL** — report version and tell the user to upgrade Node.js to 20+. Link: https://nodejs.org/
- If output is `NOT_FOUND`: **FAIL** — tell the user Node.js is not installed or not in PATH. Provide installation instructions.

### 2. Check npx availability

Run:
```bash
npx --version 2>&1 || echo "NOT_FOUND"
```

- If a version is returned: **PASS**
- If `NOT_FOUND`: **FAIL** — npx is bundled with npm. Reinstalling Node.js should fix this.

### 3. Check NCBI API key

Run:
```bash
if [ -n "$NCBI_API_KEY" ]; then echo "SET"; else echo "NOT_SET"; fi
```

- If `SET`: **PASS** — note that the key is configured and the rate limit is 10 requests/second.
- If `NOT_SET`: **WARN** (not a failure) — the plugin will still work at 3 requests/second without a key. Recommend the user obtain a free key from https://www.ncbi.nlm.nih.gov/account/ for better performance.

### 4. Test MCP connectivity

Attempt a minimal PubMed search using the `mcp__plugin_pubmed_pubmed__pubmed_search_articles` tool:
- `queryTerm`: `"CRISPR"`
- `maxResults`: `1`

- If the call succeeds and returns a result: **PASS** — the MCP server is running and connected.
- If the tool is not available (tool not found error): **FAIL** — the MCP server may not have started. Ask the user to run `/mcp` and check whether `pubmed` appears in the server list. Suggest restarting Claude Code.
- If the call fails with a network or API error: **WARN** — report the error message and suggest checking internet connectivity or NCBI service status at https://www.ncbi.nlm.nih.gov/

### 5. Summary

Present a clean status table:

```
PubMed Plugin Setup Status
===========================
Node.js (≥20)    [PASS/FAIL] vX.Y.Z
npx              [PASS/FAIL]
NCBI API Key     [PASS/WARN]  (SET / NOT SET)
MCP Connection   [PASS/FAIL]
```

If all checks pass: Tell the user the plugin is ready. Suggest they try: "Search PubMed for recent papers on [their topic]."

If any checks fail: List the failed checks with specific remediation steps. Reference `skills/pubmed-research/references/setup-and-config.md` for detailed troubleshooting.
