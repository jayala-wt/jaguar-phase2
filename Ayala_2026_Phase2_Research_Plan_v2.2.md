# Phase 2 research plan: auditing the daily driver (v2.2)

**Working title:** Does an AI operating environment actually finish the work it captures?
A work-loop audit of Jaguar.
**Author:** John Ayala, Wanatux LLC
**Status:** v2.2, 2026-12-18. Supersedes v2.1 (registered 2026-12-11, sha256 `4e36b2bc…14a43`),
which stays published unchanged. The study learns as it runs: each change is a new version with a
dated changelog, and each weekly figure is reported under the version in force that week.

### Changes in v2.2 (2026-12-18)
- **Measure 2:** supervisor alert and report issues are signals, not captured work, and are left
  out of completions. In week 1 they were 31 of 32 "no evidence" closures (verified share 0.22
  under v2.1, 0.90 under v2.2). The v2.1 figure is still reported for continuity.
- **Measure 6:** the operator queue is now measured from the todo bridge's log (each todo filed
  for the operator and when it is resolved), not only the size of the `needs-human` label.
- **Attribution:** completions unblocked by an operator session (rebase, conflict fix) are flagged
  as assisted, not counted as unassisted supervisor completions.
- **Section 5:** Finding 2 (the operator signal nobody read) and interventions 5 to 7.
- **Section 6:** procedure step 2 now versions changes instead of freezing the measures.

## 1. Background

Phase 1 (OSF `bvy3q`, concluded) studied a memory protocol. Its closing observation was
that agents kept working through the lab's environment (tools, notes, git, approval
gates) even after the sophisticated memory search fell out of use.

That environment is **Jaguar**: an operating environment built on stock Ubuntu. It is not
an OS of its own: the kernel, drivers and packages are Ubuntu's. Jaguar is the layer on
top: tools, a notes database, version history, scheduled automation, a supervisor that
turns objectives into tasks, code changes and reviews, and approval rules that keep a
person in charge. The name comes from what it is meant to do: observe. Claude is the
reasoning model. Gemini and local models are tools for specific jobs.

Phase 2 asks whether this daily driver actually delivers what it claims.

## 2. Hypothesis

**H1.** Work captured in Jaguar (Gitea objectives and tasks) is completed by the models
with **verified** outcomes, at a cost and speed that beat doing the same work by hand.

**H2.** The environment's guards (CI on the base branch, approval gates, alerts to the
operator) are what keep that loop honest. Without them, the loop fails quietly: it looks
alive while nothing moves.

What would count against H1: fewer than half of closed tasks have verifiable evidence of
completion, or the cost per verified task exceeds **$1.50** (model spend, including rework; November 2026
ran about $0.37 per closed issue, verified or not).

## 3. Source of truth

- **Gitea milestones and issues** (`wanatux/wanatux-orchestrator`) are the single record
  of work. Code changes live in `wanatux/homelab-scripts`.
- Lab and code todos get a matching Gitea issue. Personal todos stay as todos and are
  out of scope.
- **Provenance:** every issue carries a `source/*` label, set automatically by the code path
  that creates it: `source/session` (an agent session through the MCP tools),
  `source/planner` (the supervisor splitting an objective into tasks), `source/supervisor`
  (its own reports). An issue created after 2026-12-11 with no source label came from the
  Gitea web UI, i.e. the operator (`source/human`). Older issues were backfilled from
  explicit markers only; the rest are `source/unknown`.
