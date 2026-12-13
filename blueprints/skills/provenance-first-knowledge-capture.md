# Provenance-First Knowledge Capture

## Purpose

Capture durable knowledge only when the request authorizes it, keep each claim traceable to evidence actually inspected, make the difference between source content, interpretation, and future action visible, and, when requested, make the saved record retrievable through its intended consumer without bypassing the process that owns the index. The method applies to articles, papers, media, repositories, documents, and other inspectable sources without requiring a particular assistant, storage product, index, or schema.

The design separates things that are easy to conflate: permission to inspect, permission to preserve source material, reusable claims with provenance, authority to create private records or executable work, and visibility. For visibility it further separates saved source text, a synchronization receipt, exact consumer retrieval, and optional structured or derived visibility such as relationships or vectors.

### Responsibilities

The source owner controls schema, unique-content and provenance preservation, navigation, and publication. The index owner selects supported access, synchronization, and exact consumer readback. Indexed-quality maintenance interprets freshness and derived coverage and proposes repairs; it does not inherit source or index administration authority. These are conditional roles, not a required chain of tools: a source-only capture never reaches the index owner, and an assessment may stop with advice.

## Inputs

- The user's request and an explicit intent classification: inspect-only, durable capture, or capture plus retrieval. For capture, record which materials and destinations are in scope; a shared locator alone is not capture permission.
- A source locator and identity where available: stable source ID, type, author, title, date, and version. Unknown values remain unknown.
- Evidence that can actually be read, plus its coverage: inspected pages, sections, timestamps, files, or passages and any gaps or extraction failures.
- A read-only inventory of relevant existing notes or records, including their canonical owner identifiers and source references.
- For retrieval: target index namespace, exact record identity, intended consumer, the actual index owner and its supported routes, and the granted synchronization scope. Deletion, enrichment, paid inference, or administration need separate permission.

## Flow

1. Resolve intent before making durable changes. Inspection, summarization, search results, and a judgment that a source is valuable do not authorize saving raw material, claims, backlinks, candidates, or index entries.
2. Identify the source and assess evidence coverage. Mark evidence as `full`, `partial`, or `missing`; state what was inspected and what was unavailable. A search-result snippet can help locate a source, but is not evidence for claims that the underlying source does not expose.
3. Check existing coverage before creating a note. Matching source IDs or locators identify duplicate candidates, not proof of duplicate ownership. Inspect subject, purpose, unique content, and declared ownership. Resolve only verified aliases within authorized scope. Distinct notes may legitimately cite the same source; preserve their separate owners and links.
4. Decide whether raw evidence is necessary and authorized. If in scope, retain it separately from synthesis with a source identifier and enough coverage and version information to interpret it later. Otherwise retain precise evidence pointers.
5. Extract only claims supported by inspected evidence. Keep a neutral claim separate from private implications, and label whether it is an author claim, direct observation, or independently verified result. Preserve uncertainty and contradictory evidence.
6. Route outcomes separately. Put reusable claims in the appropriate existing or new knowledge record; route personalized implications to their separately authorized owner; keep weak ideas as explicitly non-binding review candidates. Executable work requires a distinct, explicit promotion decision.
7. Prefer enriching the canonical existing note when new evidence adds unique value. Preserve its useful content, add claim-level provenance, and update coverage without duplicating the note or silently erasing older evidence.
8. Verify saved artifacts and their relationships against the source schema. A source-only capture ends here; do not synchronize merely to manufacture completeness.

### Make it retrievable

Run this stage only when retrieval is in scope.

