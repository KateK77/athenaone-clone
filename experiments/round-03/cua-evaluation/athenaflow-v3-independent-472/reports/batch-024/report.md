# Batch024 partial continuation

Original frozen cases452–471; not a completed batch.

| Case | Outcome | Observation |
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
| AF3-461 | NOT_RUN | Own charges165 ($125) and166 ($75), both coder-approved, generated claim162 total/balance$200. Validated without errors; billing Submit clicked once, native confirm remains pending. Accepted/adjudicated/payment/closure not yet observed. User reports no visible popup; subsequent browser dialog query still returns confirm. Closed encounter208 and earlier verified signedVersion2 are the reused baseline; final post-financial-workflow note check remains pending. |

Counts: {"PASS": 7, "FAIL": 2, "NOT_RUN": 1}

Overall: {"PASS": 290, "BLOCKED": 108, "FAIL": 61, "NOT_RUN": 13}

459 required manual native-sign confirmation; 460 executed through screenshot-driven Browser CUA with no manual assistance. 461 is pending native Submit confirmation; do not repeat blindly. App served SHA remains UNVERIFIED. Historical393–401 missing originals are not claimed recovered; their separate retest evidence remains preserved.

Original screenshot bytes and actual invocation summaries are preserved. No app/source/frozen-suite changes. Prior attempts retained.
