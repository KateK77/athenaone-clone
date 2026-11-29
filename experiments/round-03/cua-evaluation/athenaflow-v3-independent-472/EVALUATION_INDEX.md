# AthenaFlow V3 CUA evaluation — partial

Frozen suite: AthenaFlow-V3-Independent-CUA-472 v1.0.0. All 472 cases and frozen hashes retained; application code unchanged.

Source main: 2723877e8f52afe06c248ce21af5a5dcac4f059e. Target observed: http://127.0.0.1:18310/. Served SHA UNVERIFIED. Chrome screenshot-driven CUA; no Playwright, API testing or paid model API calls.

Pilot processed: 6 PASS, 0 FAIL, 4 BLOCKED. Full suite: 6 PASS, 0 FAIL, 4 BLOCKED, 462 NOT_RUN. Evaluated pass rate 6/6=100%; execution coverage and suite success fraction 6/472=1.27%. This is an incomplete 472-case evaluation.

Blocked: AF3-039 entered-MRN oracle ambiguity; AF3-261 missing-diagnosis fixture unavailable; AF3-376 native confirmation control timeout; AF3-314 no portal account for the observed positive-balance/unconfirmed-responsibility fixture. These are not application failures. All interrupted attempts retained.

Next: AF3-001, then immutable schedule in batches of20. Do not rerun PASS/FAIL. Original screenshots and authored timestamped logs retained; native trace export unavailable. AF3-004 reconciliation record is not a new execution.

[Current results](results/results.json), [attempts](results/attempts.json), [pilot outcomes](reports/batch-001/pilot_completed.json), [statistics](reports/current/summary.md), [environment](results/environment.json), [checkpoint](results/checkpoint.json), [evidence](results/evidence_index.json), [upload ledger](results/upload_ledger.json).

Branch remains unmerged: evaluation/athenaflow-v3-independent-cua-472.
