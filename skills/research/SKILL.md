---
name: research
description: Research a topic, check prior art or papers, see what others are doing, compare options or companies, or gather external evidence for a decision. Use for any non-trivial web research; skip only for known-URL reads or single-fact lookups.
compatibility: Uses Exa MCP tools and pi-web-access tools.
---

# Research

Own the evidence, not the deliverable. The user's request or another active workflow owns the output format.

Before substantive research, state the question and route in one or two lines, then proceed without waiting.

## Route

Select the first matching path.

- **Known URLs.** Read with `fetch_content` (HTTP with Firecrawl fallback), or load `mcp__exa__web_fetch_exa` via `tool_search` for batch Exa extraction.
- **Third-party library, API, SDK, or CLI contract.** Load `read-the-damn-docs` and follow its evidence order.
- **Multi-hop research, prior-art or literature surveys, landscape comparisons, list building, or entity enrichment.** Start with `mcp__exa__agent_run` and pass the full brief (question, scope, criteria, required evidence) instead of hand-running sequential searches.
- **Filtered discovery (date windows, domains, focused highlights, freshness bounds, subpages).** Use `mcp__exa__web_search_advanced_exa`.
- **Single-angle semantic discovery.** Use `mcp__exa__web_search_exa` with a natural-language `query` and an explicit `objective` stating what to rank first, what to exclude, and what facts to pull.
- **Cross-engine check or quick lookup.** Use `web_search`. On non-OpenAI models `web_search` already calls basic Exa, so set an explicit alternate provider when cross-engine diversity matters.
- **Disputed, surprising, or decision-critical claims.** Verify with `source_check` (`fetchContent: true`) or direct primary-source reads.

## Exa gotchas

Tool schemas carry parameter names; these are the non-obvious rules they omit or contradict.

- **`mcp__exa__web_search_advanced_exa` payload cap.** Always enable highlights (`enableHighlights: true`) and bound `highlightsMaxCharacters` (`1500` to `3000`). Leaving text, highlights, and summary all unset returns full page text (140k+ chars in live tests). Add `textMaxCharacters` only when full page structure is required.
- **Legacy search filters.** Describe the target page type in the query ("peer-reviewed papers", "10-K filings") instead of using legacy `category` filters. Use `startPublishedDate`/`endPublishedDate` for publication dates and `maxAgeHours` (`0` for live, positive integer hours for bounded cache) for freshness.
- **Primary-source boost.** For questions settled by an official page (regulations, filings, clinical guidelines, agency stats), start the query with `Prefer a specific primary or official answer page.` Omit that prefix on how-to, product, local, or quick-fact queries.
- **`mcp__exa__agent_run` effort and cost.** The schema defaults to `low`; choose deliberately: `low` ($0.025) for narrow checks, `medium` ($0.10) as the default for standard research, `high` ($0.50) or `xhigh` ($1.00) for thorough prior-art sweeps with strict citations, `auto` (metered, $5 default cap) for open-ended list building, and `ultra` ($20 cap) only for exhaustive sweeps. Set `budget.maxCostDollars` on metered runs.
- **Exa Connect (`dataSources`).** Attaching a partner makes it optional; name that partner's expected data explicitly in `query` or `outputSchema` so the agent calls it. `polymarket` and `macrobond` are free; other partners add per-call or per-credit fees.
- **Verify agent output.** Treat `agent_run` findings and field-level grounding as leads; verify decision-driving or time-sensitive claims against the underlying primary page.

## Evidence and completion

1. **Corroborate independently.** Keep distinct publishers, studies, and syndicated repeats separate; same-source repetition is one source. Trace secondary claims to their primary document (docs, source code, changelogs, papers, filings).
2. **Search for counter-evidence.** Run at least one angle that would falsify or narrow the emerging conclusion when the answer drives a consequential choice.
3. **Completion check.** Stop once every material part of the answer has a direct primary source with publication or commit date (when freshness matters), meaningful disagreement is surfaced, observed facts are separated from inference, and another search is unlikely to change the decision. Hand off the evidence in the shape the active deliverable expects.
