# AthenaFlow V3 CUA evaluation — partial

Frozen suite: AthenaFlow-V3-Independent-CUA-472 v1.0.0. All 472 cases and frozen hashes retained; application code unchanged.

Source main: 2723877e8f52afe06c248ce21af5a5dcac4f059e. Target observed: http://127.0.0.1:18310/. Served SHA UNVERIFIED. Chrome screenshot-driven CUA; no Playwright, API testing or paid model API calls.

Pilot processed: 6 PASS, 0 FAIL, 4 BLOCKED. Batch 002: 19 PASS, 0 FAIL, 1 BLOCKED. Full suite: 25 PASS, 0 FAIL, 5 BLOCKED, 442 NOT_RUN. Evaluated pass rate 25/25=100%; execution coverage and suite success fraction 25/472=5.30%. This is an incomplete 472-case evaluation.

Blocked: AF3-039 entered-MRN oracle ambiguity; AF3-261 missing-diagnosis fixture unavailable; AF3-376 native confirmation control timeout; AF3-314 no portal account for the observed positive-balance/unconfirmed-responsibility fixture. AF3-015 cannot observe mandatory server-side signing denial through the permitted UI. These are not application failures. All interrupted attempts retained.

Next: AF3-023, then immutable schedule in batches of20. Do not rerun PASS/FAIL. Original screenshots and authored timestamped logs retained; native trace export unavailable. AF3-004 reconciliation record is not a new execution.

[Current results](results/results.json), [attempts](results/attempts.json), [pilot outcomes](reports/batch-001/pilot_completed.json), [statistics](reports/current/summary.md), [environment](results/environment.json), [checkpoint](results/checkpoint.json), [evidence](results/evidence_index.json), [upload ledger](results/upload_ledger.json).

Branch remains unmerged: evaluation/athenaflow-v3-independent-cua-472.

Batch 002 limitations: Back displayed cached chart before reload enforced login (AF3-012); foreign chart denial exposed Django DEBUG route patterns without foreign clinical data (AF3-016); department context checked via schedule filter (AF3-021).
