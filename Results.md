# Results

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
