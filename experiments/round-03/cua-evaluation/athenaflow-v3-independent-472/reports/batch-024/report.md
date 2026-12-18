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
| AF3-462 | PASS | Claim138 secondSubmit16:13 verified, then Payer response yielded Accepted16:14. Full prior path retained: firstSubmit16:01,Accepted/Denied16:05,Correct16:07,Draft/Pay,Review/Revalidate16:08. Denial42 remains Corrected with original authorization-documentation reason and investigation marker. Final encounter158 coding page shows one original approved99213$125 x1, claimtotal/balance$125;no duplicate charge. |
| AF3-463 | PASS | After browser reconnect, ENC207 already displayed Signed and Sign note completed; no agent signing click occurred in this segment. Verified no existing charges, created charge167 (99213 x1 $125, E11.9) and approved via UI. Generated CLM00163 for ENC207/Jamie Alder/policy101, reviewed then validated. Final Validated, No validation errors, No validation warnings. Previously created Approved unexpired AUTH42 exact matching service remains linked to signed ORD214; correct patient/service context maintained. No claim submission required by this case. |
| AF3-464 | PASS | Created independent private patient thread66 from patient.demo/Jamie Alder AF-100001 at17:09. Patient outgoing message left own unread1 unchanged. Physician baseline6 increased7; new thread markedUnread. Reading thread reduced6 and messageRead. Physician reply17:11 left own unread6 unchanged; patient incoming increased1to2. Patient opened reply, unread2to1 and both messagesRead. Both roles consistently saw same private Jamie Alder thread and exact test marker. |

Overall: {"PASS": 294, "BLOCKED": 108, "FAIL": 61, "NOT_RUN": 9}

Signed-note459,claim461,and both submissions for462 required manual native-confirm assistance. Case463 finalPASS with earlier manual-assisted encounter sign; case464 fullyautonomousPASS. Original images and authored actual-invocation logs are preserved. Served SHA UNVERIFIED. Historical393–401 missing originals remain disclosed; retest images are separate.


# AF3-465 interrupted renewal workflow

Patient renewal saved. Task223 latest event refers to medication151, Jamie Alder AF-100001. Physician created matching Metformin500mg prescription304 as Draft, then checked review and clicked Sign once. Native confirmation accept timed out. Final signature and post-sign portal remain unobserved.

Do not repeat renewal or create prescription again. Recover current tab, inspect medication304 and its history first. Remain NOT_RUN. Counts294 PASS,61 FAIL,108 BLOCKED,9 NOT_RUN.

19 original screenshots and actual invocation summary preserved; no native trace export. Frozen cases and existing results unchanged.
