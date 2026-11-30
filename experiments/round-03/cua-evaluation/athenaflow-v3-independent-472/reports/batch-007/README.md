# Batch007 — twenty frozen cases attempted

AF3-105–114 and116–125:12 PASS,6 FAIL,2 BLOCKED. Historical115 PASS was skipped. Next126.

| Test | Status | Observation |
|---|---|---|
| AF3-105 | FAIL | Check-in Insurance step exposes only a checkbox, with no coverage status, selected policy or simulated-verification action. |
| AF3-106 | PASS | With registration consent missing and only the Consent checklist item incomplete, final check-in is rejected; the remaining unchecked Consent item identifies the missing mandatory step. |
| AF3-107 | FAIL | The required Intake forms step exposes only a checkbox, with no supported answer form; its isolated save is rejected and reopening loses completion. |
| AF3-108 | PASS | One simulated25.00 copay is recorded in appointment306 check-in history and remains visible on a fresh detail load. |
| AF3-109 | BLOCKED | Revisit and confirmation reload preserve the single25.00 history entry, but the required balance comparison cannot be observed as the frozen frontdesk role. |
| AF3-110 | FAIL | Partial check-in progress cannot be saved; Identity and Demographics selections are lost after leaving and reopening. |
| AF3-111 | PASS | Finalized check-in and verified one corresponding open nurse intake task. |
| AF3-112 | BLOCKED | Frozen frontdesk actor cannot inspect newly created encounter: Open encounter resolves to access-restricted page. Encounter initial state remains unobserved. |
| AF3-113 | PASS | Missing registration consent blocks completion with an explicit message; correcting the synthetic patient's consent through UI enables check-in. |
| AF3-114 | PASS | Check-in activity history renders actor, timestamp, and formatted copay as readable prose. |
| AF3-116 | PASS | Mixed height cm and weight lb remain independently represented in saved vitals after reload. |
| AF3-117 | PASS | Unsaved 65 in and 150 lb convert to expected metric values. |
| AF3-118 | PASS | Unsaved 170 cm and 70 kg convert to expected imperial values. |
| AF3-119 | PASS | Five exact CUA round trips preserve original displayed imperial values without accumulated rounding. |
| AF3-120 | FAIL | Initial precision persists, but nurse UI does not load saved measurements for the required post-reload unit switching and second save. Encounter intake opens a blank new row; patient Vitals row links back to encounter. |
| AF3-121 | FAIL | Edited converted height saves as 170 cm, but the required post-reload conversion to inches is not exposed for the saved measurement. |
| AF3-122 | FAIL | Edited converted weight saves as 70 kg, but the required post-reload conversion to pounds is not exposed for the saved measurement. |
| AF3-123 | PASS | Saved 170 cm and 70 kg produce explicitly labeled BMI 24.2. |
| AF3-124 | PASS | BMI stays 24.2 through separate height and weight unit changes and subsequent save/reload. |
| AF3-125 | PASS | Entered 65.00 in and150.00 lb; saved readout suppresses unnecessary zeros and preserves explicit units. |

Front desk failures105/107/110: check-in lacks in-flow insurance status/verification and intake answer fields; partial progress does not persist. Clinical failures120–122: initial measurements and edits save, but saved rows cannot be loaded for the required post-reload unit switching. Read-only saved display is not substituted for those missing steps.

BLOCKED109: repeat check-in is prevented and one copay history remains, but front desk cannot observe a linked numeric balance. BLOCKED112: front desk is denied encounter205, preventing its initial state comparison. Later Nurse access during116 displayed Scheduled; that does not remove the frozen frontdesk-role access blocker or authorize rerunning a concluded case.

Synthetic patient206,insurance205,appointment314 were created through UI; missing consent was independently verified, rejected with a registration/consent message, corrected through patient editing, then314 checked in. Appointment306 Checked In with$25.00;308 Checked In with$0.00 linked encounter205. Nurse open worklist had exactly one corresponding Iteration Check intake task before vitals were recorded.

Vitals are append-only measurements through UI:170cm/150lb;65.37in/147.29lb;edited170cm/150lb;65in/edited70kg;170cm/70kg;converted66.93in/154.32lb;65in/150lb. All existing records retained. Unit conversions and five round trips were performed by physical CUA controls, with each cycle evidenced. Internal canonical precision is not directly verified.

Original screenshot bytes and timestamped actual CUA invocation traces are SHA-256 indexed. Traces are evaluator-authored tool invocations, not native browser event exports. No app API, DOM, Playwright, Selenium, or app source changes. All472 frozen definitions remain unchanged. Served application SHA, browser version, model, and effort remain unverified/unexposed.

Historical AF3-064–068 screenshot export loss and missing times remain disclosed and unaltered; the known five validator errors remain. No invented evidence or reruns. Upload receipt will be recorded after remote verification; a commit cannot embed its own SHA.

[Results](results.json), [evidence](evidence-index.json), [checkpoint](checkpoint.json), [validation](validation.json).
