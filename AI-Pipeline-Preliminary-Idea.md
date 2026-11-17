# FootInTheDoor
 
Senior project (CI 491) sponsored by EMSDC (Philadelphia), working with partner Sanbor. The goal is a system that analyzes prospective customer companies with as little manual input as possible, extrapolating from the input list or gathering information from public web sources.
 
## Design Principles
 
- **Public data only.** No LinkedIn scraping.
- **Every fact has its source:** URL, retrieval date, and supporting quote.
- **Sourced vs. inferred.** Quoted facts are labeled *sourced*. Conclusions are labeled *inferred* and list the facts they rely on.
- **Human verification at the end.** The user validates and interprets the analysis.
## AI Pipeline
 
### 1. Ingest DB
 
This is **not** the database Sanbor gave us. That database is essentially what we are trying to generate (plus additional information). The input we ingest should be as simple as possible, since efficiency is the whole point: the prospective company name, company website, and anything else that is critically useful.
 
> **Open question:** Do we work only from the list given by Sanbor, or do we also seek additional companies?
 
- Normalize company names and domains.
- Ensure everything is consistent and that all sites are valid, so the search API starts on the right page.
### 2. Find the Pages
 
- For each company, a search API (Brave, Serper, or Tavily) runs a fixed set of queries, such as the company plus "new facility," "expansion," "hiring," or "supplier diversity."
- Also fetch the company's known pages directly: About, Leadership, Careers, News, Locations.
- Optional free structured sources: SEC EDGAR for public companies, plus government or industry procurement databases.
- **Output:** a set of fetched page texts per company, cached with timestamps and metadata so we never have to fetch the same page twice.
**Tavily**
- Free tier gives 1,000 API credits per month.
- Calls cost 1 to 2 credits depending on search depth (roughly 500 to 1,000 searches per month).
- A free student plan is a possibility.
**Brave**
- Potential fallback if Tavily doesn't work out.
### 3. LLM Reads Pages and Returns Info
 
- The model receives a page plus a JSON schema and returns fields such as buying trigger, target role, facility, and date.
- Each fact must include the exact supporting quote.
- **Verification check in code:** confirm the quote actually appears in the fetched text. If it doesn't, the fact is dropped or flagged as unverified. This is the first check, before a user does validation.
- Develop on free or local models.
- Put the model behind a provider-agnostic interface so swapping Claude, Gemini, or a local model is a config change. This also lets us compare which works best.
- Build a non-LLM baseline first: keyword- and rule-based trigger detection plus templated explanations (a fallback if the LLM is deemed too expensive).
- Tooling notes: PyTorch for any local model work, SQLite for storage.
### 4. Score
 
- A weighted formula built from Sanbor's fit score, our "perfect customer" definition, capability match, and detected buying triggers.
- Reworking or designing a more informed algorithm could yield more accurate results.
- The plain-English explanation of the score is written either by the LLM, or, at no cost, by a template string that follows a decision-tree process to build the message. This works because our database will have a finite set of keywords.
### 5. Profiles and Exports
 
One profile per company, containing:
- Score and rationale
- Filters by capability
- Target roles by department and facility
- Contacts (with source and verified flag)
- Triggers (with date and source)
- Classification
- Next step
Export to CSV/PDF.
 
## Fact Record
 
Every piece of data in a company profile is one of these records:
 
| Field | Purpose |
|---|---|
| `value` | The fact itself |
| `type` | `sourced` or `inferred` |
| `source_url` | Where it came from (or "Sanbor spreadsheet, row/col") |
| `quote` | Verbatim supporting excerpt |
| `retrieved_at` / `published_at` | Freshness |
| `verified` | Passed the quote-in-text check |
| `supports` | For inferred facts, the IDs of the facts behind them |
 
## Risks and Mitigations
 
| Risk | Mitigation |
|---|---|
| LLM hallucination | Quote-verification check, sourced/inferred labels |
| Weak contact data | Target roles and departments first; named contacts as a stretch goal |
| Cost and speed at scale | Caching, batch processing, small models for simple steps |
| Stale or changed pages | Store retrieval dates and page snapshots |
| JS-heavy or paywalled pages | Skip them |
 
## Suggested Team Split
 
- **Data and ingestion:** spreadsheet parsing, validation, company/domain resolution
- **Retrieval:** search queries, fetching, caching
- **LLM extraction:** prompts, schema, verification check
- **Scoring and evaluation:** formula, calibration, ground-truth comparison
- **Frontend and export:** profile view, filters, citations UI
 