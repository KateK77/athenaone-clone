# Batch 023: AthenaFlow V3 independent CUA

20 cases:13 PASS,5 FAIL,2 BLOCKED. Current suite:283 PASS,59 FAIL,108 BLOCKED,22 NOT_RUN (450/472 recorded).

171 original JPEG screenshots and 192 timestamped actual invocation records in20 authored action logs. Screenshot-only measured actions; no DOM/API/database testing. Served commit remains UNVERIFIED.

| Test | Outcome | Observation |
| --- | --- | --- |
| AF3-431 | BLOCKED | Chart patient202 Vitals shows saved65in/140lb (Nov28) and65in/150lb (Dec16). Opening the65in row goes to encounter203, whose latest measurement is65.37in. No Observation resource identifier or mapping link exposed by chart/help; docs only provide generic /fhir/{resource}/{id}/. Cannot bind the required65in Observation without guessing. |
| AF3-432 | PASS | Medication303 source is Amoxicillin AF3-187 synthetic test, Synthetic test dose, Simulation only, Draft for Jamie Elm. JSON agrees, Patient/181 verified as Jamie Elm; status draft, synthetic-educational-nonconformant tag, no real transmission assertion. |
| AF3-433 | FAIL | Completed Urinalysis order212 has encounter207 Jamie Alder and diagnosisE11.9 in UI. JSON retains service name,status completed,Patient/101 but omits encounter and diagnosis references. Frozen step explicitly requires encounter comparison. No documented mapping exclusion found. Cancelled variant not established; filter controls changed unexpectedly and one key action timed out, so no cancellation inference. |
| AF3-434 | PASS | Published TSH result207 for order211/encounter207 Jamie Alder:2.1mIU/L,reference0.4–4.0,Normal. DiagnosticReport207 names same TSH,Patient/101 verified Jamie Alder,status final; conclusion repeats source value/unit/reference/flag, no additional diagnostic inference. |
| AF3-435 | FAIL | Policy208 source is Inactive,verifiedDec1,expiredNov30. Coverage208 exports status draft. PayerAF3-228,memberAF261201230,period andPatient204 match. No documentation explains Inactive→draft semantics. |
| AF3-436 | PASS | admin.demo readsCoverage208; after Sign out sameURL redirects login with next=/fhir/Coverage/208/. patient.demo JamieAlder then sees Access is restricted for foreignPatient204 Coverage208. AuthorizedJSON viewer only offers Pretty-print, no mutation controls. |
| AF3-437 | PASS | Created unique staff af3_20261217_042158_437.demo with Front Desk role, Family Medicine department and public demo password. Save confirmation and fresh login show AF3 Staff437R042158 / Front Desk. Patient registration form accessible; administration page denied. |
| AF3-438 | PASS | Verified staff27 initially Front Desk, changed to Nurse, saved and freshly authenticated. Nurse header and clinical workqueue visible; scope drops106→44 patients. Previously accessible patient registration URL now explicitly denied. |
| AF3-439 | PASS | Verified staff27 Nurse active. Unchecked Is active, saved, revisited edit form and confirmed unchecked. Fresh login using same successful public-demo credentials denied. admin.demo fresh login still succeeds and opens administration. |
| AF3-440 | PASS | Created Department8 AF3_042158_440 Synthetic Unit at Northstar Medical Group. Saved record displays exact name; a fresh staff form department selector contains and selects the current label. Unsaved staff form discarded. |
| AF3-441 | PASS | Verified provider16 Dr Iris West/Internal Medicine and existing appointment246 Henry Elm (Oct16 11am,30min,Internal Medicine,In Progress). Assigned provider16 to testDepartment8, persisted; scheduling form permits same provider/newdepartment. Appointment246 retains original provider, department,time,status with no new activity. Restored provider16 to Internal Medicine and verified save. |
| AF3-442 | PASS | Created appointment type19 AF3_042158_442 Demo visit with default duration20. Saved detail and reopened edit form show same name and readable numeric20. |
| AF3-443 | FAIL | Admin administration top/bottom and Workflow guide expose staff, providers, departments, visit types, audit, reset but no editable practice display setting. Public feature inventory independently documents Practice identity fixed. Required change/save/reload workflow unavailable. |
| AF3-444 | PASS | Rendered repository README lists all9 role usernames, descriptions/workflows and publicDemoCare2026! password. Clicked all9 local sign-in role tiles; each populates matching username and public demo password. No production credentials needed. Scope is documented identities/entrypoint mapping, not nine full role workflow reruns. |
| AF3-445 | BLOCKED | Admin sees Reset unavailable in this environment. Documented /administration/reset/ denies even admin; no warning/confirmation/cancel workflow is exposed. Returned dashboard retains106patients. No reset action submitted. |
| AF3-446 | PASS | frontdesk.demo navigates documented resetURL and receives Access is restricted. No reset action exposed. Dashboard106patients and appointment246 provider/department/time/status unchanged before/after. |
| AF3-448 | FAIL | manager.demo denied administration and appointment-type19 edit; department8 readable with no edit control. No permitted operational configuration edit available from these settings paths. Direct staff27 management denied; admin subsequently confirms staff27 still Nurse/Inactive. |
| AF3-449 | PASS | Created Patient207 AF3R042158 Audit449 MRNAF-1D00F8B0CA. Marker-name audit search returns0; clearing filter finds latest Record created/core.Patient207. Audit820 shows actoradmin.demo, actionRecord created, entitycore.Patient,object207,Dec16 2026 10:44PM, correctly matching newpatient. |
| AF3-450 | FAIL | Patient207 phone changed through UI from6125550149 to6125550150 and savedchart confirms. Audit821 Record updated/core.Patient207 gives actoradmin.demo andDec16 2026 10:45PM, but Detail=No additional details; no phone field or old/new value context. |
| AF3-451 | PASS | Verified existing appointment306 AveryAF3 /Dr Maya Sterling/Nov30 16:00 has history Appointment transition,Status Confirmed→Arrived,frontdesk.demo,Nov30 3:40PM. Reopened sameURL and history persists; no raw dictionary. |

## Limits and continuation

AF3-444 compares all9 documented identities with sign-in selections; it does not repeat nine full account workflows. AF3-446 verifies GET denial in an environment where reset is globally disabled; it does not isolate role enforcement with reset enabled or prove POST security. AF3-449 name-marker search returned no matches; the creation event was located in the unfiltered list and matched by independently verified patient207 ID. AF3-441 unchanged appointment evidence is a sample, not a full database audit.

Prior original screenshot losses for393–401 remain disclosed; the existing retest evidence is preserved. Preexisting UI-only AF3 staff/department/type markers lacked saved results at the verified remote checkpoint and were left untouched; unique new fixtures were used.

Next:AF3-452. Reset447 remains last and requires an explicitly designated isolated instance; current reset is disabled.

[Results](results.json) · [Evidence index](evidence_index.json) · [Overall statistics](../current/summary.md)
