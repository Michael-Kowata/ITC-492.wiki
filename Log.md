# Weekly Log

One entry per semester week. Pending entries are placeholders, not reports of
completed work. Record actual progress and evidence without backdating work.

## Week 1: 2026-08-24 to 2026-08-30

Retrospective recorded September 27 from the project owner's account. The
owner described weeks 1-2 together; no finer daily breakdown is asserted.

- Work: researched a suitable class project problem and established baseline
  development setup, including GitHub and VS Code.
- Evidence/review: project owner supplied this account on September 27.
  No contemporaneous commits, command results, or research citations were supplied.
  GitHub records this repository's creation as September 14 (America/Los_Angeles),
  so early GitHub setup is not a claim that this repository existed in this week.
- Tracking: [weekly issue #21](https://github.com/Michael-Kowata/ITC-492/issues/21).
- Blockers/schedule: no specific blockers were reported for this period;
  milestone dates are planning targets, not completion evidence.
- Next steps at the time: continue narrowing scope and establishing project structure.

## Week 2: 2026-08-31 to 2026-09-06

Retrospective recorded September 27 from the project owner's account. The
owner described weeks 1-2 together; no finer daily breakdown is asserted.

- Work: researched a suitable class project problem and established baseline
  development setup, including GitHub and VS Code.
- Evidence/review: project owner supplied this account on September 27.
  No contemporaneous commits, command results, or research citations were supplied.
  GitHub records this repository's creation as September 14 (America/Los_Angeles),
  so early GitHub setup is not a claim that this repository existed in this week.
- Tracking: [weekly issue #22](https://github.com/Michael-Kowata/ITC-492/issues/22).
- Blockers/schedule: no specific blockers were reported for this period;
  milestone dates are planning targets, not completion evidence.
- Next steps at the time: continue narrowing scope and establishing project structure.

## Week 3: 2026-09-07 to 2026-09-13

- Retrospective confirmed by the project owner November 15, 2026: no project
  work was logged for this period. No completed activities or verification
  results are claimed, and no implementation commit is attributed to this week.
- Tracking: [weekly issue #23](https://github.com/Michael-Kowata/ITC-492/issues/23).
- Checks/evidence: owner confirmation reviewed for this entry; no tests or
  contemporaneous work records were supplied.
- Blockers/schedule: no period-specific blockers or schedule changes reported.
  The later December 7 delivery baseline does not change this reporting period.
- Next steps at the time: not recorded. Current follow-up is M2 closeout;
  subsequent work stays in its actual reporting period.

## Week 4: 2026-09-14 to 2026-09-20

- Work completed: repository deliverable scaffold (`b364de9`), roster automation
  scope (`fea8fc1`), and obsolete README cleanup (`5e87f4d`). Prepared M1 proposal,
  requirements, and detailed T01-T03 issue drafts; renamed the application folder.
- Checks and evidence: documentation links and whitespace checked for the earlier
  commits; current M1 checks are recorded in AGENT-LOG.md.
- Blockers and schedule changes: GitHub authentication unavailable; remote issue
  creation and wiki publication pending. Original M1 deadline passed; revised
  schedule needs agreement. No earlier-week work is inferred from these changes.
- Next steps: review M1 scope, confirm a synthetic input layout, restore GitHub
  tracking, and run M2 OCR and Google integration experiments.

### Wiki Migration Follow-up

GitHub authentication is now configured and the owner initialized the Wiki.
Migrated Home, Log, Design, Results, Reading, and Appendix from the application
repository to this Wiki. Earlier authentication blockers above describe the
state at the time of that work. Remote issue and milestone setup remains pending.

## Week 5: 2026-09-21 to 2026-09-27

- Work completed and issue/commit links: pending
- Checks and evidence: pending
- Blockers and schedule changes: pending
- Next steps: pending

## Week 6: 2026-09-28 to 2026-10-04

- Work completed and issue/commit links: pending
- Checks and evidence: pending
- Blockers and schedule changes: pending
- Next steps: pending

## Week 7: 2026-10-05 to 2026-10-11

- Work completed and issue/commit links: pending
- Checks and evidence: pending
- Blockers and schedule changes: pending
- Next steps: pending

## Week 8: 2026-10-12 to 2026-10-18

- Work completed and issue/commit links: pending
- Checks and evidence: pending
- Blockers and schedule changes: pending
- Next steps: pending

## Week 9: 2026-10-19 to 2026-10-25

- Work completed and issue/commit links: pending
- Checks and evidence: pending
- Blockers and schedule changes: pending
- Next steps: pending

## Week 10: 2026-10-26 to 2026-11-01

- Work completed and issue/commit links: pending
- Checks and evidence: pending
- Blockers and schedule changes: pending
- Next steps: pending

## Week 11: 2026-11-02 to 2026-11-08

- November 8 checkpoint: sidebar upload and Cloud Vision OCR are implemented;
  the owner reported successful testing and supplied raw output.
- Evidence: [checkpoint 0476263](https://github.com/Michael-Kowata/ITC-492/commit/0476263),
  [OCR comparison](https://github.com/Michael-Kowata/ITC-492/tree/0476263/sandbox/google-cloud-vision/observations).
  Related issues: #8, #9, #10, #11; weekly report #31. This records the checkpoint,
  not a claim that all implementation occurred within this reporting week.
- Checks: 18/19 exact display-row matches in owner-supplied output; split IP
  suffix requires review. 88 mocked assertions passed using injected V8 source.
  Native Node/CI and PDF compilation unavailable; run timing not recorded.
- Schedule: M2 remains open past November 4; initial M3 extraction overlaps it.
  No deadline changes approved here; final target remains December 7.
- Next: editable roster review, remaining Google integration trials, CI and
  independent-copy checks. No Form generation or automatic attendance correction yet.

## Week 12: 2026-11-09 to 2026-11-15

- November 15 follow-up: owner confirmed successful cleanup, A/B isolation, and
  no review-state carryover after cancellation/completion. Deployment clarified
  to one staff-operated control spreadsheet with one active operator. Updated
  Wiki Home/Design/Results; #8/#10 tracking still needs deployment reconciliation.
  No production session-output or concurrent-user guarantees claimed.

- November 15 closeout review: owner confirmed two-student trial copies, names,
  folder placement, responses isolated at 1/0 then 1/1, and latest template
  checks all PASS. Signed-out and external personal-account submissions passed
  under the organization's template settings. Earlier snapshot failure cause
  is unknown. Related issues: #8, #9, #10.
- Remaining: cleanup and independent-copy authorization/state checks, CI run,
  historical log evidence and finishing commits. No milestone closure or date
  changes claimed; final target remains December 7.

- Interim entry, November 9; this is not a completed-week report.
- Work: reconciled naming policy, owner-tested review/batch status, and paper;
  archived accumulated implementation in [cfdd35d](https://github.com/Michael-Kowata/ITC-492/commit/cfdd35d)
  and status corrections in [f581525](https://github.com/Michael-Kowata/ITC-492/commit/f581525).
  Not all archived implementation is claimed to have occurred this week.
- Checks: 167 mocked assertions and whitespace checks passed; no native Node/CI
  or PDF build. Latest overlap-skipping live check pending. Issues #11/#12/#14/#32.
- Schedule: no due dates changed; M2 remains overdue, M3 incomplete, final December 7.
- Next: remaining acceptance checks and Form-copy implementation with agreed naming.

## Week 13: 2026-11-16 to 2026-11-22

- Work completed and issue/commit links: pending
- Checks and evidence: pending
- Blockers and schedule changes: pending
- Next steps: pending

## Week 14: 2026-11-23 to 2026-11-29

- Work completed and issue/commit links: pending
- Checks and evidence: pending
- Blockers and schedule changes: pending
- Next steps: pending
