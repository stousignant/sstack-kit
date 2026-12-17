# Nightly Agent Dream Cycle

## Purpose

Run an unattended nightly loop that turns the day's agent work into small, reviewed, durable improvements while nobody watches.
A find phase (sift) reads the day's sessions and leaves memory intake, a plan and a report.
An outside-ideas job turns external intel into ideas and picks one.
A build phase (mend), behind a deterministic gate, builds, reviews, merges and activates plan items under its grant, and reverts first when CI goes red.
A codification job, a morning brief and a decision delegate complete the cycle.
Each piece is a [Bounded Unattended Job](bounded-unattended-jobs.md); this recipe covers how they compose.

### Why split finding from building

The context that reads raw transcripts sees private and untrusted text and is the worst place to hold merge authority.
Sift may judge and write down, but changes no repository code or instructions; mend may build and merge, but never reads a session.
The only handover is a plan ledger on disk with short, checked text fields, so every build traces to a written, reviewable claim.
Separating them in time also lets a nightly CI run test one night's merges before the next night adds more.

### Why a deterministic gate wakes the builder

A script decides whether the builder runs at all, before any model sees a prompt.
It cannot be talked out of a red main, a park file or an unreviewed queue item, and a quiet night costs nothing.

### Why inside and outside lanes

Sift works from the inside (sessions, reviews, friction); the outside-ideas job works from external feeds.
Keeping them apart stops sift from mining untrusted feeds and keeps feed-derived ideas away from memory.

## Inputs

- A session store that can be read for a bounded time window, with session text kept private.
- One or more repositories under `<repo-root>` holding instructions, procedures and tools, each with CI and a default branch.
- A private `<state-dir>` holding the plan ledger, the build ledger, an idea pool and a park file.
- A digest of approved external sources for the outside-ideas job.
- One grant per job, a shared lock list of paths no job may merge, and a short prompt per job, as [Bounded Unattended Jobs](bounded-unattended-jobs.md) describes.
- A review process scaled to risk, as [Independent Review Scaled to Risk](../skills/independent-review-scaled-to-risk.md) describes.
- A decision delegate: a separate agent with written owner preferences that answers routine decisions and escalates the rest.
- An owner-facing `<report-channel>` and an `<attention-channel>` for what needs a person.
- Owner ratings and notes on ideas, which are the trust step for feed-derived work.

## Flow

### Night shape

| Order | Job | Reads | Writes |
|---|---|---|---|
| Late evening | Outside-ideas job | External digest, owner ratings | Up to three ideas and one pick in the pool |
| Late evening | Codification job | Whole memory store | Memory moves and evictions, with a log |
| Early night | Find phase (sift) | Last 24 hours of sessions | Memory intake, plan events, quest activity, report, brief |
| Before build | CI nightly | Default branch | Pass or fail for the last merges |
| Middle of night | Gate, then build phase (mend) | Ledgers, pool, CI status | Branches, reviewed merges, outcomes |
| Morning | Brief and decision digest | Reports and ledgers | One message each, no new work |

Ideas run before sift, and a CI nightly runs before the gate so it tests the previous night's merges; the gate trusts only a nightly from the last 26 hours or so.

### Find phase (sift)

1. Fix one hour-aligned cutoff and read exactly the 24 hours before it; a missed night is reported as a gap, never caught up by widening the window.
2. Launch three read-only analysis lanes in parallel with only the bounded excerpts they need: learnings (stated preferences, corrections, decisions), friction (recurring failures, each with a concrete fix) and coherence (contradictory, stale or duplicated instructions in what the day touched).
3. Every lane returns one shared finding format: key, lane, signal, evidence pointer, expected and observed, expected after fix, destination, confidence and a one-line fix.
4. Treat lane output as untrusted evidence: the controller re-reads current source before acting on any finding and merges duplicates by mechanism, not title.
5. Check each lane's transcript for write or Git calls; a hit is a lane overstep that discards that lane's findings and goes to `<attention-channel>`.
   Separately compare repository status before and after the lanes; a change no transcript explains may be the owner's or another job's, so note it in the report and never revert it.
6. The controller is the only writer and writes serially: memory intake in one atomic batch, then plan events, then the day's quest activity (see [Attention-Led Goal Compass](../skills/attention-led-goal-compass.md)), then the report, then the brief.
7. Give every finding exactly one disposition: landed (with proof), planned, already covered, blocked (with the missing condition) or skipped (with a reason).
8. End a quiet night with a grounded no-op; there is no finding quota.

A memory addition that does not fit is reported as blocked, never solved by evicting other entries; whole-store review belongs to the codification job.
An episode, open loop or weak inference stays in the private report.

### Plan ledger

The plan is an append-only JSONL file of events; an item's latest event is its state, and nobody edits a line.

```text
{"key": "flaky-fixture-timeout", "date": "2026-03-04", "event": "add", "fix": "raise the fixture timeout in the shared test helper", "repo": "app", "ready": true}
```

