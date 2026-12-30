---
name: funder-review
description: Look up foundation holdings, screen private equity and venture portfolios, or review mission-related and program-related investments. Verify a named funder or partner's current program fit, instrument, eligibility, amount basis and approach route. Use to qualify historical funding leads, refresh stale evidence or build a source-backed account plan.
---

# Funder review

## Annual program-related investments made

Use `get_annual_pri_activity` for PRI recipients, annual deployment, amounts and purposes. Pass `year` (period end) and optionally `foundation` (name or EIN). Search across filers with `query` such as “Impact America Fund”. Follow `next_offset` as `offset` until null. Use `view="filings"` for one record per filing or `view="entries"` for the two main lines and linked schedule rows. `minimum_usd` applies to the full annual total, even when only some lines match.

Report `amount_usd` per entry. Count `annual_total_usd` only once per object ID. Use the reported schedule total when available. The qualifying distributions amount is a cross-check or fallback. Never add those fields, other subtotals, grants or year-end balances. Read `flags` before claiming itemization is complete. Cite the filing URL and source ordinal. Recipient and purpose fields are extracted from the description. Verify the text and leave uncertain names unidentified. A keyword hit can refer to a beneficiary or intermediary. Preserve missing detail, unavailable sources and explicit zeros separately. Use this tool's own coverage for annual activity. Earlier years and recent filing releases can be incomplete.

## Foundation investment disclosures

For a portfolio question, use the investment tools directly when available. Ask for clarification if the name resolves to multiple filers.

- For one foundation, call `get_foundation_investments` with `foundation` set to a name or EIN. Set `year` for a specific period-end year. Omitting it selects the latest indexed return, even if unparsed. Read `annual_history` by filing and date. For original Part II descriptions, use `include_lines=true` and follow `next_offset` as `offset` until null.
- For a fund or manager keyword, call `search_foundation_investments` with `year` and `query`. Without a dimension each result is a filing line. For annual balances per foundation, supply an exact, case-insensitive category or name in `query` and set `dimension` to `asset_class`, `strategy`, `mandate`, `manager` or `vehicle_name`. For example, use `{"year":2024,"query":"Venture capital","dimension":"strategy","minimum_usd":100000000}`. The threshold applies after aggregation. Follow every page before counting or summing a screen.
- For year-wide comparisons, call `get_foundation_investment_coverage` with `year`. Report coverage status and distinguish indexed periods, annual selections and foundations with qualifying balances. A strategy screen and the coverage tool can use different classifications.

Lead with the period end, year-end USD balance, disclosure level and filing link. Label missing returns, unavailable detail, unnamed allocations and explicit zeros separately. A null private total means no qualifying amount was identified. Never fill a gap with an older manager name. Keep audit evidence separate and avoid double counting overlapping classes, strategies and mandates. A mixed allocation cannot establish a venture amount. A name match alone cannot confirm an LP relationship. Report holdings separately from grants and new commitments. If another source differs, compare object IDs, serving version, eligibility and manager matching before combining results.

## Grantmaking and access

Read [shared evidence rules](../azimuth-research/references/evidence-rules.md). Start with the applicant, concrete case and selected funder/partner rather than an undifferentiated web prospect list. Resolve identities using `search`/`fetch`; use selected-peer observations or purpose rows only when the relevant tools are available. An incoming funding card for a foundation does not list its outgoing grants.

Inspect current official guidelines, application/program pages, original award/filing records, reports and project announcements with native search. Keep warehouse age, source publication date and date checked distinct. Old warehouse visibility does not establish inactivity; an active website does not establish an open relevant cycle. Do not roll a past deadline into a new year.

Build an account row with program/instrument; applicant/geography/activity fit; amount and individual-award basis; current cycle and timezone if stated; invitation/application/sponsor route; official contact/channel; relationship provenance; materials/readiness; source/check date; and proposed pursue, validate, steward, hold or set-aside disposition. Leave uncertain amounts and contacts unknown. Do not turn a multi-year aggregate, cohort total or deal value into a typical grant check.

For public bridge, DAF/donor or housing-finance research read [public routes and capital](references/public-routes-and-capital.md). Those methods add source-backed leads, not warm relationships. Prioritize an application or outreach only when route and case fit are supported; otherwise prioritize the missing checks. Include the applicant's capacity and timing before proposing a solicitation plan.

For a broad roster, follow [funding inventory and landscape depth](../peer-funding-comparison/references/funding-inventory.md). Retain every candidate with discovery provenance and research status (`unreviewed`, `checked`, `blocked`, `conflicting`, or `deferred`) separately from strategic disposition. Keep material blockers and unworked categories visible even when the narrative highlights only a few recommendations. A named-funder review stays scoped to that funder. Follow [research review](../azimuth-research/references/research-review.md) for conflicts and explicitly requested enrichment. Native research supplies current checks; the MCP does not silently call another web-search provider.

## In Claude

In Claude Code the tools appear as `mcp__grantdata__<tool>`; in claude.ai they sit under the GrantData connector. Every tool is read-only, so call them freely. There is no save tool on this connection; keep findings in the answer.

Use Claude's native web search and page fetch for currentness checks and original sources. Fetch the page you cite; a search snippet is a lead.

GrantData returns structured data for a text answer. Render comparisons as Markdown tables yourself; do not wait for an app panel.

When the plugin is installed, the guides are already local skills. Call `get_research_workflow` only for a reference you do not have or to confirm the deployed version.

In Claude Code, when several candidates need the same verification, delegate one candidate per parallel subagent with the same rubric and question definition, then collect one disposition table. Keep the final judgment in the main thread.

Deliverables: in claude.ai use an Artifact or Doc for a packet; in Claude Code write a dated Markdown file into the project and say where it is. State that nothing was saved to GrantData.

Keep a claim/source table in the answer. Mark each claim observed, user-stated, inferred, recommended or unknown.

For warehouse queries through any other tool: `grant_edges` is a relationship rollup over the row lanes (Schedule I, spider), never a third lane; sum the row lanes, deduped by funder and recipient EIN. `kg_nodes` joins on `node_id`, not `ein`.

When a table cell shows a funder → recipient arrow, copy the direction from the tool payload's funder and recipient fields; do not infer it from the order names appear in the prompt.

Fetch each funder's current guidelines or program page and cite its URL and the date checked. Keep warehouse year, page publication date and check date distinct in the account row.
