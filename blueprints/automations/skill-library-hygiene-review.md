# Skill Library Hygiene Review

## Purpose

Review a bounded skill-library inventory and prepare proposals that help maintainers improve discoverability, ownership clarity, and upkeep. When procedures appear to teach the same capability, the review's decision step proposes whether to keep, specialize, redirect, or consolidate them. Aim for one actionable owner per reusable procedure without erasing unique scope, safety conditions, or consumers.

### Why map ownership first

Similarity is a discovery clue, not proof of duplication or permission to edit. A consolidation can break a caller, weaken an exception, or exceed authority. Map requirements, interfaces, and consumers first. Ownership confidence and change authority are separate: strong evidence may support a proposal while the authorized action remains no change.

## Inputs

- The repository root, such as `<repo-root>`, and the agreed skill-library roots within it.
- The previous review report, when available.
- The current ownership and usage evidence that the maintainer has approved for this review.
- For each overlap candidate: its instructions, triggers, non-trigger conditions, exceptions, outputs, and revision.
- Search terms and bounded surfaces: names, paths, headings, commands, output tokens, trigger phrases, prompts, tests, manifests, projections, scripts, and known installed copies.
- The owner and change authority for each source, destination, caller, and compatibility surface.
- A report destination such as `<report-dir>`.

If the owner, consumer boundary, or authority is unclear, preserve behavior and mark the question unresolved. Do not infer permission from a relationship graph, annotation, successful search, or prior edit.

## Flow

1. Inventory the agreed roots and record the review scope.
2. Check names, owners, references, and evidence for missing or unclear maintenance signals.
3. Rotate a deeper review across bounded groups over successive runs; record which group the current review covered.
4. For overlap candidates, build the requirement-to-owner map, bound the consumer search, and choose a disposition (below).
5. Draft prioritized proposals with evidence, uncertainty, and expected impact.
6. If a required root is unreadable, report failure rather than a clean review. Treat a missing previous report as unavailable rotation context and state the resulting coverage limit.
7. Return the report to a maintainer for a separate decision.

### Decision step: requirement-to-owner map

Create one row per material requirement: stable ID, behavior and trigger/non-trigger conditions, source evidence, current owner, consumers, exact interface, classification, destination or redirect, authority, and required proof. Classify as `KEEP`, `OWNED_ELSEWHERE`, `SPECIALIZATION`, `MIGRATE`, `ALIAS_OR_PROJECTION`, or `UNRESOLVED`. An alias or projection points to an owner; it is not automatically another owner.

Inspect behavior, not filenames. Distinguish duplicates from specializations that narrow eligibility, add evidence, or carry conditional authority. Keep a specialization with its narrow owner if moving it broadens its trigger or weakens its boundary. Give the reusable method one actionable owner; caller guidance only routes to it.

### Bound the consumer search

Search exact interfaces, then distinctive triggers and likely indirect consumers, including role phrases that never name the owner ("the routing owner", "its fallback order"). When one concept leaves an owner that keeps other duties, also search that concept's vocabulary and synonyms. Include installed or runtime copies outside the repository that route through a replaced procedure, and check whether the new owner reaches environments the old one did not. Record surfaces, terms, exclusions, and gaps; classify findings as active consumers, history, or noise. State confidence only within those bounds. Empty link searches, no observed usage, age, and similarity do not prove obsolescence.

Propose no change when scopes differ or a common owner would blur them. Consolidation may not justify added hops, larger common-task context, interface risk, or small savings. Preserve useful specializations when moving a shared core.

### Proof gates for a later authorized move

The review only proposes. If a maintainer later authorizes a move, the proposal should name these gates: write the destination and verify scope, exceptions, discoverability, and interfaces first; update known internal callers in the same batch and test exact routes and composed behavior; remove or compress the source only after destination and caller proof passes. When internal callers are fully enumerated, retire the old interface rather than leaving a permanent tombstone. A true unknown or evidenced stable external consumer may justify a bounded redirect with a review condition, not an endless chain.

### Worked synthetic example

