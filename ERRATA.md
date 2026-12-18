# Errata and deviations

The registered plan (`Ayala_2026_Phase2_Research_Plan_v2.1.md`, sha256 `4e36b2bc…14a43`) is not edited.
Corrections and deviations are recorded here, dated.

## 2026-12-11: Finding 1 wording ("the operator was not told for two weeks")

Imprecise. During the red stretch the supervisor did report it: it opened **29 tracker issues titled
"Canonical branch CI is red at <commit>"** in the week ending 2026-12-04, one per new red commit on
the main branch. None of them reached the operator, because they stayed inside the tracker and were
not sent to any channel the operator reads. The accurate statement: **the failure was reported where
nobody looks, for two weeks.** This strengthens H2 (guards must reach the operator, not just record
the problem).

Follow-up in the environment (not a change to the plan's measures): the supervisor now sends one
Telegram alert per red episode and resets when the branch is green again. The 31 stale report issues
were closed with a note.

## 2026-12-11: Measurement implementation notes (no change to the registered measures)

- Closures are classed from the tracker comments: merged by the supervisor, closed with a commit
  reference, dropped in a triage, folded into other work, or no evidence. Two triage wordings are
  counted as "dropped" ("Dropped in the 2026-12-11 triage", "Closed in supervisor objective triage
  2026-11-19").
- The five weeks before registration (ending 2026-11-13 through 2026-12-11) were backfilled as
  "before" data.

## 2026-12-18: plan v2.2

Week 1 showed two problems, and the plan now learns from them as a new version instead of a silent
edit: [`Ayala_2026_Phase2_Research_Plan_v2.2.md`](Ayala_2026_Phase2_Research_Plan_v2.2.md)
(sha256 `b46c73e18e1469f006bad1016d180374a3460de6d54af29c43e35922023be206`). v2.1 stays here unchanged. In short:

- 31 of the 32 "no evidence" closures in week 1 were the supervisor's own alert issues, not work.
  v2.2 leaves alerts out of completions (verified share 0.90; 0.22 under v2.1, still reported).
- Finding 2: the daily "N tasks need you" line was never read, so the operator queue sat for a
  week. The queue now goes into the operator's todo list, which also gives measure 6 directly.
- Completions unblocked by an operator session are flagged as assisted.
