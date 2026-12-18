# AthenaFlow V3 CUA results

Result policy: current_snapshot. Application execution is not performed by this reporting script.

| Group | Total | PASS | FAIL | BLOCKED | NOT_RUN | Evaluated pass rate | Execution coverage | Suite success fraction |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Overall | 472 | 297 | 61 | 114 | 0 | 82.96% | 75.85% | 62.92% |
| Easy | 26 | 25 | 0 | 1 | 0 | 100.00% | 96.15% | 96.15% |
| Medium | 296 | 194 | 51 | 51 | 0 | 79.18% | 82.77% | 65.54% |
| Hard | 127 | 66 | 10 | 51 | 0 | 86.84% | 59.84% | 51.97% |
| Expert | 23 | 12 | 0 | 11 | 0 | 100.00% | 52.17% | 52.17% |
| Authentication and role boundaries | 18 | 17 | 0 | 1 | 0 | 100.00% | 94.44% | 94.44% |
| Global navigation and accessibility | 20 | 19 | 0 | 1 | 0 | 100.00% | 95.00% | 95.00% |
| Registration and patient selection | 24 | 20 | 0 | 4 | 0 | 100.00% | 83.33% | 83.33% |
| Longitudinal patient chart | 14 | 9 | 3 | 2 | 0 | 75.00% | 85.71% | 64.29% |
| Scheduling and waitlist | 26 | 20 | 2 | 4 | 0 | 90.91% | 84.62% | 76.92% |
| Front desk check-in | 12 | 5 | 5 | 2 | 0 | 50.00% | 83.33% | 41.67% |
| Vitals units and clinical intake | 26 | 21 | 5 | 0 | 0 | 80.77% | 100.00% | 80.77% |
| Encounters notes and signatures | 24 | 10 | 2 | 12 | 0 | 83.33% | 50.00% | 41.67% |
| Problems and diagnoses | 12 | 12 | 0 | 0 | 0 | 100.00% | 100.00% | 100.00% |
| Medication management | 16 | 10 | 2 | 4 | 0 | 83.33% | 75.00% | 62.50% |
| Medical orders | 16 | 7 | 2 | 7 | 0 | 77.78% | 56.25% | 43.75% |
| Laboratory processing and result release | 16 | 11 | 3 | 2 | 0 | 78.57% | 87.50% | 68.75% |
| Insurance coverage and eligibility | 16 | 9 | 4 | 3 | 0 | 69.23% | 81.25% | 56.25% |
| Charge capture and coding | 16 | 9 | 1 | 6 | 0 | 90.00% | 62.50% | 56.25% |
| Claim validation and payer lifecycle | 26 | 14 | 2 | 10 | 0 | 87.50% | 61.54% | 53.85% |
| Denials and appeals | 12 | 4 | 4 | 4 | 0 | 50.00% | 66.67% | 33.33% |
| Prior authorization | 14 | 5 | 4 | 5 | 0 | 55.56% | 64.29% | 35.71% |
| Payments responsibility and receipts | 24 | 8 | 0 | 16 | 0 | 100.00% | 33.33% | 33.33% |
| Patient portal workflows | 18 | 10 | 4 | 4 | 0 | 71.43% | 77.78% | 55.56% |
| Messaging unread state and privacy | 18 | 14 | 0 | 4 | 0 | 100.00% | 77.78% | 77.78% |
| AI assistance and unsigned documentation | 24 | 12 | 5 | 7 | 0 | 70.59% | 70.83% | 50.00% |
| Clinical inbox and tasks | 10 | 9 | 0 | 1 | 0 | 100.00% | 90.00% | 90.00% |
| Analytics cohorts filters and CSV parity | 24 | 13 | 4 | 7 | 0 | 76.47% | 70.83% | 54.17% |
| Read-only interoperability through browser | 10 | 5 | 4 | 1 | 0 | 55.56% | 90.00% | 50.00% |
| Administration and safe demo management | 12 | 8 | 2 | 2 | 0 | 80.00% | 83.33% | 66.67% |
| Audit trails and readable activity | 10 | 7 | 3 | 0 | 0 | 70.00% | 100.00% | 70.00% |
| Integrated multi-role workflows | 14 | 9 | 0 | 5 | 0 | 100.00% | 64.29% | 64.29% |

First-final-outcome summary: {"total": 472, "PASS": 298, "FAIL": 61, "BLOCKED": 113, "NOT_RUN": 0, "evaluated": 359, "evaluated_pass_rate": 0.83008356545961, "execution_coverage": 0.760593220338983, "suite_success_fraction": 0.6313559322033898}

N/A means no evaluated cases, not zero performance. BLOCKED and NOT_RUN are excluded from evaluated pass rate but remain in fixed suite coverage and success denominators.

Application version segments, evidence gaps, exact model availability and actual upload status must accompany these numbers.

## Evidence and scope limitations

- Original screenshots/action files from run20261218T075212Z are unavailable after workspace replacement; original bytes were never uploaded. Current-state screenshots were newly captured. AF3-469/470 PASS outcomes carry an explicit evidence-export gap.
- All472 cases now have an outcome;114 remain BLOCKED. Schedule exhaustion is not complete behavioral validation.
- Historical evidence is retained on GitHub but was not all downloaded/reverified in this recovery. No complete all-evidence archive is claimed.
- Application source/served SHA and exact model are UNVERIFIED.
- CSV export instrumentation timed out; no CSV bytes claimed. Measured actions used screenshot-driven CUA.