The review covers six entries in `<repo-root>/skills/group-a`, with `group-a` as this run's deeper-review group. Evidence is limited to the approved ownership index, references within the agreed roots, and a usage summary covering the last 30 days. The index assigns `<capability-alpha>` to `<maintainer-a>`, while an in-scope ownership note names `<maintainer-b>`; two in-scope references point to it. `<capability-beta>` has no owner entry, is referenced by `<capability-gamma>` in two in-scope files, and has one recorded use in the window; the usage summary does not cover other contexts.

Two entries, A and B, both classify incoming work. A handles ordinary cases; B requires corroboration and second approval for uncertain, high-impact cases. A prompt says "use the quick intake checklist" without a link; searching that phrase finds an implicit consumer of B that an empty link search would miss.

Expected proposals: ask the maintainers to reconcile `<capability-alpha>` ownership; ask a maintainer to confirm ownership of `<capability-beta>` and whether its references remain current, marked uncertain because usage coverage is limited. Mark the shared classification rule `MIGRATE` to A only if A's ordinary scope is preserved, keep B's stricter rule as its `SPECIALIZATION`, and list the implicit consumer; if its owner is out of scope, propose a caller update rather than a redirect or deletion. Do not edit any entry, and do not propose retirement from age or low usage alone.

Failure case: if an agreed root is unreadable, return `FAILURE`, name the unavailable root, and state which portion was not reviewed; do not report a clean review or propose actions for unseen entries.

## Boundaries

- Treat any cadence as a suggestion for review planning, not a deployed schedule.
- Do not edit, rename, archive, delete, install, deploy, or otherwise change skills or runtime state. An ownership map is analysis, not authority.
- Do not infer that low usage, age, similarity, search silence, graphs, metadata, or absent tests make a skill disposable or grant permission.
- Preserve safety conditions, conditional authority, non-trigger rules, unique examples, and exact interfaces in every proposal. If other-owner work, uncertain ownership, or an uncovered consumer is involved, name the approval or evidence needed to proceed.
- Avoid proposing reciprocal pointers, long redirect chains, or requiring both procedures for ordinary work.
- Keep private implementation details and secret contents out of the report.

## Outputs

Write a proposal report containing the reviewed scope, the deeper-review group, prioritized findings, supporting evidence, confidence, and unresolved questions. For each overlap decision include the requirement-to-owner/consumer/interface map, search bounds and confidence limits, classifications with rationale (including retained specializations, aliases, and any no-change rationale), and a separate proposed change set naming destination, source, callers, compatibility, authority, and proof gates. Mark each action proposed or unresolved. The report is advisory and does not apply its proposals.

## Adaptation

Choose repository-specific roots and a review rotation that fit the available ownership and usage evidence. State the limits of those inputs and retain the proposal-only boundary. A weekly inventory and monthly rotating deeper review can be a starting cadence; adapt it to maintainer capacity.

A shared owner can reduce drift but add hops or erase context; a local duplicate is safer while destination proof is incomplete. Judge future change locality separately from initial file count and context size: removing copies may touch many files, and a direct owner read may add context while making the next policy change a single edit. Measure before claiming context savings. Keep compatibility only for evidenced consumers or named risks, with an owner and recheck condition. Tools can inventory references; review must classify behavior, authority, and implicit routes.

## Verification

Confirm that the review stayed within its declared scope, made no repository or runtime changes, and returned proposals for maintainer review only. Exercise these fixtures:

- **Positive:** links and trigger phrases reach one owner; an implicit caller is found and listed in the proposal.
- **Negative:** empty link search plus missing external inventory stays bounded-confidence `UNRESOLVED`, not a retirement proposal.
- **Specialization:** ordinary work maps to the shared procedure; uncertain high-impact work keeps its narrower evidence and approval rule.
- **No change:** distinct scopes stay separate when consolidation would broaden a trigger or add costly hops.
- **Retirement gate:** any proposed removal names destination, discovery, caller readback, composed-route, interface, and repository checks that must pass first.
- **Unreadable root:** the run reports `FAILURE` with the unreviewed portion, not a clean review.

Report unverified proof plainly. A later consolidation is complete only when the destination is actionable, known consumers still work, narrow authority is preserved, and no pointer loop or unsupported deletion remains.
