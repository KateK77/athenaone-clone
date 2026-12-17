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
| AF3-462 | NOT_RUN | User-assisted firstSubmit verified at16:01. Payer response Accepted then Deny adjudication yielded Denied16:05 and new denial42 authorization-documentation-missing. Investigation marker saved16:07. Supported Correct action returned same claim138 to Draft, automatically changed scenario to Pay and denial42 to Corrected; Review/Revalidate reached Validated16:08 without errors/warnings. Original one approved99213$125 charge, total/balance$125, original Submit/Accepted/Denied/Correct history and denial reason/investigation retained. SECOND Submit has NOT been clicked; final resubmission and accepted response pending. |

Overall: {"PASS": 291, "BLOCKED": 108, "FAIL": 61, "NOT_RUN": 12}

Signed-note459 and claim461 required manual native-confirm assistance. Original images and authored actual-invocation logs are preserved. Served SHA UNVERIFIED. Historical393–401 missing originals remain disclosed; retest images are separate.
