# Attention-Led Goal Compass

## Purpose

Keep a stated goal hierarchy and an observed record of attention side by side, so an owner can see on one page whether effort is going where they said it should.
The capability has three parts: a small goal store written by hand, a quest store inferred bottom-up from real work evidence, and a read-only Compass view that joins them by exact name.
It is a reflection and steering aid for one owner and the agents that read it, not a planner, a task tracker, or a productivity score.

### Why two directions instead of one

A top-down plan says what matters but drifts silently: goals stay listed long after effort moved elsewhere.
An activity log says where time went but has no notion of why.
Joining them exposes the useful gaps: a goal with no recent attention, and attention that serves no stated goal.
Inferring attention from evidence, rather than asking the owner what they focused on, keeps the mirror honest.

### The hierarchy

Borrow the levels of David Allen's GTD Horizons of Focus, from most durable to smallest:

- **Purpose:** why any of it matters, plus core values.
- **Vision:** what things look like when they work, years out.
- **Areas:** ongoing responsibilities that never finish.
- **Goals:** finite outcomes the owner wants help moving, each with a next step; **bets** are goals held as a cheap portfolio.
- **Projects and actions:** finishable outcomes and their smallest steps, kept in the existing issue tracker, never copied.

Every fact lives in exactly one place.
Quests are not a horizon; they are the mirror that shows which horizons attention actually served.

## Inputs

- A goal file (or a few) under `<goal-dir>`, edited by hand, with one named bullet per area, goal and bet.
- Work evidence with dates: interactive agent sessions, merged pull requests, or at work, tickets and calendar blocks.
- A labelling step, human or agent, that maps each evidence item to one quest slug or to `none`.
- A quest store under `<state-dir>`, written only through one small tool.
- A `<hub-dir>` where rendered JSON for the dashboard lands.
- The owner's timezone, because days are the scoring unit.

## Flow

### Minimum build

1. **Goal store.** Keep areas, goals and bets as named bullets, such as `- **Ship the onboarding revamp.** Summary. Next: draft the checklist.` under a fixed heading.
2. **Compass export.** A read-only parser projects the goal files into `compass.json` with `schema_version`, `purpose`, `vision`, `areas`, `goals` and `bets`.
   A missing section becomes an empty list and parsing never fails, so a half-edited file still renders.
3. **Quest store.** Each quest has a slug, name, kind (main or side), the exact name of the goal or area it serves, a one-line done-when, linked issue URLs, a status and dated activity entries with weight 1 to 3 and cited evidence.
4. **Inference.** List evidence items for a window, label each one, then recompute derived activity from the labels (see below).
5. **Render.** Compute scores, update statuses, and write a readable quest page plus `quests.json` (open quests, history, per-goal totals, daily timeline) to `<hub-dir>`.
6. **Compass view.** One page shows purpose and vision, then a card per area, goal and bet listing its supporting quests and their combined score, a "no goal" bucket, and a score-over-time graph.

### Scoring

Each activity day adds its weight, and each day's contribution halves every `half_life_days` (default 4) since that day.
The highest scores are the current focus; a goal's total is the sum of its open quests' scores.
A completed or abandoned quest scores 0 from its closing day, so it stops inflating its goal and its timeline line ends.

### Lifecycle and episodes

- A new quest starts `proposed` and becomes `active` automatically on its third distinct activity day, unless the owner vetoes it.
- Below a score floor (default 0.25) it becomes `dormant`, unless pinned; a quest the owner created by hand gets a grace of two half-lives first.
- A dormant quest revives when it has activity dated after it went dormant and its score is back at the floor, and returns to its previous status.
  The labeller assigns sessions only to open quests or ones dormant within a revive window (default 14 days); after that, a returning theme starts a new episode.
- `completed` and `abandoned` change only by an explicit owner action; agents may propose completion, never apply it.
- Episode slugs are `<theme>-<yyyy>-<mm>`, with `-2` appended on collision.
  The goal is the ongoing thread; a quest is one push toward it with a start, a peak and an end.

### Reproducible weights

Weights come from counted evidence, not judgement.
For each quest and day, sum the real user turns from labelled sessions: 1 to 5 turns is weight 1, 6 to 20 is 2, more is 3.
Add 1, capped at 3, when a merged pull request that day belongs to the quest.
Count only turns a human typed, never total messages; tool output, injected notices, retries and summaries inflate counts.
Skip scheduled and automated sessions and those with fewer than 3 human turns, and exclude bot or maintenance pull requests.
Recompute every day in the window from labels and mark those entries as derived, so reruns are idempotent and a relabel moves the activity.
A hand-logged entry always wins: recompute never overwrites or deletes it, and may only raise its weight.
Report the share of labelled turns marked `none`; a high share means real focus that no quest captures.
When it is above about 25 percent, read those sessions and, if no recently proposed quest covers them, propose one new quest; the labeller never relabels a session on its own.
A nightly self-improvement loop is a natural home for this step; see [Nightly Agent Dream Cycle](../automations/nightly-agent-dream-cycle.md).

