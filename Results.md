# Results

## M6 Closeout: December 6

Owner-reported developer run: approximately 5:50, two manual edits, 17 Forms,
no errors/help. Earlier OCR evidence remains 18/19 display-row matches, not a new
accuracy measurement. Clean installation and disposable cleanup accepted; original
template/control Sheet/parent folder/unrelated files retained. Independent operator
unavailable; earlier unrecorded peer demo is not usability evidence. Owner approved
this explicit deferral for project closeout, not as a passed test or course waiver.
See repository docs/evaluation-results.md and docs/operator-guide.md for limitations.

## M5 Closeout: November 30, 2026

Every small-test-roster link opened for a student-representative account and
matched its Form (#15). PR #56 merged as 815655b; 399 mocked assertions passed,
with passing hosted push/PR checks. Owner verified partial-run retry produced
three copies, preserving the first ID/response without an extra subfolder.
Changed-review controls were disabled with the existing copy retained; literal
Not approved label was not observed. Unknown outcomes still require inspection;
no live service-failure injection or universal account access is claimed.
See [recovery evidence](https://github.com/Michael-Kowata/ITC-492/blob/main/docs/recovery-trial.md).

## M4 Accepted: November 29, 2026

PR #53 merged as [29ed977](https://github.com/Michael-Kowata/ITC-492/commit/29ed977).
Owner confirmed distinct Forms, preserved questions, titles/filenames, correct
links, independent responses at 1/0 then 1/1, original unchanged, repeat-run reuse,
subfolders, automatic publication and duplicate-name/stale-approval checks.
344 mocked assertions passed; hosted push and PR checks passed. Broader recovery,
scale and account-type coverage remain limitations. See the
[acceptance record](https://github.com/Michael-Kowata/ITC-492/blob/main/docs/student-forms-trial.md).
Only proposal and final talks remain required; progress talk was not delivered.

## CI Verified: November 20, 2026

Billing was resolved and both checkpoint e93ae29 runs now pass:
[push check](https://github.com/Michael-Kowata/ITC-492/actions/runs/43771430365)
and [PR check](https://github.com/Michael-Kowata/ITC-492/actions/runs/43771457473).
The M2 CI exception below is historical, no longer the current checkpoint status.
The merged-main run b72df3d had separately remained billing-blocked; a rerun
was requested November 20 and also passed:
[merged-main check](https://github.com/Michael-Kowata/ITC-492/actions/runs/43773008874).

## M2 Acceptance and Exception: November 15, 2026

Owner approved closing #8/#9/#10 and proceeding despite the GitHub billing
restriction. Design, setup, and core technology feasibility are accepted for M2.
Source checkpoint e93ae29 was merged through PR #44, merge b72df3d.
239 assertions passed locally using injected V8 and mocked services; hosted
Actions did not execute any tests because the account was billing-locked.
This is an explicit CI exception, not a passing CI run.

Owner evidence covers sidebar/OCR/review, two-student copying and response
isolation, intended access, successful cleanup, A/B isolation, and review reuse.
Live failure/cancellation cleanup, full quiz-setting fidelity, measured execution
limits, production recovery, and another operator's first-use authorization are
not newly established by acceptance. Existing evidence limits remain visible;
production recovery and broader evaluation belong to later milestone work.

## November 15 Owner-Reported M2 Evidence

- Two fictional student copies had intended names/questions and destination.
- After manual publication, responses progressed 1/0 to 1/1, each answer only
  in its assigned copy. Signed-out and external personal accounts could submit.
- Latest original-template diagnostics all PASS; earlier failure cause unknown.
- Successful-trial cleanup removed only generated copies and roster; template,
  folder, control spreadsheet, and report remained intact.
- A/B review edits and cancellation did not affect the other spreadsheet.
- Owner confirmed canceling or finishing a review does not carry state/approval
  into the next review. Only one operator uses the shared instance at a time.

These are owner reports, not independent retests. Session reuse evidence does
not establish preservation of production-generated outputs, which are not yet
implemented. Hosted CI, historical log review, finishing commits, and remaining
failure/cancellation evidence still require reconciliation before M2 closure.
Earlier dated sections below preserve historical status.

## November 9 Review Checkpoint

Owner reported successful review/approval, compact sidebar, and three-image
batches. Approval summary: 17 included, 3 excluded raw rows, 2 in-person, 15 online.
This is not independent usability/failure testing. Latest overlap skipping still
needs live confirmation. No Form copies or respondent-access results exist yet.

[Implementation/evidence checkpoint](https://github.com/Michael-Kowata/ITC-492/commit/cfdd35d),
[final status reconciliation](https://github.com/Michael-Kowata/ITC-492/commit/f581525).
All 167 assertions passed with mocked services/DOM via injected V8. Native Node/CI,
browser rendering, PDF compilation, and independent live Google retests were not run.
Checkpoint hashes archive source; the deployed version was not independently verified.

## November 8 OCR Checkpoint

The owner tested sidebar setup and live Cloud Vision OCR and supplied raw text.
Against the 19-row reference, 18 display rows matched exactly (94.7%), with one
incorrect row and one extra fragment: `Quinn Harmon - I` followed by `IP`.
This is one sample, not general accuracy. Timing, exact deployed revision, and
input hash were not supplied; the checkpoint below archives evidence, not a
verified identity of the deployed script. Roster review and Form creation remain pending.

[Archived evidence](https://github.com/Michael-Kowata/ITC-492/tree/0476263/sandbox/google-cloud-vision/observations)
and [checkpoint](https://github.com/Michael-Kowata/ITC-492/commit/0476263).
At checkpoint verification, 72 OCR and 16 scaffold assertions passed with mocked
services in an injected V8 harness. Native Node, CI, and PDF compilation were
not run. No independent live Google execution by Codex is claimed.

## Method

Record environment, commit, synthetic roster screenshots, expected names, repetitions,
configuration, and reproduction commands for each evaluation.

## Measurements

Report correctly extracted names against the expected roster before correction,
manual corrections needed, distinct forms created, correct name-to-link matches,
total runtime, and duplicate forms after retry. Verify template preservation,
responder access, and independent responses. Link sanitized evidence.

| Run | Date | Commit | Scenario | Expected | Observed | Evidence |
| --- | --- | --- | --- | --- | --- | --- |

## Limitations

Document unsupported image layouts, OCR errors, account restrictions, and failures.