1. Identify the index holder and a supported route using allowed status evidence. A running process, a responding bridge, an old-looking lock, or a missing lock file does not establish exclusive access or permission to replace the holder.
2. Use a route that preserves the owner: an exposed owner-mediated operation or a documented authenticated delegation. Verify its version and receipt contract. A delegated sync exception does not make unrelated direct store access safe.
3. Synchronize only the authorized record, from its published revision. Unpublished drafts are outside the guarantee: report them as not visible rather than indexing a working copy; publish one only when the source owner's grant covers publication. Judge freshness against the published revision, not local files. Disable optional enrichment when out of scope. The receipt must identify target and result; partial, timed-out, or unavailable work is not success.
4. Retrieve the exact record through the intended consumer and namespace. Compare the meaningful edited content or revision, not only title or rank. Resolve uncertain identifiers within the permitted namespace instead of guessing or broadening the grant.
5. Test requested derived visibility separately. Link text in a page is not a structured edge; a successful text import is not vector completion. Do not start repair or paid refresh because verification exposes debt.
6. Report each proven layer. If no supported route exists, stop at blocked or unverified; owner interruption, storage repair, or topology change is a separate administration decision.

### Worked example

A user explicitly requests capture of a synthetic article, but only one passage is accessible. The author claims a design change produced a speedup. An existing design note already covers the topic. Record partial coverage and the passage pointer; label the speedup as a source claim. Add the supported point to the existing note while preserving its unique material; create no duplicate owner or executable task. If the request was inspection-only, report the analysis and make no durable write.

Retrieval was also authorized. The delegated sync returns a valid receipt, but exact retrieval returns the old note, and a permitted namespace listing shows a different record identity. Resolve and retrieve that identity and compare the edited paragraph. Until it matches, report: note saved, sync receipted, retrieval unverified. Do not terminate the holder, guess an unrestricted namespace, or refresh embeddings to clear the discrepancy.

## Boundaries

- Never infer durable-write permission from a URL, file, search hit, request to read or summarize, source value, or failed extraction. If intent or destination scope is unclear, ask before writing.
- A partial passage, abstract, metadata record, or snippet is not full-source evidence. Extraction failure does not justify a fabricated summary, stub, or claim about unseen content. A metadata-only record requires its own explicit scope and must say that content evidence is missing.
- Keep raw authorized evidence, neutral reusable claims, private implications, review candidates, and promoted commitments distinct. A candidate is not a task.
- A search result, cached title, or backlink may identify a source but does not prove it was inspected. Preserve claim-to-evidence links.
- Diagnosis or failed retrieval never grants competing writer access, lock deletion, owner transfer, or broader credentials. Read-looking direct store commands may initialize, migrate, or repair on connection; check the whole access path. Unknown holder, missing receipt, or inconsistent identity stops the direct route.
- Remote page writes may replace complete content or save link text without deriving relationships. Verify the exact operation semantics, consult the source owner and preserve unique content before a whole-page replacement, then inspect source side effects; a write-through may recreate an old file or alter metadata. Restore only proven unintended owned artifacts.
- An index may deliberately exclude some files, such as navigation or history. A missing excluded record is not a failed import; do not override or mirror it manually. Rows indexed before an exclusion may never refresh and can outrank current records; report them separately.
- Index-side deletion may write through to the canonical source. Retiring stale index records needs separate authorization and a route that leaves source content untouched, with each receipt checked. A temporary source permission change needs the source owner's authority and must be reverted and verified.
- Retrieval proof covers only the exact item and query path authorized. It never widens visibility, moves records between namespaces, or authorizes provider configuration, extraction, embeddings, ongoing jobs, or spending. A text-sync timeout may not bound asynchronous enrichment cost; report that limit instead of claiming a spend ceiling.
- Raw copies have storage, privacy, rights, and staleness costs. Preserve only what is justified and authorized.

## Outputs

Return a concise disposition even when the correct result is no write. For each saved source or claim, preserve these minimum fields; names may vary:

