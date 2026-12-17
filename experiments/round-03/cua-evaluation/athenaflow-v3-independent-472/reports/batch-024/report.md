# Batch 024 partial continuation

Frozen cases452–471.

| Case | Outcome | Observed result |
| --- | --- | --- |
| AF3-452 | PASS |  |
| AF3-453 | PASS |  |
| AF3-454 | PASS |  |
| AF3-455 | FAIL |  |
| AF3-456 | PASS |  |
| AF3-457 | FAIL |  |
| AF3-458 | PASS |  |
| AF3-459 | PASS | Fresh patient208/MRN AF-3643F4DB4C, appointment319, encounter208 lineage preserved from prior recorded workflow and current completion. Physician re-login retained original intake/vitals, I10 and SOAP Version2. Signature persisted after navigating appointment and closing encounter. Appointment Completed, encounter Closed; admin audit Note signed208 Version2 at15:08, appointment319 In Progress→Completed at15:09, Encounter closed208 at15:09 Dec17 2026. |
| AF3-460 | PASS | Created own Laboratory order213 under freshly verified open encounter207/Jamie Alder101; Signed→Processing→Completed. New result209 consistently bound to213,13.9g/dL,reference13.0–17.0,Normal,unique AF3-460 marker. Patient.demo portal complete released-results card contained3 prior rows and omitted209 before release. After explicit release and fresh patient login, fourth row contains own marker13.9g/dL matching209. Published→Reviewed retained ReleasedNo and reviewerphysician.demo. Separate Released action changed flagYes while statusremainedReviewed; separate reviewed15:14/released15:16 events. |
| AF3-461 | PASS | Charges165 $125 and166 $75 reconcile to claim162 $200. After user-assisted Submit, browser verified Submitted15:40; payer response Accepted15:41; Adjudicate Paid15:41 with one simulated insurance payment78 $200, receipt SIM-F20DD142698F48AF, balance$0; Close yielded Closed15:44. Fresh physician session verified encounter208 Closed, appointment319 Completed, original signed physician.demo Version2 at15:08 and unchanged intake/SOAP. |
| AF3-462 | NOT_RUN | Prepared permitted reuse claim138/encounter158 James Cedar with one approved99213 $125 charge and no initial submission/history. UI set Deny scenario. Initial validation exposed old policy malformed member ID/inactive eligibility. Created own policy210 AF3-462 Synthetic Demo Health/memberAF261217462/effective2026-01-01 through2027-12-31 and verified Active. Bound same-patient policy, re-reviewed/revalidated: claim138 Validated, total/balance$125, no validation errors/warnings, SubmittedAtblank. First Submit has NOT been clicked; awaiting manual native-confirm assistance before denial/correction/resubmission. |

Overall: {"PASS": 291, "BLOCKED": 108, "FAIL": 61, "NOT_RUN": 12}

Signed-note459 and claim461 required manual native-confirm assistance. Original images and authored actual-invocation logs are preserved. Served SHA UNVERIFIED. Historical393–401 missing originals remain disclosed; retest images are separate.
