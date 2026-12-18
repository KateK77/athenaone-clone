# Blocked-case continuation

Current snapshot: **300 PASS, 61 FAIL, 111 BLOCKED, 0 NOT_RUN** of the original 472 frozen cases. Three previously blocked cases now pass. No finalized PASS/FAIL was rerun. Evaluation branch remains unmerged.

| Case | Current result | Observed evidence |
| --- | --- | --- |
| AF3-161 | PASS | Signed-open ENC207 was available after later fixture preparation. Physician Close action persisted; chart history shows Closed and signed Version2 with unchanged SOAP/signature. |
| AF3-162 | PASS | Prior draft-edit URL was verified against historical AF3-463 invocations79-88. Revisit keeps signed closed Version2 read-only. Only separate sign-addendum entry remains; no draft overwrite or new version. |
| AF3-096 | PASS | After verified closure, physician prepared appointment315 through Roomed/In Progress/Completed. Frontdesk performed Checked Out. Reload preserves clinical completion history. |
| AF3-471 | BLOCKED | Ordinary CUA CSV click, without download-event wait, is blocked by Chrome ERR_BLOCKED_BY_CLIENT. Page cohort counts remain correct. CSV content is unavailable, so this is not an application export FAIL. |

The closure and checkout actions used existing synthetic Jamie Alder records from AF3-217/463 after verifying their current preconditions. Original first outcomes and all prior attempts remain unchanged. Current totals include later retries; no version comparability is claimed for an unverified served commit. Browser viewport was 1440x900 for measurement and restored afterwards.

AF3-162 covers normal browser revisit and conditional original-note editing; there was no original-note draft control to exercise. The separate signed-addendum workflow was left unchanged. No crafted POST or hidden control attack was performed.

Evidence is original screenshots plus timestamped authored records of actual Browser invocations, not a native event trace. No app code, database access, frozen tests or security settings were changed. Existing evidence gaps for AF3-469/470 remain disclosed in the previous recovery report; these new passes do not repair their missing original execution images. Application served SHA and exact model remain UNVERIFIED.

No pending native confirmation, payment or write remains. Other blocked cases require changed prerequisites; they were not bulk reclassified. See current ledgers and the separate remote verification receipt.
