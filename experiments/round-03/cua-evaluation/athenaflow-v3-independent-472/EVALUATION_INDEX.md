# AthenaFlow V3 CUA evaluation — partial

Frozen suite: AthenaFlow-V3-Independent-CUA-472 v1.0.0. All 472 cases and original hashes retained. Application source unchanged.

Target: http://127.0.0.1:18310/. Source main: 2723877e8f52afe06c248ce21af5a5dcac4f059e; served SHA UNVERIFIED. Chrome screenshot-driven CUA, no Playwright/API testing/extra paid model API calls.

Pilot: 6 PASS, 4 BLOCKED. Batch 002: 19 PASS, 1 BLOCKED. Batch 003: 18 PASS, 2 BLOCKED. Batch 004: 18 PASS, 2 BLOCKED. Total: 61 PASS, 0 FAIL, 9 BLOCKED, 402 NOT_RUN. Evaluated pass rate 61/61=100%; scored execution coverage 61/472=12.92%. This is an incomplete evaluation, not a 100% suite pass.

Blocked: AF3-015 server signing denial unobservable through permitted UI; AF3-036 native confirmation control timeout; AF3-039/042 entered-MRN oracle ambiguity; AF3-261 missing-diagnosis fixture unavailable; AF3-314 no suitable portal positive-balance fixture; AF3-376 native confirmation timeout; AF3-061/062 frozen role/oracle conflicts. These are not application failures. Interrupted attempts remain preserved.

Next: AF3-064, then the immutable schedule in batches of 20. Do not rerun completed PASS/FAIL. Screenshot originals and authored timestamped invocation logs are retained; native trace export unavailable. Model/reasoning configuration and served version remain unexposed.

[Results](results/results.json), [attempts](results/attempts.json), [batch 004](reports/batch-004/README.md), [statistics](reports/current/summary.md), [environment](results/environment.json), [checkpoint](results/checkpoint.json), [evidence](results/evidence_index.json), [upload ledger](results/upload_ledger.json).

Limitations: Back displayed a cached chart before reload enforced login (AF3-012); foreign chart denial exposed DEBUG routes without foreign clinical data (AF3-016); department context used schedule filter (AF3-021). Generic UX cases record actual frontdesk/billing roles where used. AF3-043 used system-assigned MRN registration and observed duplicate name/DOB rejection. AF3-036 later recovery showed appointment305 unchanged; BLOCKED was not converted to PASS.

Branch remains unmerged: evaluation/athenaflow-v3-independent-cua-472.