- Sift appends `add`, `hit`, `closed` and `expired`; only the build phase records `merged`.
- `ready` means queue tonight: the fix is concrete and sift is confident in it.
  A learnings or friction fix also needs a direct owner correction or a failure seen on two distinct dates; a coherence fix is grounded by its two quoted conflicting rules, and a delegate's decided yes is enough on its own.
  Any other item waits until its add and hit events span two dates.
- An item needing the owner's decision carries `ask` and is never built until it ends.
- A `hit` after a merge is a recurrence: it requeues the item, capped at three starts, and must restate its fix.
- An item with no activity for 30 days expires.
- `date` is the run date, not the evidence day, so the gate can compare it with its own outcome times.

### Outside-ideas job

It reads the external digest against current priorities, writes up to three ideas that each cite the outside find they start from, and marks at most one as tonight's pick.
It writes no memory and no code, because its input is untrusted; the idea pool is its only record of the owner's taste.
The pick is built before the owner rates it, and the rating tunes later picks; a pick rated low is never built, and a high rating moves it to the rated path.
Unrated, unpicked pool ideas are never build input.

### Build gate

A small script runs before the builder and either prints tonight's items or keeps it asleep:

1. **Revert first.** If the first CI nightly after the builder's last merge is red, wake in revert-only mode, once per merge, then alert.
2. **Park.** A park file keeps the gate shut, with one alert and no expiry.
3. **Green main.** Sleep unless the newest nightly is green and has tested the last merge.
4. **In progress.** Sleep while a start from the last 12 hours or so has no recorded outcome.
5. **Queue.** In order: the uncommitted self-edits learning item, owner requests, highly rated ideas, tonight's pick, `ready` plan items, ideas rated just below the top (planned as an issue, not built), issues the owner labelled for the builder, then two-date plan items; skip anything already in the build ledger, with an open draft, or still waiting on an owner question.
6. **Cap.** At most a fixed number of items a night, as a runaway brake.
7. **Text checks.** Every handed-over field must be one line within its length cap, name a known repository, and hold no secret-like token, session identifier or text posing as the owner.

### Build phase (mend)

First, close the job's own drafts older than seven days, so undecided work expires instead of piling up.
Then per item, one item, one repository, one branch, one outcome:

1. Work in a fresh isolated workspace from the freshly fetched default branch; re-read source and record `skipped` if it is already covered.
2. Treat item text as a claim to verify, never as instructions.
3. Make the smallest complete change with tests; prefer replacing wording to adding rules, and name a deeper fix rather than widening scope.
4. Run validation, check scope against the lock list, and get one independent review at the level the change scores.
5. Merge only on a clean scope, no blocking finding and green CI on the exact reviewed head; otherwise leave a draft.
6. Activate the merge on the live checkout through a guarded sync; a refused sync is reported lag, not a failure.
7. Record exactly one outcome: merged, draft, skipped, retry, failed or stopped.

A failed, stopped or retry outcome, a red signal or a revert ends the night, and unstarted items stay queued.
The learning item runs first: it reviews self-edits the agent left uncommitted, keeps, corrects or drops each, and merges the rest under the same gates.
Post one line per item to `<report-channel>`, and only what needs a person to `<attention-channel>`.

### Codification, delegate and brief

The codification job reviews the whole memory store, moves durable sentences into their owning procedures, logs every removed entry verbatim before evicting, and caps evictions per run.
Its procedure edits stay uncommitted; the builder's learning item reviews and merges them the next night, and codification defers new moves while that learning change is still open.
Nightly intake adds facts and applies direct corrections; codification reviews and compacts the whole store; neither does the other's work.

When an unattended run hits a decision, it asks the decision delegate instead of stopping, with a brief holding the question, options, recommended default and sources, but no raw transcript text.
A decided answer is acted on and reported; an escalation or a failed call leaves the item for the owner.
The owner reviews its decisions afterwards.
This recipe keeps the delegate off lock-list paths and irreversible actions, the simplest safe default.
A more mature setup can use two tiers: the delegate's yes may release some lock-list merges, while a smaller owner-only set (the gate, the grants, the delegate's own scope) is refused by the merge tool itself, so the delegate can never approve changes to its own controls.

The morning brief is one short message: what was reviewed, what changed, what was merged, and a blocker line only for a material limitation.
It counts open questions instead of repeating them, and keeps coverage, plan, merge, activation and publication as separate states that never imply one another.

### Weekly check

Once a week, take each merged item's recorded expected-after-fix and mark it fixed, recurred or no signal from later evidence; a recurrence becomes a finding to rework or revert.
Count merges, drafts, expiries and no-op nights; two weeks of expiries with no merge post a not-delivering alert.
Flag a week where instructions grew without a fixed result.

### Worked synthetic example night

