# Batch 005 — recovered partial results

65 PASS,1 FAIL,9 BLOCKED,397 NOT_RUN overall; evaluated pass rate65/66=98.48%,coverage66/472=13.98%. Batch partial:4 PASS,1 FAIL,AF3-069 interrupted NOT_RUN.

Original screenshots were observed during actual Chrome CUA in this conversation. Their exported files were lost after an execution environment restart, before upload completed. This report preserves the genuine prior outcomes as recovered text, discloses the evidence gap, and does not represent a new test run or a complete evidence archive.

| Test | Result | Observation |
| --- | --- | --- |
| AF3-064 | FAIL | Patient201 Iteration Check has encounters201/202. Chart Encounters tab displays ID/name/status but no visit dates or per-encounter providers. Both links opened the selected encounters. Global workqueue showed Nov18 and Nov25 dates. |
| AF3-065 | PASS | Existing AF3-065-MED and AF3-065-SURG markers in patient202 survived separate category reloads. Earlier add/save actions unavailable; no duplicate created. |
| AF3-066 | PASS | Existing AF3-066-FAMILY retained; Social baseline empty. Created history404 AF3-066-SOCIAL via UI. Separate reloads retained both categories without overwrite. |
| AF3-067 | PASS | Created allergy41 Penicillin / Rash - AF3-067 synthetic / Mild for patient202. Reload retained data; encounter203 displayed the same new allergy. |
| AF3-068 | PASS | Changed allergy41 severity Mild to Moderate. Reopened/reloaded list retained edit. Jamie Elm/Cedar/Alder comparison rows remained Penicillin / Reported rash / Moderate. |
| AF3-069 | NOT_RUN | Patient201 existing discontinued DemoMed observed. Created draft medication302 AF3-069 DemoMed active synthetic. Sign prescription click timed out; getJsDialog reported confirm; accept timed out; screenshot and reconnect tab inventory timed out. No final status observed. |

Resume AF3-069 by inspecting medication302 and any pending confirmation before repeating a write. Do not rerun064-068. Frozen benchmark and all prior results unchanged. Original write evidence for065 and family portion066 was already missing; resumed persistence was directly observed. Native trace export unavailable; served SHA and actual model/effort unverified. Current Chrome tab inventory still times out after reconnection.

[Recovery record](../recovery-20261130-environment-restart.json)

Recovery metadata validation: exact timestamps were not recovered for all outcomes, so the result validator reports missing attempt/time metadata. Those fields remain null; no timestamps were invented. Frozen suite hashes remain valid.
