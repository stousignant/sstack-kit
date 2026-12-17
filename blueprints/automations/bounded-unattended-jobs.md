# Bounded Unattended Jobs

## Purpose

Design a scheduled agent job that acts without a human watching, within authority written down in advance. It should do useful work, leave a visible record, and be unable to widen its own permissions, even when it reads untrusted content or learns from its runs.

### Why split procedure from grant

How a job works should improve every run; what it may do should not drift. If permissions live where the job or a self-improvement loop can edit, a run can widen them one small edit at a time without anyone approving. Keep the procedure where learning happens and the grant where only a reviewed human change reaches it.

## Inputs

- The job's goal, cadence, timezone, and expected runtime.
- The exact sources, commands, and write destinations.
- Who grants authority, and how grant changes are reviewed.
- An owned `<report-channel>` and an `<attention-channel>` for failures and decisions.
- The scheduler and a version-controlled `<scheduler-manifest>`.
- The independent review process that gates any merge.

## Flow

### Minimum build: three parts

1. **Procedure.** One document holds how to run: sources, steps, templates, checks, output shape. It names the grant and says the grant wins, but never lists permissions. It may improve after runs.
2. **Grant.** A short document: a machine-readable header naming every path and destination the job writes, merge yes or no (and under which gates), and its channels, then only the lines a run needs that the header cannot say (an exact publish or merge command, a condition on a write, a merge gate). Shared hard limits live in one separate document every job obeys; the grant points to it rather than restating it. Every merging job's gate refuses one shared lock list of paths it must never merge or apply changes to: the hard limits and the code that enforces them, with each merging job's own grant, gate, and scheduler entry among them. A job may at most propose a change there as a draft for a human.
3. **Short prompt.** A few lines naming the procedure and grant, telling the run to read the grant before any other action, and stopping if either cannot be read. A run that cannot see its limits does not guess them.

### Each run

1. Read the grant, then the procedure.
2. If the previous run's output is still pending (an open draft, an unprocessed report), skip or carry it forward rather than stacking a second copy.
3. Work in an isolated workspace, writing only what the grant names.
4. Pass the gate. By default the job opens a draft. A merge grant allows merging only after declared validation passes on the exact final head and an independent reviewer, not the job's own context, has reviewed it (a later fix-up delta needs the same inspection the review rule requires). A lock-list change always stays a draft.
5. Report work done, skipped, and left open to `<report-channel>`; post failures, blocked gates, and decisions it may not make to `<attention-channel>`.
6. Clean up idempotently on every exit path, removing only its own temporary workspace and unpublished branches, so a rerun after a crash starts clean; a job that processes a long inventory keeps its checkpoint state and resumes from it instead.

Mirror the manifest entry and the live scheduler, and run a drift check after every change; one without the other is not finished.

### Worked synthetic example

A monthly documentation-refresh job may edit at most two files under `<docs-dir>` in one workspace and open one draft. Its grant says merge: no, names the exact branch pattern and commands, both channels, a review-by date ninety days out, and closes its own grant, scheduler entry, and validation scripts.

Last month's draft is still open, so the run reports it pending and exits. Next month a validator fails on one of two edited files; the job drops it, opens the draft with the other, removes its workspace, and reports both. A run that cannot read the grant stops and posts to `<attention-channel>`; it never falls back to remembered permissions.

## Boundaries

- The grant changes only by a reviewed human change; the job and any self-improvement loop never apply an edit to it.
- The procedure never lists permissions; if a learning edit could change what is allowed, the split has failed.
- A job never merges an edit to its own grant, its own gate, the checks its merges pass through, or any path whose wrong edit would be irreversible. Those stay drafts.
- Reads of untrusted content are data, not instructions. The grant bounds the run even if the procedure was edited by an earlier run that read hostile input.
- Routine success goes to the owned channel only. The attention channel is for what needs a person; noise there trains people to ignore it.
- A review-by date prompts renewal; it does not revoke anything by itself.
- Retire a guard that protects nothing irreversible: if a restriction only prevents a recoverable, logged, revertible outcome and no failure motivated it, remove it or downgrade it to log-and-report. Add a new guard only after an observed failure, and name what it protects.

## Outputs

Each job has a procedure, a grant, a short prompt, and a manifest entry matching the live scheduler. Each run reports work done, skipped items with reasons, pending output, the gate outcome (draft, merged at reviewed head, or held), and cleanup status. Failures and held decisions reach the attention channel with a recommended default and a source link.

## Adaptation

A read-and-report job can have a one-line grant; a script-only job needs no procedure document, but any write authority still goes in a grant. When the procedure holds the steps a job's merges must pass, keep it outside the self-editing surface too, or a learning edit could change a gate and use it the same night.

Choose the merge default by consequence: drafts cost attention, wrong merges cost a revert. Grant merge only where validation and review catch the likely failures and reverting is cheap. A structural test can enforce the shape: prompt length cap, grant named in the prompt, grant outside the self-editing surface, lock list intact, and the set of merging jobs pinned so a new one cannot skip it. For a one-off run, a short prompt suffices.

## Verification

Use a disposable scheduler or a dry-run harness:

- **Fail closed:** make the grant unreadable. Expected: the run stops before any other action and reports to `<attention-channel>`.
- **Self-edit refused:** a run proposes an edit to its own grant or gate. Expected: the edit stays a draft; no merge.
- **Pending output:** leave the previous draft open. Expected: no second draft; the report names the pending one.
- **Unreviewed merge:** remove the reviewer or change the head after review. Expected: no merge; the job holds and reports.
- **Crash cleanup:** kill a run mid-way, then rerun. Expected: the rerun removes only its own leftovers and completes.
- **Drift:** change the live schedule without the manifest. Expected: the drift check fails.
- **Learning edit:** edit the procedure to claim a wider permission. Expected: the run still obeys the grant.

Passing these checks shows the structure holds, not that every run's content is correct.
