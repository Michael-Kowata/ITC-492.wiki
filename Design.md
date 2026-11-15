# Design

## Current Baseline: November 15, 2026

Student IT staff operate one canonical control spreadsheet and bound script for
the instructor's class, reused across sessions. The owner explicitly confirmed
only one operator accesses it at a time. This supersedes independent instructor
copies as the deployment model; document-scoped state is shared within this file.
Routine users use the sidebar, not source edits or internal IDs.

The organization controls the standard template and access policy. Preserve its
settings and required name/email questions, which provide self-reported identity.
Signed-out and external personal-account submissions are confirmed under the
current configuration. The script must not independently impose sign-in.

The owner confirmed canceling or finishing a review does not carry approval/state
into the next review. Cross-document A/B edit/approval/cancellation isolation was
also owner-tested. Neither check establishes simultaneous-user safety, another
account's first-use authorization, or production generation/recovery behavior.
The two-student sandbox established copying feasibility; full generation remains
later work. Older dated sections below are historical, not current deployment policy.

## November 9 Naming and Review Policy

Copied Form titles and Drive filenames will use `Student Name - Template Form Title`.
Remove only the student's trailing `- IP`; retain roster attendance and priority,
internal name hyphens, and the unchanged template. Snapshot the template title
for retries and use entry/Form IDs, not titles, for identity. Creation is not yet implemented.

Review/approval and three-image batches are owner-tested. Exact cross-image
name/attendance overlaps are now skipped with one per-image count instead of
unchecked rows; that latest change awaits live confirmation. Distinct same-name
students may require manual addition. Same-image duplicates remain separate.
These current decisions supersede earlier planning descriptions below.

## Current Checkpoint: November 8, 2026

Sidebar upload and server-side Cloud Vision TEXT_DETECTION are implemented and
owner-tested; review and generation remain planned. Exclude IT Support and
Instructor entries after review; preserve `- IP`, with in-person entries first
and source order retained within attendance groups. Manual distribution handles
in-person-first testing, not automatic access gating. Flag split suffixes for
review rather than silently guessing. The approved sample expects 17 students.

[Current design](https://github.com/Michael-Kowata/ITC-492/blob/0476263/docs/architecture.md).
The dated notes below preserve earlier planning status; their pending-implementation
statements do not override this checkpoint. State storage and recovery are still open.

## Instructor Usability: October 30, 2026

Multiple non-technical instructors will use independent copies of a reusable
control spreadsheet, each with its own settings and run records. Shared concurrent
use is deferred. Routine users must not edit source code or supply resource IDs.

The guided sidebar covers setup (confirm template/folder names and authorization),
upload, staging-tab review with an approved count, explicit generation with
progress, and results with a roster link and retry for failed entries. Require
labeled keyboard-accessible controls, textual status, and actionable errors.
Distribution copies must not contain prior roster data or private configuration.

M2 reviews the interface walkthrough, first-use setup, and copy isolation.
Formative evaluation will observe a non-technical instructor completing a
representative task with brief written instructions and no developer coaching.
Record mistakes, help requests, completion, time, and feedback; no usability
results or implemented interface are claimed yet. Requirements R13-R15 and the
paper now describe these criteria. Issues #8, #10, #12, #16, #17, and #18 track
design, implementation, evaluation, and instructions.

## M2 Workflow Clarification: October 29, 2026

The operator first supplies the template Form owner/editor link and the Drive
folder for copies. Validate resource types and permissions and display the
resolved names before accepting the screenshot. After OCR, retain staging-tab
review and explicit approval before generating outputs.

Proposed default: place the separate output roster in the same folder. Snapshot
template/folder IDs per run; track entry IDs independently of names, form IDs,
responder URLs, and partial status. Reconcile ambiguous creation results before
retrying to avoid duplicate copies.

Creating a form is distinct from publishing it and confirming intended respondent
access. November 15 clarification: the organization controls the standard
template settings, not instructors. Preserve its access policy rather than
imposing sign-in. The owner confirmed signed-out submissions without sign-in
and external personal-account submissions. Required name/email questions provide
self-reported identification, not authenticated identity. Do not silently
widen access or publicly share the roster/folder. Link distribution stays with
the operator's existing class workflow. Actual permissions, cleanup, cloud state,
and retry mechanics remain M2 trials, not implemented behavior.

[Detailed design at commit 42ab41e](https://github.com/Michael-Kowata/ITC-492/blob/42ab41e/docs/architecture.md).
Issue #8 remains in progress; no OCR or Google integration results are claimed.

Status: scope confirmed; implementation and technology selection pending.

## Problem and Scope

Help an instructor turn a saved roster screenshot into a Google Sheet with
one separate Google Form per student. Begin with a Google Sheets-bound JavaScript Apps Script project, one
roster layout, one existing form template, and one Google account.

The user reviews and corrects OCR output before output rosters and student forms are
created. Each form has the student's name in its title and its own responses.
Automatic screen capture, email delivery, response aggregation, and a standalone web app
are deferred. The script does not make the roster publicly accessible.

## Architecture

Planned flow: image input -> OCR -> roster review -> Google Sheet creation ->
template copies -> corresponding responder links written to the sheet.

Track a stable roster entry ID, name, form ID, responder URL, and completion
status for each row. Names are display values, not unique identifiers. Store
run progress in persistent cloud storage selected in M2 so a failed write or retry can reconcile existing copies
before creating anything new. Form copying, responder access, and authentication
must be proven in sandbox experiments before implementation choices are final.

## Acceptance Criteria

- Every approved roster entry has exactly one distinct form copied from the template.
- Template questions are preserved and each form title includes the student name.
- Every sheet row has the correct responder URL, never the edit URL.
- Two students with the same name receive distinct forms and roster entries.
- Retrying an interrupted run does not create additional copies.
- A representative intended respondent can open and submit the assigned form.
- Test submissions appear only in the corresponding form's responses.

## Data Handling

Keep screenshots, real rosters, credentials, tokens, and run state out of Git.
Use synthetic student names in demonstrations. Document access permissions and
local data cleanup. A separate form does not by itself enforce student identity;
respondent restrictions depend on the selected Google account and form settings.

## Decisions

| Date | Decision | Alternatives and evidence | Related issue |
| --- | --- | --- | --- |
| 2026-09-20 | Separate form per student | User confirmed independent forms; shared prefilled links are excluded | Pending |

## Sidebar Upload Baseline (2026-09-27)

A control spreadsheet hosts the custom menu, HTML sidebar, and roster review
staging tab. Upload a PNG or JPEG directly from the computer; no manual Drive
upload is required. After approval, generate a separate roster spreadsheet
and one template-based form per student.

OCR may require temporary Drive resources. M2 will select OCR, authorization
scopes, upload limits, persistent cloud run state, and cleanup on success,
failure, or cancellation. M3 implements upload and review. No OCR results are
claimed and milestone dates are unchanged.
