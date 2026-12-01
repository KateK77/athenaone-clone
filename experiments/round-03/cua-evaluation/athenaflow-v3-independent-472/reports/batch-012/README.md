# Batch 012: AF3-207–226

14 PASS, 3 FAIL, 3 BLOCKED. Cumulative: 164 PASS, 24 FAIL, 42 BLOCKED, 242 NOT_RUN. Next AF3-227. Suite incomplete.

Genuine connected Chrome screenshot-driven CUA. Application and frozen cases unchanged; no application API, DOM automation, database inspection, or paid API calls used for measurement. Original JPEG screenshot bytes preserved without conversion despite tool MIME labels. Served application commit UNVERIFIED; model and effort UNKNOWN_UNEXPOSED.

| Cases | Outcome | Finding |
|---|---|---|
| 207 | BLOCKED | Native cancellation confirmation handling remains unverified. Zero cancellation clicks; two-tab measurement not performed. |
| 208–209 | PASS | Combined patient/state filter and nurse task-to-source order path verified. First-name search used; full-name search caveat retained. |
| 210 | FAIL | No specimen collection workflow/timestamp on required detail or workflow guide. |
| 211 | BLOCKED | Required Specimen Collected fixture unavailable; Signed→Processing was not substituted as a passing measurement. |
| 212–217 | PASS | Numeric result entry, high flag/reference, publication review task, physician review/comment, and unreleased patient visibility. |
| 218 | BLOCKED | Explicit release makes correct result/value/unit/date visible to linked patient. Exclusivity criterion lacks a second linked patient account; documented accounts and administrator provisioning UI checked. |
| 219–222 | PASS | Cross-patient result denied; six distinct test labels/data; required value validation preserves context; Reviewed alone remains hidden. |
| 223 | FAIL | Chart Results lacks timestamps and displayed sort direction. Distinct detail CreatedAt timestamps verified; no claim that underlying ordering itself is wrong. |
| 224 | FAIL | Frozen step 2 requires order/encounter links, but displayed source texts do not navigate. Both data acceptance criteria pass via alternate previously observed URLs before/after review/release; failure is the missing required workflow, not cross-patient movement. |
| 225–226 | PASS | Primary policy fields persist; secondary remains a separate record and does not replace primary. |

Fixture preparation: linked patient101 Jamie Alder had only closed encounter101. One order creation attempt there was rejected without creation. Frontdesk created appointment315 (Dec2 2026 15:30), checked in with zero copay, producing encounter207; physician added diagnosis211 and order208/result204. No clinical note signed or application altered. CBC uses a fictional hemoglobin component; CMP potassium, lipid LDL and urinalysis pH are explicitly selected-component fixtures, not comprehensive panels. New orders209–212 and results205–208 prepared by normal UI for case220. All six results opened individually from same patient chart. Existing result101 and result204 freshly verified for reuse.

Final relevant state: result204 Reviewed/ReleasedYes; CMP205 Reviewed/ReleasedNo; lipid206 and TSH207 Published/ReleasedNo; urinalysis208 Reviewed/ReleasedYes. All belong to patient101; new results204–208 source encounter207. IterationCheck201/order206 is Processing; blank-value case221 created no result. Result203 Reviewed/ReleasedNo on order207/enc205. Existing source197 ReleasedYes belongs to EvelynElm and denied to patient101. Insurance206 PrimaryYes and207 PrimaryNo for patient204; both Unverified. Last browser page is frontdesk policy206 detail with no pending form/dialog.

Evidence limits: a user interruption during case220 fixture form fill lost that tool response. Recovery screenshot showed the same unsaved NewOrder form with diagnosis selected but category/test blank. No Save had been called; resumed from visible state and created each record once. All case220 measured checks have original images. Do not confuse this with historical201/202 original screenshot-export gaps already disclosed in batch011. Prior196–198 unuploaded execution gaps remain unchanged; no replay. Native-confirm recovery remains unproven.

[Results](results.json) · [Evidence index](evidence-index.json) · [Interruption](interruption-220.json) · [Validation](validation.json) · [Checkpoint](checkpoint.json)
