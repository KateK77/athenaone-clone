# AthenaFlow V3 — Batch 014

Original frozen suite, AF3-247–267, skipping already completed AF3-261.

10 PASS, 10 BLOCKED. Cumulative: 185 PASS, 29 FAIL, 56 BLOCKED; 202 NOT_RUN.

Next: AF3-268. No previously completed result changed. No application or frozen-suite changes.

| Case | Status | Observation |
|---|---|---|
| AF3-247 | BLOCKED | Required multi-diagnosis encounter with an existing editable charge was not bound. ENC120 has one diagnosis and approved charges; ENC206 has five diagnoses but Documentation Pending and no charges. Did not sign a clinical note or change prior records solely to manufacture a fixture. |
| AF3-248 | BLOCKED | The required existing editable charge without diagnosis could not be constructed through the normal form: submission with ENC120, procedure99213, units1, amount125 and blank diagnosis is stopped by 'Please select an item in the list.' No coding-review/approval attempt on a saved malformed charge was possible; this creation gate is not counted as the frozen review test. |
| AF3-249 | BLOCKED | Normal new-charge form rejected a missing procedure with 'Please select an item in the list.' Required saved charge lacking procedure could not be bound; downstream coding review and approval were not reached. |
| AF3-250 | PASS | An equivalent ENC120 /99214 /J06.9 /1 unit /180.00 charge was rejected with 'Charge with this Encounter and Procedure already exists.' Reopened encounter still displays only the original99214 and99213 lines. |
| AF3-251 | PASS | Reviewed complete charge163 and saved the exposed 'Approve charge' decision once. Reload retained Approved Yes and billing.demo approval history; encounter120,99395,J06.9,units1,125.00 remained unchanged. The application represents coding review completion as approval; no separate Reviewed state was shown. |
| AF3-252 | PASS | Reviewed charge164 (ENC120,83036,J06.9,units1,75.00), clicked Approve once, then independently reopened Billing and encounter coding workspace. Both display the charge as Approved Yes; the permitted Generate claim workflow is present. No new claim was generated in this case. |
| AF3-253 | BLOCKED | No saved charge with a known missing-code review warning was bound. Fresh Billing view shows populated codes for inspected records; the immediately preceding AF3-248/249 fixture attempts were prevented by native required selectors. Those original screenshots are retained and referenced as setup evidence; fixing an unsaved form would not exercise the required re-review workflow. |
| AF3-254 | PASS | Submitted ordinary charge ENC120/80053/J06.9/units1 with -10.00. Server returned 'Ensure this value is greater than or equal to 0.01.' The form retained encounter, procedure, diagnosis, units and entered amount; no saved charge/approval page was reached. |
| AF3-255 | PASS | Submitted 0 units with valid ENC120/80053/J06.9/75.00. Validation rejected with 'Ensure this value is greater than or equal to 1.' Fresh encounter view has the same four prior charges and no80053 line. |
| AF3-256 | BLOCKED | Logged in as coder.demo and opened unsigned ENC206. Only coding workspace was available; Documentation Pending and No charges captured were explicit. No signing action was exposed. Required unsigned encounter underlying an existing charge and an observed signing page were not bound. UI hiding alone is not credited as server-side signature enforcement. |
| AF3-257 | BLOCKED | FIXTURE_UNAVAILABLE: inspected ENC-120 and ENC-201 already have claims; ENC-206 is Documentation Pending with no charges. No verified eligible encounter with exactly approved 125.00 + 75.00 and no existing claim was bound. No generation was attempted on an invalid fixture. |
| AF3-258 | PASS | Claim 140 was prepared through the visible Review action, then inspected at Ready for Review. |
| AF3-259 | PASS | Complete draft claim 139 was reviewed once and reloaded. |
| AF3-260 | PASS | Previously never-validated seeded claim 140 was verified with both Not yet validated messages; Review setup in AF3-258 did not validate it. First validation succeeded and persisted on reopening. |
| AF3-262 | BLOCKED | FIXTURE_UNAVAILABLE: claim editor exposes only Policy and Scenario; inspected claim 139 has procedure 99214. AF3-249 UI creation rejected a missing procedure, so no saved missing-procedure claim was bound. Downstream validation not executed on a substitute valid claim. |
| AF3-263 | PASS | Rebound claim 139 after AF3-259 by removing its policy via supported UI; saved Draft with Policy —, reviewed, then validated once. |
| AF3-264 | PASS | Insurance 159 member ID changed via UI from NS100058 to INVALID264; claim 139 policy restored to Aria Cedar/Evergreen, reviewed and validated. New insurance creation was abandoned unsaved after required-date input difficulty; existing synthetic policy used instead. |
| AF3-265 | BLOCKED | FIXTURE_UNAVAILABLE: no documented missing-provider claim fixture was bound. Inspected claim editor only permits Policy and Scenario, and the encounter has Dr. Owen Vale. Did not modify backend records or substitute an unrelated validation error. |
| AF3-266 | BLOCKED | FIXTURE_UNAVAILABLE: existing claim 161 for ENC-201 is Closed; no equivalent second claim fixture was bound. Documented generate-claim workflow reuses existing claims, and no supported duplicate-candidate setup was identified. Existing clean validation is not evidence of duplicate scrub behavior. |
| AF3-267 | BLOCKED | FIXTURE_UNAVAILABLE: inspected Aria Cedar/claim 139 demographics contain name, DOB, sex, provider, contact and address; billing patient view has no demographic edit action. No documented incomplete-demographics claim fixture was bound. Required defect and downstream scrub were not observed. |

## Evidence and limitations

Original screenshot bytes and timestamped authored action logs are under evidence/20261214T0308Z/. Historical evidence gaps remain. Served application commit remains unverified. See report.json for criterion observations and fixture changes.
