# Funding inventory and landscape depth

Use this method for a broad funding matrix, opportunity universe, or funding landscape. A narrow entity lookup, named-funder check, or limited overlap question can remain concise and bounded to that request. Concise presentation does not reduce the agreed research scope.

## Establish the observed inventory before narrowing

Keep the user's accepted peer set and comparison roles. Resolve the selected real legal entities; a named program's parent funding remains parent-level until program-specific evidence connects it. A fictional applicant has no EIN: inspect the accepted real peers directly and do not invent an applicant identity or claim a tested applicant-funder gap. New organizations reached through funding are research leads; obtain a human selection before adding them to the accepted peer cohort.

Check the actual catalog and `list_data_collections` when available. Where supported, call `browse_research_records` with `collection="funding_relationships"` and each selected legal entity's EIN. Follow the returned `next_offset` until it is null, preserving the same filters. Respect the exposed page/offset bounds; an inaccessible page, repeated cursor, or remaining cursor beyond a tool limit leaves coverage incomplete. Do not bypass limits. A full page does not itself prove more results exist, and a first page is not the universe. Avoid purpose, donor-geography, or other narrowing filters unless they belong to the user's agreed scope.

The EIN filter may return both directions. Incoming support has the selected entity as recipient; keep its outgoing grants separately. Deduplicate incoming observations by resolved funder and recipient identity, retaining their source and any conflicts. Preserve returned year spans, grain, counts and quality flags. Do not add repeated pages, overlapping tool views or relationship aggregates to their underlying grants. `fetch` cards and capped `find_peer_funders` results orient research but do not replace the available paginated inventory. If a complete inventory path is unavailable, describe the bounded subset and the missing coverage.

Retain a compact coverage manifest: selected entity and EIN; collection and filters; offsets read and terminal cursor or bound; returned, incoming and outgoing counts; deduplicated pair count; observed year spans; source receipt and checked date. These describe the exposed records, not all real-world funding or a requested date window that the tool cannot filter.

## Investigate categories and useful paths

Review the whole inventory before choosing the strongest names. Map both funding roles/instruments and the funded programs or activities. Consider every material category revealed by the evidence and the user's case, including low-overlap and lower-dollar relationships; do not select solely by amount, shared-peer count or familiarity. Names and broad taxonomy alone do not establish roles or grant purpose. Keep unknown categories explicit.

For each material category, investigate actual award purposes and useful funder → other recipient → further funder paths. Verify new recipients' work and place before drawing lessons. Use category-specific purpose terms where supported, keeping mixed-purpose records and capped expansions legible. Follow paths that could change the case, reveal another funding route, test a supposed pattern, or address a coverage gap; record why other branches were deferred or set aside. One productive branch does not establish coverage of the other categories.

Use native public research alongside graph reads across these categories for original awards, program evidence, current routes and additional opportunities, even when graph coverage is substantial. Keep native discoveries and connected observations traceable and reconcile overlapping identities. Historical behavior, current eligibility and relationship access remain separate findings.

## Retain the roster and state completion honestly

Keep every candidate in the roster, including those omitted from the narrative. Record discovery provenance, category or unknown role, evidence, missing checks and next action. Track research status (`unreviewed`, `checked`, `blocked`, `conflicting`, or `deferred`) separately from a supported strategic disposition such as pursue, investigate, hold or set aside. Unreviewed is not rejected, unsuitable or inaccessible; an unchecked candidate may have no disposition yet.

Report inventory completion, category investigation and candidate qualification separately. Mark the observed inventory complete only when every selected entity reaches a terminal page within the supported surface. A remaining cursor, access failure or tool cap leaves coverage partial, even after every currently accessible page has been read. A developed landscape explains each material category with source-supported behavior, useful expansion findings and remaining gaps. If material categories or branches remain unworked, label the answer interim or partial and retain the work queue; do not call a short recommendation a completed landscape. A concise synthesis can accompany the full matrix, coverage manifest and roster in the requested artifact or conversation. None of these local outputs imply saving to the connected service.