- **Verified-closure rule** (from the earlier "done means" milestone work, #352): an issue
  counts as done only with evidence. That means a merged commit or PR, a passing test, or
  a recorded verification note. Closed without evidence = unverified. Closed but not
  actually done = false closure.

## 4. Measures, weekly

1. **Intake:** issues opened.
2. **Verified closures:** closed with evidence. Supervisor alert and report issues ("CI is red",
   reports) are not captured work and are left out (v2.2). Unverified and false closures are found by
   sampling closed issues against the code.
3. **Time to verified close:** median and 90th percentile.
4. **Stuck work:** tasks waiting on a parked head, failed plans, items older than 60 days.
5. **Who started it and who closed it:** intake and verified closures split by source
   (human, session, planner, supervisor), and closures by models vs the operator.
6. **Operator queue:** size of `needs-human` and how fast it drains: time from a todo being filed
   for the operator to the item being resolved (v2.2, from the todo bridge's log).
7. **Cost:** model spend per verified closure, including rework (repairs and repeat reviews).
8. **Silent-failure time:** how long a broken loop runs before the operator is told.

## 5. Baseline ("before"), measured 2026-12-11

| Measure | Value |
|---|---|
| Orchestrator issues | 710 total: 489 closed, 221 open; 27 milestones (16 open) |
| Time to close | median 8 days, 90% within 41 days |
| Stale | 54 open issues older than 60 days |
| Closed without a "done" label | 381 of 489, so evidence is unproven for most closures |
| December closures | 0 (last close 2026-11-28) |
| Provenance (backfill) | 406 planner, 71 session, 34 supervisor, 213 unknown (older, no marker) |

**Finding 1, a silent stall.** Main-branch CI went red on 2026-11-27 because of one archived
one-off script that tripped two code-quality tests. Every supervisor PR then failed its
tests, was repaired twice and parked for a human. 28 task chains stopped. The supervisor
kept running every 10 minutes and reported success. About $31 of model spend (39 builds,
71 repairs, 34 reviews) went to work that could never pass. The operator was not told for
two weeks.

Fixes applied the same day are the first intervention:
1. A red base now holds builds and repairs, and pages the operator once.
2. One repair per PR instead of two.
3. A daily Telegram summary of the operator queue.
4. A triage that dropped 21 stale objectives and kept 6, with 2 built by hand.

**Finding 2, the operator signal nobody read (week 1, found 2026-12-18).** Intervention 3 sent its
line every day ("19 tasks need you"), but the queue did not drain: it stayed at 19-20 from 12-14 to
12-18, and the supervisor dispatched nothing on 12-14, 12-15 and 12-17. Six PRs waited on the
operator for a week; two were green and needed only a merge. Five of the six had failed CI only
because the base was red when they ran (Finding 1) and passed after a rebase. The operator never saw
the line: a count with no items, sent at night, on a channel he does not work from. Like Finding 1,
this supports H2: a guard has to reach the operator where he works, not just exist.

Second intervention, 2026-12-18:
5. The operator queue goes into the operator's todo list: one todo per item with the action in the
   title (merge, decide, rewrite or drop), skipping work the supervisor is still doing, closing
   itself when the tracker resolves the item, and a "take a look" todo for each merged change.
6. Each registered week and each two-week sample files a todo for the operator.
7. Alert issues are separated from work in the weekly measures (measure 2).

## 6. Procedure

1. Register this plan, with the measures, the cost ceiling and the sampling method for
   false closures, on a new OSF project. Link it from the Phase 1 project.
2. Run four weeks under the new guards. Measure weekly from Gitea, the supervisor ledger
   and the spend ledger. Changes to the measures are made as a new
   version with a dated changelog; earlier versions stay published.
3. Every two weeks, sample 20 closed issues at random (fixed seed recorded per period) and
   check each against the code, blind to who closed it where possible.
4. Report before/after, whatever the result.
5. Later, **replication:** package Jaguar as an install for a fresh Ubuntu machine (host
   setup script + Docker compose for the services, #1507), so others can run the same
   loop.

## 7. Threats to validity

- **One operator, one environment** (n=1), as in Phase 1.
- **Builder bias:** the operator built Jaguar. Mitigations: registration first, sampling
  rules fixed in advance, evidence checked against code rather than labels.
- **Changing system:** Jaguar keeps evolving during the study. Every change is a commit,
  so changes are dated and attributable.

## 8. Data and privacy

Only lab and Wanatux material. No client names, no personal or financial data, no
outside parties' material. Public release: aggregate measures, the method and sanitized
examples. Raw issue text stays in the lab.