### Worked synthetic example

The goal file lists a goal named `Ship the onboarding revamp`.
On 2027-03-01 the owner has a 4-turn session about onboarding copy; the labeller creates `onboarding-revamp-2027-03` with that exact goal name, and the day gets weight 1.
On 2027-03-02 a 25-turn session gives weight 3; on 2027-03-04 a 9-turn session plus a merged pull request gives weight 2 + 1 = 3, capped at 3.
The quest turns `active` on 2027-03-04, its third activity day.
With a half-life of 4 days, its score is about 5.7 that day, 2.9 on 03-08 and 1.4 on 03-12.
With no further activity it falls below 0.25 and goes `dormant` on 03-23.
The Compass card for the goal shows the quest and its score while it lasts; a second goal with no quest shows an empty card and a total of 0, which is the gap worth discussing.
If the owner renames the goal to `Ship onboarding v2` without updating the quest, the quest moves to the "no goal" bucket, which the check below catches.

## Boundaries

- The goal store is the owner's; inference reads it but never writes it, and quests are never created from what the owner says they focus on.
- The Compass export is a projection: read-only, no copies of goal text into the quest store, consumers ignore unknown keys and tolerate missing ones.
- Refuse to write when any evidence source is unreadable; a partial count would silently erase real activity.
- Quests point attention; they never widen an agent's or job's authority, and more autonomy on a quest needs its own explicit grant.
- Consumers boost, never filter: give quest-relevant items about 70 percent of the weight, keep about 30 percent for general or novel items, and never drop a strong item because it serves no quest.
- Closed quests never reopen on new activity; the activity is recorded and a new episode is the normal path.
- Activity evidence is personal data, so store titles and counts, not transcripts, and keep the store local to the owner.

## Outputs

- `compass.json` and `quests.json` in `<hub-dir>`, each with a `schema_version`.
- A rendered quest page: active quests by score, then history with closing dates.
- A one-page Compass view with goal cards, supporting quests, combined scores, the "no goal" bucket and a timeline.
- After each inference run: quests created, days changed, statuses moved, the `none` share, and any goal with zero attention.

## Adaptation

### At work

- **Start manual.** Keep a weekly log of one line per quest and day with a weight for two to four weeks before automating anything; automate only if the log proves useful.
- **Change the evidence source.** Replace agent sessions with tickets touched, pull requests merged and focused calendar blocks; keep the same weight bands and the same rule of counting only human actions.
- **Individual first.** A team version needs consent, a shared goal file owned by the team lead, and quests per person visible only to that person unless they choose to share.
- **Privacy.** Activity data reveals working patterns; keep it on the owner's machine or an access-controlled store, and never send raw evidence to a third party without approval.
- **Not a performance metric.** Scores measure where attention went, not output or value.
  Using them in reviews will make people label for appearance and destroy the signal.

### When it is not worth it

Skip it if the owner has one clear priority, if goals change weekly, or if no dated evidence exists without manual entry.
A plain weekly review covers most of the value for a small scope.
The inference pipeline earns its cost only when the owner works across many threads and agents or briefings benefit from a machine-readable focus signal.

### Failure modes the design guards against

- Never-ending quests would flatten the timeline into one line; episodes prevent it.
- Counting total messages would reward tool-heavy sessions; count human turns only.
- A recompute over a partial read would silently erase real activity; refuse to write instead.
- A quest the owner names could go dormant before its first activity; the grace period prevents it.
- Closed quests that kept a score would inflate goal totals; closed means score 0.

## Verification

Use synthetic goal files and a fixture evidence set:

- **Score math:** feed the worked example. Expected: weights 1, 3, 3; status `active` on day three; scores match the half-life formula to two decimals.
- **Idempotence:** run inference twice. Expected: identical quest store; relabelling one session moves only its day.
- **Hand log wins:** hand-log a day, then recompute with a lower derived weight. Expected: the hand entry is unchanged.
- **Unreadable source:** make one evidence source unreadable. Expected: no write and a clear error.
- **Turn counting:** include tool messages and injected notices. Expected: they do not change the weight.
- **Tolerant export:** delete the bets section. Expected: `bets` is an empty list and the page still renders.
- **Exact join:** rename a goal without updating its quest. Expected: the quest appears under "no goal" and the run report names it.
- **Closed quest:** complete a quest. Expected: score 0 from that day, goal total drops, timeline line ends.
- **Boost not filter:** rank a strong off-quest item in a consumer. Expected: it still appears.

Passing these checks shows the mechanics hold, not that the goals are the right ones.
