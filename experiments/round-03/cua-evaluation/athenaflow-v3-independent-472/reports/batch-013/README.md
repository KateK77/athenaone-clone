# Batch 013: AF3-227–246

11 PASS, 5 FAIL, 4 BLOCKED. Cumulative: 175 PASS, 29 FAIL, 46 BLOCKED, 222 NOT_RUN. Next AF3-247. Suite incomplete.

Genuine connected Chrome screenshot-and-coordinate CUA. Application and frozen tests unchanged. No DOM automation, application API, database or application-source inspection used for measurement. Original JPEG bytes retained without conversion. Served application commit UNVERIFIED; model and effort UNKNOWN_UNEXPOSED. Public repository workflow documentation used only for fixture/preflight guidance.

| Cases | Outcome | Finding |
|---|---|---|
| 227–229 | PASS | Policy edits persist; required member ID preserves input; reversed dates rejected. |
| 230 | FAIL | Active verification shows deductible/copay but required out-of-pocket details absent. |
| 231 | PASS | Expired coverage verification becomes Inactive and appears in filtered live workqueue. |
| 232–233 | BLOCKED | No reachable documented CoverageNotFound/Pending fixture. Empty ID trigger conflicts with required field; Unverified not substituted for Pending. |
| 234–235 | PASS | Documented ERR prefix produces VerificationError with intact policy, then corrected member ID verifies Active with both history entries. |
| 236 | FAIL | Expired policy lacks explicit expiration classification and affected appointment association. |
| 237 | BLOCKED | Deliberately incomplete policy fixture unavailable through supported UI. |
| 238 | FAIL | Scheduled appointment lacks unverified eligibility flag/queue and no observable update after verification. |
| 239 | FAIL | Inspected charge, claim, prior authorization and policy editors lack authorization-required toggle/explanation. |
| 240 | PASS | Linked patient B denied access to staff-observed patient A policy detail/edit. |
| 241 | BLOCKED | Bounded signed/completed encounter search found existing charges; no uncharged eligible fixture established. No signing retried. |
| 242 | PASS | Unsigned Scheduled encounter charge rejected before creation/approval. |
| 243 | PASS | Eligible new charge persists full field associations and provider context. |
| 244 | FAIL | Saved75×3 but no displayed225 extended total; Amount label does not identify unit price. Does not assert backend arithmetic failure. |
| 245–246 | PASS | Native catalog keyboard selection and save/reload retain selected code and label, encounter association; in-app guide describes terminology as small curated examples. |

Fixture state: policy206 memberAF3227-20261201-P/groupAF3-G227. Policy207 memberAF261201235 Active after ERR-prefix recovery. New policy208 memberAF261201230 expired2026-11-30, verifiedInactive. Policy203 for patient205 verifiedActive. New appointment316 for patient205 on2026-12-03 15:30 Chicago,30min followup DrAlexMorgan remainsScheduled; no cancel submitted.

Charge preparation: closed101 initially rejected a new99214 charge because claim validated. An error-form reload followed; retained in trace, no new charge observed there. Claim100 Correct first rejected missing appeal. Billing then saved synthetic appeal on denial40 and corrected claim100 Denied→Draft/Pay through normal UI. Fresh encounter120 BenjaminAlder/DrNoraLinden retained J06.9 and existing99214 approved180 charge. One new99213/J06.9 charge162 saved125×1, then case244 edited75×3. Still unapproved. No claim generation, validation, submission, or payment invoked. Cases245/246 deliberately reselected existing matching codes; new clinical diagnosis not added.

Case241 blocked fixture finding preceded later claim correction for243; earlier completed results were not replayed. Missing fixture findings are bounded to documented triggers and inspected UI, not proof no possible seed exists. All screenshots and actual invocation responses persisted immediately, including truncated conversational outputs. Native confirmation handling remains unproven. Historical196–198 unuploaded execution gaps and201/202 original export gaps remain unchanged and disclosed in earlier reports.

[Results](results.json) · [Evidence](evidence-index.json) · [Validation](validation.json) · [Checkpoint](checkpoint.json)