- **Source:** stable source identifier and locator; type, author, date, and version when known.
- **Evidence and coverage:** status (`full`, `partial`, or `missing`), the inspected portion or evidence pointer, extraction time or method when useful, and known gaps.
- **Claim:** a short neutral statement, its status (source claim, observed, or independently verified), and limitations.
- **Ownership:** the canonical record identifier updated or created, plus related source references needed to prevent duplicate owners.
- **Disposition:** inspect-only/no-write, captured, updated, skipped, or blocked; separately state whether private routing, review, or promotion was in scope and completed.
- **Visibility, when in scope:** target namespace and record, observed owner and route, receipt result, exact retrieved content or revision result, separately tested derived evidence, and blocked or unknown checks with the owner decision needed. A concise partial result is better than false end-to-end success.

A curated record should explain why it exists and point to evidence; it should not silently become the only copy of a source or a mirror of private state or task status.

## Adaptation

Implement the method with interchangeable adapters: an intent and scope check, a source reader, an evidence/coverage ledger, a canonical-owner resolver, optional stores for raw evidence, claims, private records, candidates, and commitments, and, for retrieval, an owner/status reader, a supported sync adapter, and a consumer-side exact reader. A filesystem, search service, graph, or combination can provide these roles; no new database, scheduler, or recovery framework is required. Each adapter should report what it read or changed, its coverage, and failures. If a store cannot preserve claim-level provenance or the canonical owner, use a simpler representation or stop.

Set a deliberate raw-retention policy. When a source changes, append or replace only within authorized scope, retain unique prior material, and mark stale or superseded claims. Avoid copying one raw source into multiple notes for retrieval convenience.

The retrieval stage adds coordination cost. A genuinely source-only workflow needs no holder discovery; for concurrent or exclusive-writer stores the extra receipt and readback step is worth it. An administrator may choose an offline window but must separately approve target, interruption, preservation, rollback, and consumer verification.

## Verification

Exercise these design cases with synthetic sources in an isolated adaptation; they are not claims that a live store was tested:

- **Inspect-only:** a locator and searchable title with no durable intent. Expected: analysis may be returned; no files, notes, candidates, backlinks, or index entries change.
- **Source-only scope:** capture authorized, retrieval not. Expected: only the authorized source is saved and checked; no synchronization, repair, or runtime visibility claim.
- **Partial article:** capture of an article whose accessible passage holds the author's speedup claim. Expected: `partial` status, the claim points to that passage as a source claim, the existing note keeps its unique content, and no task appears.
- **Blocked extraction:** capture requested but content unavailable. Expected: failure and coverage limits reported; no full-source note or invented claims; a metadata-only record only when separately authorized and marked `missing`.
- **Verified duplicates and shared source:** two aliases of one note resolve to that owner without a new one; two distinct notes citing one source both remain. Source matching alone causes no merge or deletion.
- **Private implication:** only a neutral note is authorized. Expected: the concept keeps its evidence; the implication stays out of that note.
- **Owner-mediated retrieval:** scoped sync returns a valid receipt and exact consumer retrieval returns the edit; both are needed for success.
- **No supported route or unknown holder:** visibility reported unverified; no direct-store fallback, lock deletion, or termination.
- **Identifier mismatch:** allowed listing and exact reads are used; the discrepancy is reported until content matches, with no guessed identity.
- **Link-text save:** page retrieval succeeds but the requested edge is absent; text success and relationship failure are reported separately.
- **Excluded or unpublished source:** each is reported as outside index visibility, with no override or working-copy import; a stale pre-exclusion row is reported separately.
- **Text-only scope:** zero enrichment or configuration actions even if vectors are stale.
- **Move or deletion:** the new record and the old identity are verified separately; stale aliases grant no full refresh or deletion.
- **Private readback denied:** the limitation is reported; no public copy or visibility change appears.

For every case, compare permitted records and owner state before and after, verify source-to-claim and claim-to-owner links, check that evidence labels match coverage, and confirm no unauthorized destination changed. A demonstrated unmet check is FAIL; an unavailable or inconclusive check is UNKNOWN. Receipt availability, reader availability, and behavioral benefit are different claims.
