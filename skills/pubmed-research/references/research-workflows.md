# PubMed Research Workflows

Step-by-step walkthroughs for common biomedical literature research tasks.

---

## Workflow 1: Basic Literature Search

**Goal:** Find recent papers on a topic and summarize key findings.

### Steps

1. **Search by topic**
   ```
   pubmed_search_articles(
     queryTerm: "CAR-T cell therapy solid tumors",
     maxResults: 20,
     sortBy: "pub_date",
     filterByPublicationTypes: ["Review"],
     fetchBriefSummaries: true
   )
   ```

2. **Review brief summaries** — identify which PMIDs are most relevant.

3. **Fetch full details for relevant articles**
   ```
   pubmed_fetch_contents(
     pmids: "12345678,23456789,34567890",
     detailLevel: "full",
     includeMeshTerms: true
   )
   ```

4. **Summarize** — compile key findings, methodologies, and consensus across abstracts.

### Tips
- Start with `Review` publication type to get curated overviews before primary literature
- Use `sortBy: "pub_date"` for cutting-edge topics; `"relevance"` for broad concepts
- Limit to 20–50 articles per search to stay within context

---

## Workflow 2: Citation Mapping (Snowball Search)

**Goal:** Expand a bibliography from one or a few known seed papers.

### Steps

1. **Start with a known high-impact paper** (user provides PMID, or find via search)

2. **Find similar articles**
   ```
   pubmed_article_connections(
     sourcePmid: "35486828",
     relationshipType: "similar",
     maxRelatedResults: 20
   )
   ```

3. **Find papers that cite it** (requires PMC indexing)
   ```
   pubmed_article_connections(
     sourcePmid: "35486828",
     relationshipType: "cited_by",
     maxRelatedResults: 30
   )
   ```

4. **Find its own references**
   ```
   pubmed_article_connections(
     sourcePmid: "35486828",
     relationshipType: "references"
   )
   ```

5. **Collect all PMIDs**, deduplicate, then fetch full details for the merged set.

6. **Get formatted citations** for final references
   ```
   pubmed_article_connections(
     sourcePmid: "35486828",
     citationStyles: ["BibTeX", "APA"]
   )
   ```

### Use Cases
- Building a bibliography from a single foundational paper
- Finding who cited a paper to understand its impact
- Tracing intellectual lineage of a concept

---

## Workflow 3: Systematic Literature Review Planning

**Goal:** Design a comprehensive, reproducible search strategy for a systematic review.

### Steps

1. **Generate a research plan**
   ```
   pubmed_research_agent(
     project_title_suggestion: "Efficacy of GLP-1 agonists in non-alcoholic fatty liver disease",
     primary_research_goal: "Evaluate the effect of GLP-1 receptor agonists on liver histology in NAFLD/NASH patients",
     research_keywords: "GLP-1, semaglutide, liraglutide, NAFLD, NASH, non-alcoholic steatohepatitis, liver fibrosis",
     organism_focus: "Homo sapiens"
   )
   ```

2. **Parse the returned JSON plan** — extract `recommended_search_strings` array.

3. **Execute each search string**
   ```
   # For each search_string in the plan:
   pubmed_search_articles(
     queryTerm: search_string,
     maxResults: 200,
     filterByPublicationTypes: ["Randomized Controlled Trial", "Clinical Trial"],
     dateRange: "2010/01/01:2024/12/31[pdat]"
   )
   ```

4. **Aggregate and deduplicate** all returned PMIDs across searches.

5. **Fetch full abstracts** for the deduplicated set
   ```
   pubmed_fetch_contents(
     pmids: "all,deduplicated,pmids",
     detailLevel: "full",
     includeGrantInfo: true
   )
   ```

6. **Apply inclusion/exclusion criteria** from the research plan to filter articles.

7. **Present PRISMA-compatible counts** (total identified → after deduplication → after title/abstract screen → included).

### Output Format

