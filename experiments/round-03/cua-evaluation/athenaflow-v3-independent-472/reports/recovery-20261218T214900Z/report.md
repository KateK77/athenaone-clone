# AthenaFlow V3 continuation and final schedule report

Current snapshot: **297 PASS,61 FAIL,114 BLOCKED,0 NOT_RUN** out of the original frozen472 cases. Evaluated pass rate82.96%; execution coverage75.85%; suite success fraction62.92%. These are distinct metrics. The schedule is exhausted;114 prerequisites or tool limitations remain unresolved.

| Case | Outcome | Observation |
| --- | --- | --- |
| AF3-468 | BLOCKED | Encounter209 remains Documentation Pending, Version4 and unsigned after native-confirmation timeout. Unit round trip was verified in the previously uploaded attempt; signed-note comparison remains unavailable. |
| AF3-469 | PASS, evidence gap | MRN/DOB distinguish Jamie Alder101 and Jamie Cedar141. New encounter210, primary diagnosis, order215 and synthetic draft medication belong to Alder. Cedar clinical lists remain unchanged. Distinct Cedar allergy was explicit fixture setup. |
| AF3-470 | PASS, evidence gap | Evelyn Alder117 appointment322, encounter211 intake/Version2 SOAP, diagnosis215, draft order216 and simulated payment80 persist after logout/new role logins. No action was reposted. Payment is on older claim97 for the same patient. |
| AF3-471 | BLOCKED | Dr.Owen Vale report Nov18–Dec18 shows zero encounters, one submission and$180 payment. Claim139 submission/payment dates match. Page explains date bases; CSV download timed out and no CSV content was obtained. |
| AF3-472 | PASS | Patient Jamie can use own portal and receipt79. Five recorded Evelyn URLs—chart117,result117,message47,claim97,receipt80—deny patient access. No other-patient content displayed. |
| AF3-447 | BLOCKED | Admin displays Reset unavailable in this environment; documented reset route denies admin. No reset/marker submitted;18310 was not explicitly designated isolated. |

## Evidence incident and recovery

The original working directory for run20261218T075212Z became unavailable after runtime replacement. Its original screenshots and invocation logs were not uploaded and have not been recovered. Do not treat them as preserved. The surviving conversation summary records the completed469/470 workflows and the partial471 work. [Recovered observations](recovered-observations.json) are explicitly authored from that summary, not native tool transcripts.

This recovery captured original new screenshots of persisted records and permission outcomes under evidence/20261218T214900Z. No missing image was reconstructed, and no payment or clinical write was repeated to replace missing evidence.469/470 retain their observed PASS outcomes with an explicit archive-quality limitation; their original before-state/creation screenshots are missing. Newly captured read-only state is supplemental evidence, not a replacement claim about unseen historic actions.

## Scope and validation

The11 frozen files match the existing GitHub branch blob hashes. All472 unique result rows reconcile;500 attempts are retained, including the494 prior attempts unchanged. Only six pending result rows changed. New evidence hashes are verified locally. Historical original evidence was retained on the branch and was not all reverified in this recovery.

The old reports/current summary lagged the result ledger (108blocked/9notrun); it has been recomputed from the authoritative snapshot (baseline111blocked/6notrun). First-final outcomes are separately reported; current outcomes include prior retries. Application served commit and exact model remain UNVERIFIED.

Screenshots and coordinate/keyboard actions drove measured testing. Download-event instrumentation only attempted to preserve the CSV; no DOM or application API was used to establish an outcome. GET denial does not prove arbitrary POST security. Debug404 pages disclose framework/route details, noted without changing the five-surface patient-data denial result.

The unmerged evaluation branch is evaluation/athenaflow-v3-independent-cua-472. GitHub verification receipt is recorded separately after upload. No app code,frozen case,permission policy or database reset was changed.

The partial ZIP contains current ledgers,frozen suite,and this recovery's available evidence only. Older original evidence remains in GitHub; it is not a complete all-evidence archive.
