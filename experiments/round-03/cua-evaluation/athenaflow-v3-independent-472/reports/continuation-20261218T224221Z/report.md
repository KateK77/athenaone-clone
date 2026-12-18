# AthenaFlow blocked-case continuation

Current snapshot: **305 PASS, 61 FAIL, 106 BLOCKED, 0 NOT_RUN** of the original frozen472 cases. Evaluated pass rate83.33%; execution coverage77.54%; suite success fraction64.62%. Five prior BLOCKED outcomes became PASS; first outcomes remain in append-only history. Evaluation branch is unmerged.

| Case | Outcome | Actual observation |
| --- | --- | --- |
| AF3-159 | PASS | Signed ENC207 retains Version2 and signature at its verified former edit URL. Available editing is a separate auditable addendum; an unsaved probe does not overwrite the original. |
| AF3-198 | PASS | Later-created Draft laboratory order215 changes Routine to Urgent and persists after reload. Other visible details remain unchanged. Old order202 evidence gap is not reinterpreted. |
| AF3-370 | PASS | Generated Jamie101 summary matches chart identity, diagnoses, active medications, allergy, encounters, lab values and pending orders214/215. |
| AF3-377 | PASS | Added a synthetic review-detail marker to already-applied AI draft9; Save draft creates note Version5. Reload retains the content and explicit unsigned state. |
| AF3-389 | PASS | Prior applied/saved draft9 persists as Version4 before377 mutation. Visible provenance identifies deterministic draft9, reviewer physician.demo and document-version author/time history. |

## Fixture preflights without result changes

AF3-247: attempted supported-UI setup of an initial charge for multi-diagnosis ENC206. Save was rejected with Charges require a signed encounter. No record was created; form cancelled. No second-diagnosis linkage test was executed.

AF3-327: later receipt79 is source Copay, not a successful Patient-source claim payment. Its return and print controls were inspected, but this does not satisfy the frozen patient-payment prerequisite. Current result remains BLOCKED. No new payment was made.

These preflights and their evidence are preserved separately, not counted as new passing tests or measured retries. Remaining-blockers.csv is an inherited-ledger inventory; it does not imply every blocker was rechecked today.

## Scope and evidence

All measured actions used original screenshots and coordinate/keyboard CUA. Timestamped logs are authored records of actual tool invocations, not native event exports. No app code, frozen test, security setting or database access was changed. No native confirmation was triggered. The test viewport1440x900 was restored afterwards.

AI draft9 was applied in a prior workflow with disclosed manual assistance. This continuation verifies saved content/provenance and Save draft; it does not establish that Apply/Sign confirmation automation is repaired. Only visible metadata is claimed: deterministic AI draft9, reviewer and version history; unavailable external-model/request/prompt-version metadata is not invented. AF3-159 covers normal revisit and exposed edit routing, not crafted POST attacks.

The original AF3-469/470 screenshot-loss limitation remains unchanged. Newly captured evidence is not claimed to repair those original creation/before-state gaps. Application served SHA and exact model remain UNVERIFIED. All previous attempts and unaffected result rows are preserved. The remote verification receipt is recorded after upload.
