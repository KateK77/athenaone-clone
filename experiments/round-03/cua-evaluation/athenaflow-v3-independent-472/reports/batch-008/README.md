# Batch008 — twenty frozen cases attempted

AF3-126–145:17 PASS,2 FAIL,1 BLOCKED. Next147;146 historical PASS skipped.

| Test | Status | Observation |
|---|---|---|
| AF3-126 | PASS | Three-decimal inputs normalize to at most two displayed decimals and persist after save/reload without rejection. |
| AF3-127 | PASS | Single required-field error preserves cm/lb units and valid measurements; correction saves those measurements. |
| AF3-128 | PASS | Required-field error preserves original measurements; subsequent metric conversion and corrected save/reload retain consistent values. |
| AF3-129 | PASS | Both zero and negative height submissions are rejected with a labeled height range validation. |
| AF3-130 | PASS | Zero and negative weight were rejected with field validation; latest saved valid BMI was unchanged. |
| AF3-131 | PASS | Both pain endpoints accepted and visibly saved as 0/10 and 10/10. |
| AF3-132 | PASS | Pain 11 rejected by inline validation; pain -1 blocked by Chrome lower-bound validation. Saved pain remains 10/10. |
| AF3-133 | PASS | Fresh intake labels all requested units adjacent to corresponding fields. |
| AF3-134 | PASS | Exact frozen complete set persisted on encounter and refreshed chart Vitals history. |
| AF3-135 | FAIL | Chronological vital history shows measurement and timestamp but omits acting nurse author; linked encounter likewise has no vital author attribution. |
| AF3-136 | PASS | Historical 170 cm / 70 kg row retains metric units; view path does not reinterpret using new-form defaults. |
| AF3-137 | PASS | Unique nurse complaint and observation are visible to physician in the same encounter; intake form explains its purpose. |
| AF3-138 | PASS | Medication, allergy and history review indicators persisted separately after save/reload; compared clinical records remained unchanged. |
| AF3-139 | FAIL | Required screening items are absent from the complete clinical intake form; frozen answer-entry workflow cannot be performed. |
| AF3-140 | PASS | Medical assistant recorded intake and Roomed appointment; no Start action offered and physician view remains Scheduled. |
| AF3-141 | PASS | Assigned physician can access patient clinical context and documentation with clear identity. |
| AF3-142 | PASS | Physician encounter separately labels appointment Roomed and documentation Scheduled, with unsigned draft indication. |
| AF3-143 | PASS | Assigned physician transitions Roomed appointment and Scheduled encounter to In Progress, with physician actor history. |
| AF3-144 | PASS | Unassigned physician cannot access known encounter/appointment Start path; authorized postcheck confirms assignment and initial states unchanged. |
| AF3-145 | BLOCKED | Frozen acting_roles=[physician] contradicts admin-account precondition and administrator-specific title/criteria. No actor-priority rule resolves this; original definition retained. |

FAIL135: new vital history records timestamp but omits author; linked encounter also provides no vital-author attribution. FAIL139: complete intake lacks required screening questions/answer controls; no invented questions or substitution of free text/review checkboxes. Downstream screening-set visibility remains unobserved.

BLOCKED145: frozen acting_roles lists physician, while precondition/title/criteria require administrator. SCOPE_AND_ASSUMPTIONS item8 requires ORACLE_AMBIGUITY for verdict-affecting ambiguity. No administrator start attempted; original definition unchanged. Proposed separately versioned amendment: align acting_roles with administrator.

126–134: precision, unit retention after validation, nonpositive height/weight, pain boundaries, labels and complete-set persistence. Pain11 returned server upper-bound message; -1 triggered native Chrome lower-bound tooltip while stale upper-bound inline text remained. Intermediate screenshots/uncertain responses were retained and not independently used as completion proof.130 screenshot07 filename suggests unchanged BMI but actually contains intermediate form; decisive baseline comparison uses01 and10.

136 historical170cm/70kg retained metric meaning. Conditional Save-if-applicable not used because inspected historical path is read-only and intake creates a blank new measurement.137 nurse markers transferred to physician.138 seeded Jamie Elm patient181/encounter181 had all review flags already checked; nurse inspected meds/allergy/medical history and reaffirmed flags, then saved/reloaded. This proves reaffirmation/persistence, not first-ever review transition. Required complete vitals appended same values as baseline. Two Active meds, penicillin allergy and medical-history text remained unchanged.

140 assistant recorded intake, changed appointment308 to Roomed, and could not see Start. Physician view retained Scheduled.141 physician clinical context and documentation accessible.142 labels distinct.143 assigned physician Alex Morgan started308; appointment and encounter205 InProgress, history physician.demo Nov30 06:03PM.144 assistant prepared Maya Sterling appointment306 Roomed at06:07PM, encounter204Scheduled; unassigned Alex received404 on both known URLs. Authorized postcheck preserved Maya assignment and states. This is UI denial evidence, not crafted HTTP-request testing.

All472 frozen definitions unchanged. Original screenshot bytes and actual timestamped CUA invocation traces are SHA-256 indexed; traces are evaluator-authored invocations, not native browser event export. No API/DOM/Playwright/Selenium or app source changes. Served applicationSHA/browser version/model/effort remain unverified or unexposed. Historical064–068 original screenshot loss and missing times remain disclosed; exactly five known validator errors retained.

[Results](results.json), [evidence](evidence-index.json), [checkpoint](checkpoint.json), [validation](validation.json). Upload receipt follows remote verification; a commit cannot include its own SHA.
