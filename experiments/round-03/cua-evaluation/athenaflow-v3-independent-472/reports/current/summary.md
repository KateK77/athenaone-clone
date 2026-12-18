# Current AthenaFlow V3 CUA results

472 cases: 300 PASS, 61 FAIL, 111 BLOCKED, 0 NOT_RUN.

Evaluated pass rate: 83.10%; execution coverage: 76.48%; suite success fraction: 63.56%.

| by_module | PASS | FAIL | BLOCKED | NOT_RUN |
| --- | --- | --- | --- | --- |
| Authentication and role boundaries | 17 | 0 | 1 | 0 |
| Global navigation and accessibility | 19 | 0 | 1 | 0 |
| Registration and patient selection | 20 | 0 | 4 | 0 |
| Longitudinal patient chart | 9 | 3 | 2 | 0 |
| Scheduling and waitlist | 21 | 2 | 3 | 0 |
| Front desk check-in | 5 | 5 | 2 | 0 |
| Vitals units and clinical intake | 21 | 5 | 0 | 0 |
| Encounters notes and signatures | 12 | 2 | 10 | 0 |
| Problems and diagnoses | 12 | 0 | 0 | 0 |
| Medication management | 10 | 2 | 4 | 0 |
| Medical orders | 7 | 2 | 7 | 0 |
| Laboratory processing and result release | 11 | 3 | 2 | 0 |
| Insurance coverage and eligibility | 9 | 4 | 3 | 0 |
| Charge capture and coding | 9 | 1 | 6 | 0 |
| Claim validation and payer lifecycle | 14 | 2 | 10 | 0 |
| Denials and appeals | 4 | 4 | 4 | 0 |
| Prior authorization | 5 | 4 | 5 | 0 |
| Payments responsibility and receipts | 8 | 0 | 16 | 0 |
| Patient portal workflows | 10 | 4 | 4 | 0 |
| Messaging unread state and privacy | 14 | 0 | 4 | 0 |
| AI assistance and unsigned documentation | 12 | 5 | 7 | 0 |
| Clinical inbox and tasks | 9 | 0 | 1 | 0 |
| Analytics cohorts filters and CSV parity | 13 | 4 | 7 | 0 |
| Read-only interoperability through browser | 5 | 4 | 1 | 0 |
| Administration and safe demo management | 8 | 2 | 2 | 0 |
| Audit trails and readable activity | 7 | 3 | 0 | 0 |
| Integrated multi-role workflows | 9 | 0 | 5 | 0 |

| by_difficulty | PASS | FAIL | BLOCKED | NOT_RUN |
| --- | --- | --- | --- | --- |
| Easy | 25 | 0 | 1 | 0 |
| Medium | 195 | 51 | 50 | 0 |
| Hard | 68 | 10 | 49 | 0 |
| Expert | 12 | 0 | 11 | 0 |

First-final statistics are preserved separately in summary.json. Current outcomes include retries.

- Statistics reflect supplied ledgers, not independent verification of screenshots or execution.
- UNVERIFIED commit/model fields must remain disclosed.
- Original screenshots/action files from run20261218T075212Z are unavailable after workspace replacement; original bytes were never uploaded. Current-state screenshots were newly captured. AF3-469/470 PASS outcomes carry an explicit evidence-export gap.
- Historical evidence is retained on GitHub but was not all downloaded/reverified in this recovery. No complete all-evidence archive is claimed.
- Application source/served SHA and exact model are UNVERIFIED.
- CSV export instrumentation timed out; no CSV bytes claimed. Measured actions used screenshot-driven CUA.
- 111 cases remain BLOCKED; no untouched cases. Schedule exhaustion is not full validation.
- Latest AF3-471 ordinary CSV click was blocked by Chrome ERR_BLOCKED_BY_CLIENT. No CSV bytes obtained.
