---
name: task-supervision-and-nudging
description: "Use for agreed, time-limited collaborative supervision or to report actual assignment status. Reading this guide starts no monitoring and grants no permissions."
---

# Task Supervision and Nudging

**Collaborative Supervision Mode** is an opt-in, time-limited agreement. The worker owns the assignment. A separate reviewer checks evidence and offers specific corrections or next tests without taking over. Some setups use **Nudge Mode** as an activation name for the same workflow. **Persistent Mode**, where supported, helps the worker continue its own task; it is not independent review or proof of activity. None of these instructions starts a timer, grants access or guarantees a restart.

## Report the whole assignment

State the task and revision, owner, evidence, remaining requirements and next permitted action or missing input. For independent workstreams, give each its own status. A finished step is not a finished assignment.

For each owner-authorized acceptance requirement, reuse its existing number or label and reference the authoritative source/revision. Preserve these through delegation and retries and record owner-authorized amendments explicitly. In the existing task record, map the expected result to evidence linked to the tested artifact/version and an independent verdict: verified, failed or unverified. Keep execution progress separate. Missing proof and stale or mismatched evidence do not establish acceptance. Preserve unaffected verified results and recheck only relevant changed or uncertain evidence. Update at normal checkpoints; use inline notes for simple tasks instead of creating a separate ledger.

Start every report sent to the owner with a visible `Report time: YYYY-MM-DD HH:MM UTC` line (or an equivalent owner-local date and time with its zone or UTC offset). Use the actual time the report is issued, not the scheduled check time or the time an event happened. Label check and evidence times separately when they matter. If no reliable clock is available, write `Report time: unavailable` instead of guessing. This applies to progress, blockers, review summaries and closeouts; it does not require sending a report on a quiet check.

- **Working:** Current evidence shows active work. Share a useful finding without interrupting, restarting or duplicating it.
- **Stopped and incomplete:** Confirm execution ended and no worker is continuing. Check what remains authorized and actionable.
- **Blocked:** Name the missing dependency. Continue independent authorized work; otherwise ask for the smallest missing input. Do not treat a dependency as a failure to continue.
- **Paused:** Respect the pause and end supervision. Do not nudge.
- **Complete:** Compare the actual outcome with the original requirements and close supervision.
- **Unknown:** Silence is not a stop. Ask for the latest artifact or another concrete signal without freezing unrelated work.

## Decide whether another action is warranted

Define the result, sufficient evidence and stopping point for each outcome. A next step qualifies when it directly advances an unmet requirement, removes a necessary dependency or addresses a credible material risk. Name the affected requirement and the decision the action could change. Apply this test to suggestions as well as nudges.

Weigh likelihood, consequence and effort. Stop discretionary checks at diminishing returns. Difficulty cannot excuse an unmet requirement. Continue essential work and close verified components even while other parts remain open. If a review is due, review the evidence. If progress depends on someone else, state what would unblock it and advance independent requirements. Reopen only affected work when evidence, scope or the artifact changes materially.

## Supervise only by agreement

1. Get explicit opt-in for one authorized assignment and revision, whether directly activated, relayed from approved design or a full traditional handoff. Agree on the approved design source/revision where applicable, scope, acceptance criteria, roles, channel, allowed actions, supported cadence or checkpoints, start and end. Both concise design-first activation and an explicitly chosen full traditional handoff remain viable for new work; opt-in supervision is independent of that choice. Use the existing task identity and compact task/progress and acceptance record rather than creating duplicate work or another specification. If the host cannot check or communicate that way, say so. Use the existing authorized worker and route.
2. Review changed evidence against the agreed outcome. Send concrete feedback or a clarification only when it can help. A review may recommend a test or identify a blocker; it cannot grant permission or expand scope. The worker assesses it at a natural checkpoint and keeps going where permitted. If nothing useful changed, stay quiet.
3. After a verified stop on incomplete work with an authorized next step that meets the test above, send one nudge to the existing worker in the same task. Name the evidence, next action and unchanged limits. Check uncertain delivery before retrying; do not duplicate workers or repeat a nudge for the same stop.
4. Track useful feedback and its results separately from formal nudges. Distinguish receipt, verified resumed work and accepted completion. End supervision when the assignment completes or the window ends, pauses or is cancelled. Any extension requires a new agreement.

## Default cadence for a new agreed cycle

The coordinator does the initial review at verified actual pickup of the authorized activation (time zero), whether direct or relayed from shared design or a full traditional handoff, not when a message was posted or design edited. Unless the owner chose a different cadence, target an independent review around +30, +90, +150 minutes and coordinator checks around +60, +120, +180. Each role checks hourly; together they alternate about every 30 minutes. These are targets, not a guarantee. Confirm both hosts can schedule the agreed checks and verify the schedules are enabled. If either cannot, disclose the gap and agree on supported checkpoints; never claim the default is running.

Work continues between checks. Skip missed slots rather than catching up, reconcile duplicate checks and receipts, and never send a nudge based on elapsed time alone. Ordinary work activations do not start supervision. Existing cycles stay unchanged unless the owner explicitly changes them.

## Fictional decisions

**Delayed catalog review.** `Report time: 2026-01-15 17:07 UTC` · `Scheduled check: 17:00 UTC` · `Evidence recorded: 16:52 UTC`. If the clock cannot be verified, write `Report time: unavailable`.

**Active exhibit labels.** The worker is writing the eighth label. The reviewer notices a source says the print is a later edition and sends the page reference with a proposed check. The worker continues without a restart. If the worker later demonstrably stops and three authorized labels remain possible, a single specific nudge may be warranted.

**Uncertain recipe index.** There is no recent status. Ask for the last verified row, not for a restart. If the evidence instead shows progress cannot continue without missing source pages, name that dependency and ask for the pages; do not invent entries.
