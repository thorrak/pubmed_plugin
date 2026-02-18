# PubMed MCP Tool Reference

Complete parameter documentation for all five `mcp__plugin_pubmed_pubmed__*` tools.

---

## pubmed_search_articles

Searches PubMed and returns article lists with PMIDs and metadata.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `queryTerm` | string | **Yes** | PubMed query string. Supports field tags, Boolean operators, MeSH terms. |
| `maxResults` | number | No | Maximum articles to return. Default: 20. Max recommended: 200. |
| `sortBy` | string | No | Sort order: `"relevance"` (default), `"pub_date"`, `"author"`, `"journal"`, `"title"` |
| `dateRange` | string | No | Publication date filter. Format: `"YYYY/MM/DD:YYYY/MM/DD[pdat]"` |
| `filterByPublicationTypes` | string[] | No | Filter by pub type: `["Review"]`, `["Clinical Trial"]`, `["Case Reports"]`, etc. |
| `fetchBriefSummaries` | boolean | No | Include short abstracts in results. Default: false. |

### Returns

JSON array of search results, each containing:
- `pmid` — PubMed ID (use this in subsequent fetch/connection calls)
- `title`
- `authors` — first author + et al
- `journal`
- `pubDate`
- `brief_summary` (if `fetchBriefSummaries: true`)

### Query Syntax Examples

```
# Simple keywords
CRISPR gene editing

# Field-tagged
Smith J[Author] AND Nature[Journal]

# Boolean with MeSH
("Alzheimer Disease"[MeSH]) AND ("Drug Therapy"[MeSH]) AND 2020:2024[pdat]

# Publication type filter (combine with filterByPublicationTypes param)
type 2 diabetes insulin resistance

# Organism specific
COVID-19[Title] AND immunotherapy
```

---

## pubmed_fetch_contents

Retrieves full metadata for articles by PMID or from a prior search's web environment.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `pmids` | string | Conditional | Comma-separated PMIDs. Either `pmids` or (`queryKey` + `webEnv`) required. Example: `"12345678,23456789"` |
| `queryKey` | string | Conditional | Search history key from a prior search (for fetching all results without listing PMIDs). |
| `webEnv` | string | Conditional | Web environment token paired with `queryKey`. |
| `detailLevel` | string | No | `"full"` (default) or `"summary"`. Full includes abstracts, affiliations, grants, MeSH terms. |
| `includeMeshTerms` | boolean | No | Include MeSH controlled vocabulary terms. Default: false. |
| `includeGrantInfo` | boolean | No | Include funding/grant information. Default: false. |

### Returns

Array of article objects, each containing (at `full` level):
- `pmid`
- `title`
- `abstract` (full structured abstract)
- `authors` — list with affiliations
- `journal`, `volume`, `issue`, `pages`
- `pubDate`
- `doi`
- `pmc` — PMC ID if open access
- `meshTerms` (if requested)
- `grants` (if requested)

### Usage Notes

- Batch PMIDs in one call rather than calling per article. NCBI rate limits apply per request.
- For large search result sets, use `queryKey` + `webEnv` from the search response to avoid listing hundreds of PMIDs manually.
- `"summary"` detail level is faster and appropriate for title/author/journal metadata only.

---

## pubmed_article_connections

Finds related articles, citation relationships, and formats bibliographic citations.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `sourcePmid` | string | **Yes** | The PMID of the article to analyze. |
| `relationshipType` | string | No | `"similar"` (default), `"cited_by"`, `"references"` |
| `maxRelatedResults` | number | No | Max related articles to return. Default: 20. |
| `citationStyles` | string[] | No | Format citations in specified styles. Options: `"BibTeX"`, `"RIS"`, `"APA"`, `"MLA"` |

### Returns

- `related_articles` — list of related PMIDs with titles and similarity scores (when `relationshipType` is `similar` or `cited_by`)
- `references` — list of articles cited by the source paper (when `relationshipType` is `references`)
- `citations` — formatted citation strings keyed by style (when `citationStyles` provided)

### Relationship Types

| Type | Description |
|------|-------------|
| `similar` | Articles with related content (PubMed's "similar articles" algorithm) |
| `cited_by` | Articles in PubMed Central that cite this paper (requires PMC indexing) |
| `references` | Articles cited within this paper (requires structured reference data) |

### Citation Style Examples

**BibTeX output:**
```bibtex
@article{Smith2023,
  author = {Smith, J. and Doe, A.},
  title = {Example Study},
  journal = {Nature Medicine},
  year = {2023},
  volume = {29},
  pages = {100--110},
  doi = {10.1038/...}
}
```

**APA output:**
```
Smith, J., & Doe, A. (2023). Example Study. Nature Medicine, 29, 100–110. https://doi.org/10.1038/...
```

---

## pubmed_research_agent

Generates a structured JSON research plan for systematic literature reviews.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `project_title_suggestion` | string | **Yes** | Working title for the research project |
| `primary_research_goal` | string | **Yes** | Main objective (e.g., "Evaluate efficacy of X in Y population") |
| `research_keywords` | string | **Yes** | Comma-separated key terms and synonyms |
| `organism_focus` | string | No | Biological organism (e.g., "Homo sapiens", "Mus musculus") |

### Returns

Structured JSON research plan containing:
- Recommended primary and secondary search strings with Boolean operators
- Suggested MeSH terms and controlled vocabulary
- Search filter recommendations (publication types, date ranges, languages)
- Literature review strategy outline
- Suggested inclusion/exclusion criteria

### Workflow Integration

Parse the returned JSON and use the `recommended_search_strings` array to drive sequential `pubmed_search_articles` calls. Aggregate and deduplicate results across searches before fetching full details.

```
research_plan = pubmed_research_agent(...)
for search_string in research_plan.recommended_search_strings:
    results = pubmed_search_articles(queryTerm=search_string, maxResults=100)
    all_pmids.extend(results.pmids)
deduplicated = unique(all_pmids)
details = pubmed_fetch_contents(pmids=join(deduplicated))
```

---

## pubmed_generate_chart

Creates a PNG visualization from publication data.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `chartType` | string | **Yes** | `"bar"`, `"line"`, `"scatter"`, `"pie"`, `"bubble"`, `"radar"`, `"polarArea"` |
| `dataValues` | object | **Yes** | Structured dataset. Array of objects with named fields. |
| `xField` | string | **Yes** | Field name to use for X-axis |
| `yField` | string | **Yes** | Field name to use for Y-axis |
| `title` | string | No | Chart title displayed above the chart |
| `seriesField` | string | No | Field name for grouping/series coloring (for multi-series charts) |
| `sizeField` | string | No | Field for bubble size (bubble charts only) |

### Returns

PNG image file of the chart.

### Common Chart Patterns

**Publication trends over time (bar chart):**
```json
{
  "chartType": "bar",
  "title": "PubMed Publications on CRISPR by Year",
  "dataValues": [
    {"year": "2018", "count": 4521},
    {"year": "2019", "count": 6103},
    {"year": "2020", "count": 7844},
    {"year": "2021", "count": 9231},
    {"year": "2022", "count": 10456}
  ],
  "xField": "year",
  "yField": "count"
}
```

**Multi-topic comparison (grouped bar):**
```json
{
  "chartType": "bar",
  "title": "Publications by Topic",
  "dataValues": [
    {"topic": "CRISPR", "year": "2022", "count": 10456},
    {"topic": "mRNA vaccine", "year": "2022", "count": 8234}
  ],
  "xField": "topic",
  "yField": "count",
  "seriesField": "year"
}
```
