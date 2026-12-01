# Batch009 — partial interruption checkpoint

Planned AF3-147–166. Recorded147–151:2 PASS,1 FAIL,2 BLOCKED;152–166 NOT_RUN. This is not a completed20-case batch.

| Test | Status | Observation |
|---|---|---|
|AF3-147|PASS|Only Plan changed, one Save draft, reload verifies persistence and original Subjective with no signature.|
|AF3-148|FAIL|Preview matches saved SOAP but omits patient identity and recorded vitals from preview.|
|AF3-149|PASS|Visible Insert SOAP prompts template populated editable sections; Assessment-only edit persisted on reload.|
|AF3-150|BLOCKED|Required documented macro catalog/expansion could not be bound from frozen specification or visible workflow guide; scope item8 explicitly requires binding macro catalog.|
|AF3-151|BLOCKED|Copy prior signed note opened native confirm. accept timed out; follow-up dialog/state query timed out. Copy outcome unknown; Save draft was never clicked.|

147: resumed after user pause. Verified original encounter203 unsigned version2 and original146 Plan before changing Plan only and saving once. Reloaded version3, Subjective intact, unsigned. No repeated submission.

148: full preview matched current saved SOAP, but omitted patient identity and recorded vitals. Preview remained unsigned.

149: encounter205 initially InProgress, blank unsigned version1. Expanded footer Templates & copy-forward and clicked Insert SOAP prompts. Generic placeholders populated editable fields; Assessment-only marker persisted after one save/reload, version2.

150: scope item8 requires binding documented macro catalog. Source11.3 and full visible /help/ guide do not define macro identifiers/expansions. BLOCKED/ORACLE_AMBIGUITY; no invented macro or template substitution. Proposed separate amendment: define macro identifier/invocation/expected expansion. Original frozen suite unchanged.

151: source201 is Closed/Signed physician.demo Nov18 2026 02:19AM version2. Target205 is newer unsigned version2. Copy prior signed note triggered native confirm; accept timed out, follow-up query timed out, and recovery openTabs timed out after rebootstrap. No Save draft clicked. Copy application unknown; no PASS inference. Inspect current UI before any repeat. Original source content inspected read-only.

All original screenshots and actual timestamped evaluator invocations retained and SHA-256 indexed. One earlier source-page scroll timed out but next screenshot verified it moved; no duplicate write involved. Browser modal screenshot unavailable because screenshot call rejected during native confirm. Model/effort/browser version unexposed; served appSHA unverified. Historical064–068 missing timestamps/screens remain disclosed. No app code, DOM, Playwright, Selenium or application API access.

[Checkpoint](checkpoint.json), [results](results.json), [evidence](evidence-index.json), [interruption](browser-interruption.json), [validation](validation.json).

## Continuation after user cancelled151

Chrome recovered. Read-only inspection205 showed original149 template and marker, unsigned version2, no copied201 text. Recovery screenshots and actions: [recovery151](recovery151/recovery.json). No repeat Copy or Save.151 remains BLOCKED because automatic native acceptance is still unavailable.

152 PASS: fixture appointment314 progressed CheckedIn→Roomed→InProgress via assigned physician UI; encounter206 initially unsigned version1 blank SOAP. Subjective-only incomplete draft saved once; reload shows DocumentationPending version2, appointment separately InProgress.

153 FAIL: complete seed181 SOAP, diagnosisE11.9, completed LipidPanel and three review indicators verified. Checked acknowledgment and saved once without content change; version2 stillDocumentationPending. No Ready for Sign-off transition exposed. Clinical inbox JamieElm Sign encounter note Open.

154 BLOCKED: encounter206 missing Objective Assessment Plan (also diagnosis/intake/vitals absent, disclosed). Reviewed checkbox checked and Sign saved note clicked once. Native confirm appears before application response. No accept invoked; no application validation/signature result claimed. Await dialog dismissal; next untouched155.

Current counts:120 PASS,17 FAIL,21 BLOCKED,314 NOT_RUN. Batch009 remains incomplete:147–154 recorded,155–166 NOT_RUN.
