# PubMed Plugin for Claude Code

A Claude Code plugin that integrates the [`@cyanheads/pubmed-mcp-server`](https://github.com/cyanheads/pubmed-mcp-server) MCP server, enabling biomedical literature search, article retrieval, citation formatting, and research planning directly within Claude Code.

## Features

- **Literature search** — search PubMed with full query syntax, MeSH terms, date ranges, and publication type filters
- **Article retrieval** — fetch full metadata, abstracts, author affiliations, and DOIs by PMID
- **Citation mapping** — find similar articles, papers that cite a work, and a paper's own references
- **Citation export** — format citations in BibTeX, RIS, APA, and MLA
- **Research planning** — generate structured systematic review plans with recommended search strings
- **Trend visualization** — create PNG charts of publication trends over time

## Prerequisites

- **Node.js ≥ 20.0.0** — [download here](https://nodejs.org/)
- **NCBI API Key** — optional but recommended; allows 10 req/s instead of 3 req/s

## Installation

Install the plugin via Claude Code's plugin manager or by pointing to this directory:

```bash
cc --plugin-dir /path/to/pubmed_custom_plugin
```

After enabling the plugin, restart Claude Code to start the MCP server.

## Configuration

### NCBI API Key (Recommended)

```bash
export NCBI_API_KEY="your_ncbi_api_key_here"
```

Add to your shell profile (`~/.zshrc` or `~/.bashrc`) to persist across sessions.

To obtain a free key: https://www.ncbi.nlm.nih.gov/account/ → Account Settings → API Key Management

### Verify Setup

Run the setup command in Claude Code:
```
/pubmed:setup
```

This checks Node.js version, NCBI API key status, and MCP server connectivity.

## Usage

Once installed, Claude automatically uses the PubMed skill for research queries. Example prompts:

```
Search PubMed for recent randomized controlled trials on semaglutide in NASH
```

```
Find papers that cite PMID 35486828 and format them as BibTeX
```

```
Plan a systematic literature review on GLP-1 agonists and liver disease
```

```
Show me publication trends on mRNA vaccines from 2015 to 2024
```

```
Get the abstracts for PMIDs 35486828, 34577062, and 24475906
```

## MCP Tools

The plugin exposes five tools from the PubMed MCP server:

| Tool | Description |
|------|-------------|
| `pubmed_search_articles` | Search PubMed by query with filters |
| `pubmed_fetch_contents` | Retrieve full metadata for known PMIDs |
| `pubmed_article_connections` | Find related articles and export citations |
| `pubmed_research_agent` | Generate systematic review research plans |
| `pubmed_generate_chart` | Create PNG visualizations of publication data |

## Plugin Structure

```
pubmed_custom_plugin/
├── .claude-plugin/
│   └── plugin.json              # Plugin manifest
├── commands/
│   └── setup.md                 # /pubmed:setup command
├── skills/
│   └── pubmed-research/
│       ├── SKILL.md             # Core skill (auto-loads for PubMed queries)
│       └── references/
│           ├── tool-reference.md      # Complete tool parameter docs
│           ├── research-workflows.md  # Step-by-step workflow guides
│           └── setup-and-config.md    # Configuration and troubleshooting
├── .mcp.json                    # MCP server configuration
├── .gitignore
└── README.md
```

## Troubleshooting

See `skills/pubmed-research/references/setup-and-config.md` for detailed troubleshooting.

**MCP server not appearing in `/mcp`:** Restart Claude Code after enabling the plugin.

**Rate limit errors:** Set `NCBI_API_KEY` (see above).

**Node.js version error:** Upgrade to Node.js 20+: https://nodejs.org/

## License

The plugin configuration and skill content are released under MIT. The `@cyanheads/pubmed-mcp-server` package is licensed under Apache 2.0.