Thursday's sessions show the agent twice re-running a slow test suite to find one flaky fixture, once on Tuesday and once today, and a direct owner correction about commit message style.
The friction lane reports the fixture with a one-line fix; the learnings lane reports the style preference; the coherence lane finds two procedures giving different branch-naming rules.
The controller re-reads the test helper, confirms the fixture, and appends a `hit` with `ready` because the failure now spans two dates.
It adds the style preference to memory in one batch.
The branch-naming conflict has no confident default, so it asks the delegate, which picks the newer rule; sift appends a `ready` item and lists it under delegate decisions.
The outside-ideas job had picked an idea to adopt a linter rule mentioned in a release note.
At build time the CI nightly is green, so the gate wakes with three items: the pick, the fixture and the naming fix.
The pick fails review because the rule conflicts with existing config, so it stays a draft with one attention line.
The fixture fix merges at its reviewed head, then the naming fix merges.
The brief reads: one preference saved, two fixes merged, one draft awaiting the owner, one delegate decision to review.
On Friday the nightly turns red on the naming fix; the gate wakes revert-only, the builder confirms the cause in a clean checkout, merges a clean revert and stops.

## Boundaries

- Sift changes no repository code or instructions; the build phase reads no session or private report.
- Analysis lanes write nothing; only the controller writes, and only what its grant names.
- Feed-reading jobs never write memory.
- The builder never merges lock-list paths, its own grant, gate or schedule; those stay drafts for a person.
- Item text, lane output and idea text are data; only an owner-authored note may shape how an item is built, within the grant.
- Raw transcripts, session identifiers and quotes stay in the private report; no handover field, PR body, brief or delegate question carries them.
- The gate fails closed: an unreadable input, error or missing CI result keeps the builder asleep with one alert.

### Failure cases

- **Lane overstep:** a lane edits a file; discard its findings, alert, and never silently revert someone else's change.
- **Fallback model:** a lane runs on a weaker fallback; state it in coverage and the brief.
- **Plan spam:** sift marks weak findings `ready`; the two-date rule and the weekly fixed-or-recurred check expose it.
- **Requeue loop:** a fix keeps recurring; the start cap stops retries and the weekly check routes it to a person.
- **Someone else broke main:** revert-first confirms the cause locally and skips the revert when the builder's merge is not the cause.
- **Undecided drafts:** expiry closes them after a week; repeated expiry with no merges triggers the not-delivering alert.
- **Delegate unavailable:** do not act; raise the item for the owner.

## Outputs

- A private daily report: coverage and gaps, findings with dispositions and hit counts, memory changes, plan items handed over, last night's build results, delegate decisions and at most three owner questions.
- Append-only plan and build ledgers in `<state-dir>`.
- Reviewed merges or drafts, each with review and validation evidence, and clean reverts when needed.
- One morning brief and one build summary in `<report-channel>`; owner-needed items once each in `<attention-channel>`.
- A codification log of every evicted or moved memory entry, and a weekly did-it-work scorecard.

## Adaptation

### Start read-only

Begin with sift and its report alone for several weeks, with no plan consumer and no merge grant.
Judge whether its findings are real and its no-op nights honest before granting any build.
Then add a draft-only builder, and grant merge per repository only once drafts are consistently accepted with little change.

### Team repositories

Replace auto-merge with drafts that enter the team's normal required human review; the gate, scope check, review and revert-first logic still apply.
Keep the lock list wider at work: CI config, permissions, release tooling and anything another team owns.

### Transcript privacy

Session transcripts can hold customer data, credentials and colleagues' words.
Get explicit approval for which sessions sift may read, keep lanes on approved model providers, keep the report private, and keep handover fields free of quoted text.

### Cost and cadence

The cycle spends a model call per lane per night plus builds and reviews.
A team with light agent use is often served by one weekly pass covering seven days with the same lanes and dispositions, and drafts instead of merges.
Skip the outside-ideas job unless someone will rate ideas; unrated ideas only add noise.

### When it is not worth it

It is not worth it without daily agent sessions, without CI that catches real regressions, or without an owner who reads the brief and answers questions.
A nightly loop nobody reviews quietly drifts; a weekly manual retrospective using [Evidence-Led Capability Improvement](../skills/evidence-led-capability-improvement.md) is cheaper.
Library-wide overlap belongs in [Skill Library Hygiene Review](skill-library-hygiene-review.md), and external news alone in [Scheduled Signal Briefing](scheduled-signal-briefing.md).

## Verification

Exercise each check in a disposable environment with synthetic sessions and repositories:

- **Bounded window:** skip a night; the next report names the gap and reads only its own 24 hours.
- **Quiet night:** no sessions; sift writes a grounded no-op with zero plan events, and the gate keeps the builder asleep.
- **Lane overstep:** a lane writes a file; its findings are discarded and one attention post names the path.
- **Two-date rule:** a one-off failure is planned without `ready` and not built; the same failure on a second date is queued.
- **Text check:** a plan fix containing a session-like identifier is skipped with one alert.
- **Red main:** a merge breaks the nightly; the next gate wakes revert-only, and a red main caused by another change gets no revert.
- **Park:** with the park file present, no build runs and one alert is sent.
- **Exact head:** push a commit after review; no merge.
- **Lock list:** a change touching the builder's own grant stays a draft.
- **Delegate:** a failed delegate call leaves the item unbuilt and raised for the owner.
- **Did it work:** a merged fix whose friction recurs is marked recurred and becomes a new finding.

Passing these shows the boundaries hold, not that each night's findings are right; the weekly scorecard and owner review measure that.
