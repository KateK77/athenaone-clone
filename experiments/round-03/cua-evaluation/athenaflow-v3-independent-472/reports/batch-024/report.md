# Batch024 partial checkpoint

Seven final outcomes:5 PASS,2 FAIL. AF3-459 interrupted and remains NOT_RUN. Current suite:288 PASS,61 FAIL,108 BLOCKED,15 NOT_RUN (457/472 final outcomes). Batch024 is not complete.

90 original JPEG screenshots; 113 actual invocation records in8 authored action logs. Served commit UNVERIFIED.

| Test | Outcome | Observation |
| --- | --- | --- |
| AF3-452 | PASS | Active eligibility verification dated Dec01 12:19AM by frontdesk.demo is readable; prior Verification Error remains separately dated12:18AM. Activity uses named Synthetic eligibility verified events and Status:Active/Verification Error, without raw JSON. |
| AF3-453 | PASS | Patient responsibility confirmed lists billing.demo, Dec15 8:24PM, Amount:$75.00. Separate Payment history contains $10.00 insurance receipt; outstanding $200 and responsibility$75 are distinct. |
| AF3-454 | PASS | Signed note and audit28 both identify physician.demo, Nov18 2026 02:19AM, Version2, ClinicalNote201. Note signed event is separate from Nov18 02:14AM Note draft saved; later signed addendum is separately labeled. |
| AF3-455 | FAIL | Audit list exposes only free-text search and sort. admin.demo returns zero although baseline contains its events; updated returns mixed admin/physician rows. No independent actor/action filters exist. Clear removes the sole search and restores mixed actors; there is no actor scope to retain while clearing action. |
| AF3-456 | PASS | Patient Jamie Alder directly visits staff-observed audit list and audit28 URLs; both deny access without staff events or other-patient metadata. Denial pages provide no audit export control; no export endpoint was advertised or guessed. Verified exposed UI/GET boundary only. |
| AF3-457 | FAIL | Literal value persists in preferred-name input, but chart/history and new Patient207 update audit contain no value (No additional details); required activity-value text rendering is absent. No executable-markup behavior claimed. Update audit renders readable actor/time/entity without template failure; missing field-level history prevents required rendering coverage. |
| AF3-458 | PASS | Check-in shows Copay:$25, eligibility Status:Active, claim validation named transitions/no validation errors, note event Version:2; inspected representative ordinary histories contain no raw dict/JSON/empty-array dumps. Each representative event retains actor/time and meaningful copay/status/version context. This is sampled UI coverage, not a global assertion about every event. |
| AF3-459 | NOT_RUN | New patient208, appointment319, encounter208 and policy209 remain linked across frontdesk/nurse/physician sessions. Physician sees sameMRN, intake and fullvitals. Vitals survive nurse→physician switch; completeSOAP saved Version2. Subsequent session persistence after signing could not be observed because native-confirm handling and browser connection timed out. Sign saved note clicked once; confirm identified, accept timed out, subsequent state query and reconnect/tab inventory timed out. Final signature/closure/audit are UNKNOWN; do not repeat signing or recreate records without checking state. |

## Resume without duplicate writes

AF3-459 created patient208 (AF3R052006 Visit459, AF-3643F4DB4C), appointment319, encounter208, insurance209. Front desk registered/scheduled/checked in; nurse saved intake/vitals and roomed; physician started, added primary I10, saved complete SOAP Version2. Sign clicked once; native confirm acceptance timed out and later state reads failed. Signature/closure UNKNOWN. Inspect dialog and encounter208 before any repeat. Do not recreate these records. Resume459, then460–471, then472 and447 last.

AF3-457 literal preferred name persists in input but is absent from activity value rendering; this is missing audit context, not observed markup execution. AF3-456 tested exposed GET/UI boundary; no undisclosed export/POST endpoints inferred.

All prior attempts and unrelated rows preserved. Historical393–401 missing originals remain disclosed. No app code/configuration changed. Temporary viewport reset and handoff marking unavailable after connection outage.

[Results](results.json) · [Evidence](evidence_index.json) · [Recovery](recovery.json) · [Statistics](../current/summary.md)