Present results as:
```
Search strategy:
- String 1 ("...") → N results
- String 2 ("...") → N results
Total unique PMIDs: N
After title/abstract screening: N (estimated)

Included articles: [table with PMID, Title, Year, Design, Population, Outcome]
```

---

## Workflow 4: Publication Trend Analysis

**Goal:** Visualize how interest in a topic has grown over time.

### Steps

1. **Run year-scoped searches** for each year in the range
   ```
   # Repeat for each year from 2015 to 2024:
   pubmed_search_articles(
     queryTerm: "mRNA vaccine",
     dateRange: "YYYY/01/01:YYYY/12/31[pdat]",
     maxResults: 1  # We only need the count, not full results
   )
   ```
   Note: Record the total result count returned by each search.

2. **Compile data**
   ```json
   [
     {"year": "2015", "count": 142},
     {"year": "2016", "count": 189},
     ...
     {"year": "2024", "count": 8943}
   ]
   ```

3. **Generate chart**
   ```
   pubmed_generate_chart(
     chartType: "line",
     title: "PubMed Publications on mRNA Vaccines (2015–2024)",
     dataValues: [compiled data above],
     xField: "year",
     yField: "count"
   )
   ```

### Variations
- **Multi-topic comparison:** Run the same year-range loop for multiple queries; use `seriesField` in the chart
- **Pie chart by journal:** Count results grouped by journal name from `pubmed_fetch_contents` output
- **Radar chart:** Compare multiple metrics (publications, citation counts, review ratio) across topics

---

## Workflow 5: Quick Citation Export

**Goal:** Get properly formatted citations for a list of articles.

### Steps

1. **If user provides PMIDs directly:** Skip to step 3.

2. **If user provides titles or descriptions:** Search for each
   ```
   pubmed_search_articles(queryTerm: "exact title or key terms", maxResults: 5)
   ```
   Identify the correct PMID from title/year match.

3. **For each PMID, export in requested format**
   ```
   pubmed_article_connections(
     sourcePmid: "PMID",
     citationStyles: ["BibTeX", "RIS", "APA"]
   )
   ```

4. **Aggregate** all formatted citations into a single block for the user to copy.

### Common User Requests
- "Give me BibTeX for these papers" → `citationStyles: ["BibTeX"]`
- "I need APA citations" → `citationStyles: ["APA"]`
- "Export to Zotero/Mendeley" → `citationStyles: ["RIS"]`
- "Export to EndNote" → `citationStyles: ["RIS"]`

---

## Workflow 6: Finding Open Access Full Text

**Goal:** Determine whether full text is freely available for a set of articles.

### Steps

1. **Fetch article metadata including PMC IDs**
   ```
   pubmed_fetch_contents(
     pmids: "12345678,23456789",
     detailLevel: "full"
   )
   ```

2. **Check the `pmc` field** in each result. If present, the article is in PubMed Central and freely accessible.

3. **Construct PMC URL:**
   ```
   https://www.ncbi.nlm.nih.gov/pmc/articles/PMC<ID>/
   ```

4. **For articles without PMC IDs**, check the `doi` field and note that access depends on journal/institutional subscription.

---

## Error Handling

### No results returned
- Broaden the query (remove field tags, use OR instead of AND)
- Check for typos in MeSH terms
- Remove date range restrictions
- Try synonyms or related terms

### Rate limit errors
- Add or verify `NCBI_API_KEY` is set (allows 10 req/s vs 3 req/s)
- Batch PMIDs in `pubmed_fetch_contents` instead of individual calls
- Add brief pauses between heavy search loops

### Citation style not available
- Fall back to a supported style (BibTeX, RIS, APA, MLA)
- Manually construct citation from `pubmed_fetch_contents` metadata if needed

### `cited_by` returns empty
- Not all articles are indexed in PubMed Central; `cited_by` requires PMC indexing
- Use `similar` relationship type as a fallback for related literature
