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
| AF3-463 | NOT_RUN | Local service restored. Exact AF3-463 order search returned zero; created ORD-0214 once for Jamie Alder AF-100001, ENC-0207, matching encounter E11.9, Imaging/Routine, authorization required Yes. Verified active policy101 (2025-11-16 through2027-11-16). Created AUTH-0042 for exact service, same patient/policy/provider, expiry2027-12-31; submitted, reviewed, approved. Linked AUTH-0042 to ORD-0214 and signed order successfully. Charge creation for ENC-0207 blocked with 'Charges require a signed encounter'; no charge saved. Completed previously blank synthetic SOAP and saved Version2; encounter Documentation Pending. Review checkbox checked; Sign saved note not clicked because this native confirmation route has repeatedly timed out earlier in the session. Awaiting manual sign/OK assistance before claim validation. No claim created; end-to-end criteria remain unobserved. |

Overall: {"PASS": 292, "BLOCKED": 108, "FAIL": 61, "NOT_RUN": 11}

Signed-note459,claim461,and both submissions for462 required manual native-confirm assistance. Case463 awaits manual encounter sign; no signing click yet. Original images and authored actual-invocation logs are preserved. Served SHA UNVERIFIED. Historical393–401 missing originals remain disclosed; retest images are separate.
