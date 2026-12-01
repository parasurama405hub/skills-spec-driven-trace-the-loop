# Trace worksheet: inbound document triage

Follow one behavior from intent to evidence. Keep the headings and the labels in the first column: Mona reads them
to check your work.

## Trace 1

| Link | What you found |
| --- | --- |
| Intent | Brief prompt: "Classify each document with a confidence score; auto-route confident ones, send the rest to people." |
| Requirement | 003-FR-004: auto-route only non-Other documents at or above their type's threshold; the rest go to human review with a reason |
| Scenario | 003-US1-AS1: claim forms at 0.96 and 0.72 against a 0.90 threshold |
| Feature | features/document-triage.feature, "Confidence determines who routes a claim form" (0.96, 0.90 and 0.72) |
| Code | src/document-triage.js, triageDocument: confidence < threshold sends the document to human-review |
| Evidence | npm run test:bdd -- --tags @003-US1-AS1: 3 scenarios (3 passed) |
| Not proven by the evidence | That a document sent to human review carries a reason, and that Operations can change a type's threshold (003-FR-005) |

## Trace 2

| Link | What you found |
| --- | --- |
| Intent | Brief prompt: "Time prior-authorization requests and appeals; flag expedited ones; alert at half the window." |
| Requirement | Spec: 003-FR-016 (alert the on-call queue when expedited documents arrive outside business hours). Feature tag: @003-FR-014 (deadline clock starts at receipt). The scenario sits under FR-016 in the spec but the feature tags it FR-014, so they point to different requirements. |
| Scenario | 003-US4-AS3: expedited appeal received at 11:40 p.m. on a Saturday; its clock starts at 11:40 p.m. and the on-call queue is notified |
| Feature | features/document-triage.feature, "An expedited weekend appeal keeps its original clock" (tags @003-US4-AS3 @003-FR-014); its only Then step checks the deadline clock starts at "2026-11-21T23:40:00Z" |
| Code | src/document-triage.js, triageDocument: for appeals and prior authorizations it returns clockStartsAt = receivedAt and priority = expedited when expedited or urgency is uncertain |
| Evidence | npm run test:bdd -- --tags @003-US4-AS3: 1 scenario (1 passed) |
| Not proven by the evidence | That the on-call queue is notified. The spec's THEN promises a notification, but the Gherkin Then step only checks the clock start, and the code produces no on-call alert. |

## Gaps

- **Scenario with no automated evidence:** 003-US5-AS1
- **Why it matters:** If nobody checks it, the daily intake report could show wrong or incomplete rates, or leak member identifiers, and supervisors would act on bad numbers.
- **Unconfirmed capability:** A daily intake report that aggregates volume, routing rates, time to queue and deadline-risk items by type without member identifiers.
- **Who could confirm it:** Engineering lead, Operations Platform
