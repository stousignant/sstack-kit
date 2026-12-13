# Independent Review Scaled to Risk

## Purpose

Decide whether a change needs independent review, how deep, and when the review counts, so effort tracks risk instead of habit. It applies to code, configuration, and instruction changes by people or agents.

### Why score instead of always reviewing

Full-depth review of everything trains skimming; no review lets wrong instructions and unsafe changes ship silently. A small explicit scoring rule makes the level predictable, auditable, and tunable from logged outcomes.

## Inputs

- The final diff, its exact head revision, and which context wrote it.
- The task contract: request, acceptance criteria, exclusions.
- The declared validation and its result on that head.
- Reviewer models acceptable at each level.
- The reserved changes that always need a human.

## Flow

### Score the final diff

Score after the implementation is finished, not from the plan. Clearly meaning-free fixes (typos, broken links, formatting) and a clean revert of a reviewed change are exempt. Otherwise add the signals that apply:

| Signal | Points | Applies when |
|---|---|---|
| High-risk | +3, and at least deep | security, credentials, migrations, CI or release controls, destructive operations, uncertain external side effects |
| Live effect | +2 | merging changes runtime behavior of a service, schedule, or deployed site |
| Instruction surface | +2 | a meaningful change to agent instructions, shared doctrine, job prompts, or grants |
| Contract | +2 | a new or changed interface, schema, architecture, or dependency direction |
| Delegated | +1 | another context wrote most of the diff |
| Large | +1 | roughly 300+ non-mechanical lines, or the change spans modules |
| Untested | +1 | changed behavior has no test |

Instruction changes earn points because tests cannot see a wrong instruction and an agent follows it silently.

### Map score to level

| Score | Level | Reviewer |
|---|---|---|
| exempt, 0-1 | none | the author's own checklist pass |
| 2-3 | standard | one fresh reviewer |
| 4+ | deep | a stronger fresh reviewer, plus a second engine pass for non-documentation changes |
| reserved change | human | deep review, then a named person's explicit yes |

The controller may raise a level, never lower it, and records why. An unattended job raises none to standard: every merge it makes gets an independent review.

### Run the review

1. Use a reviewer independent of the implementer: a fresh context, preferably a different model, with no access to the implementer's reasoning or confidence.
2. Give a read-only brief naming the exact branch and head; the reviewer confirms the head first, and a review reporting another head is discarded. Prefer a pinned read-only snapshot.
3. Ask for a verdict, blocking findings first with file and line evidence and how to confirm each, commands run, and what was not inspected.
4. At deep, add a second pass with a different lens on the same head, such as an automated bug hunt for non-documentation changes. A required second pass that fails or returns no findings list is a missing review.

### Verify the reviewer actually ran

A finished process is not a finished review. Check that the output parses, is not an error, and holds a verdict or findings list, and that the observed model, read from usage records rather than the request echo, is the one requested. A wrong-model or silently fallen-back review is advisory only. Remove scratch files the reviewer reports writing.

### Triage findings

A finding is a claim. Mark each **confirmed** (reproduced or read in the cited source), **rejected** (with evidence), or **deferred** (real but out of scope, with a follow-up). Only confirmed findings block. An unresolvable blocking claim gets one fresh checker; if still unresolved, hold. Neither implement an unconfirmed finding nor argue a confirmed one away.

### Re-review the delta

After fixes, inspect the exact post-review delta and rerun affected validation. Request a targeted re-review only when the delta adds high-risk behavior, materially changes a reviewed contract or authority boundary, fixes a finding by a substantially different design, or cannot be verified by inspection and deterministic evidence. A new revision alone does not require a new review.

### Merge and recover

Pin the merge to the exact final head: the one reviewed, or one whose post-review delta was inspected under the rule above, and on which validation passed, so a later push cannot ride in unreviewed. If a merged change breaks something, revert first, then investigate.

### Worked synthetic example

A delegated worker changes a scheduler script and its prompt with no test: live +2, instruction +2, delegated +1, untested +1, score 6, deep. The reviewer gets head `<sha-a>`; the parallel engine pass returns a usage-limit message, so it is missing and rerun. Of two findings, one reproduces (confirmed, fixed) and one cites a nonexistent function (rejected). The fix is a two-line guard with a failing-then-passing test, so no re-review; the merge is pinned to `<sha-b>` after validation passes there.

## Boundaries

- A reviewer is read-only: no edits, commits, pushes, credential handling, or external mutation. Restrict tools mechanically where possible.
- A review result is evidence, never permission to merge or activate.
- When the level's reviewer is unavailable, do not merge and do not substitute a weaker one; report the blocker or leave the change open.
- Reserved changes need a named person's yes after review; no automated score lowers them.
- Loosening review levels, reviewers, exemptions, or merge rules is itself a reserved change.
- Fixing a finding does not manufacture reviewer approval; keep the original verdict and the controller's disposition distinct.

## Outputs

A review record attached to the change: signals and score, level and reason for any raise, requested and observed reviewer model, reviewed head, verdict, finding counts by disposition, second-pass result when required, re-review decision, and the merged head. Keep a log across changes so levels and signals can be tuned from outcomes.

## Adaptation

Tune weights and thresholds to your failure history; start strict and loosen only with logged evidence. Choose reviewer models by level within cost limits, and never let a fallback pass as the requested reviewer. Documentation-only changes may skip the engine pass. For a solo prototype with no live effect, a self-check suffices; the design pays off where agents write most changes or instruction errors are costly.

## Verification

- **Scoring:** a typo fix scores exempt; a delegated untested live change scores deep.
- **Raise only:** a controller attempt to lower a scored level is refused.
- **Wrong head:** a review reporting a different head is discarded and rerun.
- **Wrong model:** a run whose observed model differs from the request does not satisfy the gate.
- **Empty second pass:** an engine pass returning plan text or an error blocks merge at deep.
- **Triage:** an unconfirmed blocking finding is checked once, then held if unresolved.
- **Delta:** a wording fix after review merges without re-review; a redesigned fix gets one.
- **Pinned merge:** a push after review makes the pinned merge fail.
- **Revert:** a breaking merge is reverted before diagnosis.
