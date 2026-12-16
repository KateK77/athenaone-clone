# AthenaFlow V3 independent CUA evaluation

472 frozen cases: 220 PASS, 43 FAIL, 87 BLOCKED, 122 NOT_RUN. 350/472 recorded (including BLOCKED); execution coverage 55.72%; evaluated pass rate 83.65%. Suite incomplete. Batch018 AF3-329–348 complete: 9 PASS, 4 FAIL, 7 BLOCKED. Next AF3-349, batch019; AF3-351 already recorded during pilot.

Connected Chrome screenshot CUA; application and frozen cases unchanged. Served SHA UNVERIFIED. Historical evidence-export gaps preserved. AF3-336 native confirmation tool failed; AF3-337 no historical cancellation action; AF3-338 pre-check-in state missing; AF3-342 renewal comment input absent despite correct Open task and no signed prescription; AF3-343 no patient renewal history; AF3-347 no empty linked patient account. AF3-348 detail/edit denied and authorized record unchanged.

Original evidence format: previous 25 .png-named screenshot exports actually JPEG bytes; existing paths, bytes and hashes unchanged. Segment2 21 original JPEG screenshots; segment3 59. No reconstructed screenshots.

[Results](results/results.json) · [Attempts](results/attempts.json) · [Batch018 complete report](reports/batch-018/report.json) · [Checkpoint](results/checkpoint.json) · [Upload ledger](results/upload_ledger.json)

Schema validation: New 10 result rows conform to frozen result item schema; all 59 new screenshot bytes and action-log paths verified locally. Whole historical 472-row snapshot retains 685 pre-existing missing evidence kind fields affecting 70 earlier case IDs (legacy type field instead). Same errors before/after, no new errors; no prior outcomes or evidence references rewritten. Full snapshot schema validation therefore NOT clean.
