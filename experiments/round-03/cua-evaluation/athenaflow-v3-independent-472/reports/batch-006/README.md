# Batch 006 — twenty frozen cases attempted

AF3-085–104: 12 PASS, 4 FAIL, 4 BLOCKED. All20 have recorded outcomes; BLOCKED criteria remain unexecuted and are not passes. Next new case AF3-105.

| Test | Status | Observation |
|---|---|---|
| AF3-085 | PASS | Second adjacent provider card opens correct distinct appointment detail. |
| AF3-086 | PASS | Same-provider10:15–10:45 overlap rejected; existing10:00–10:30 fixture unchanged. |
| AF3-087 | PASS | 10:30–11:00 adjacent booking accepted without false overlap after verified10:00–10:30 booking. |
| AF3-088 | PASS | Fresh appointments for distinct patients and two providers at identical12:00 persist independently. |
| AF3-089 | PASS | 18:00–18:30 wholly outside configured08–17 rejected with explicit availability message; no persisted marker and unchangeddaycount. |
| AF3-090 | PASS | Rescheduled existing future appointment 310 through front-desk UI; verified old and new calendar dates and persisted identity/history. |
| AF3-091 | BLOCKED | Cancellation attempt reached native Chrome confirm; CUA click timed out, dialog type confirm was observed, documented accept timed out, and subsequent browser recovery timed out. Post-cancellation state not observed. Manual unblock requested; preserve attempt and inspect actual state before resuming. |
| AF3-092 | PASS | Confirmed a verified Scheduled appointment through visible front-desk action and reloaded details. |
| AF3-093 | PASS | Marked independently verified Confirmed appointment Arrived and reloaded front-desk appointment list. |
| AF3-094 | PASS | Past Scheduled appointment changed to No Show via offered front-desk action and persisted after reload. |
| AF3-095 | BLOCKED | Could not bind a verified Cancelled appointment through available front-desk UI; creation remains affected by AF3-091 native-confirm blocker. Invalid transition criteria were not exercised. |
| AF3-096 | BLOCKED | No Completed appointment with required checkout history/details was bound in current front-desk scope; Completed search returned0 while In Progress positive control returned matching appointments. |
| AF3-097 | FAIL | Admin-configured 25-minute appointment type did not change front-desk default30; saved appointment also retained30. |
| AF3-098 | PASS | Waitlist preferences persist after reload and the new entry appears in the list. |
| AF3-099 | FAIL | The available matching action immediately books a slot; no available-slot match is offered for review before booking. |
| AF3-100 | PASS | The combined waitlist action creates an explicitly simulated notification task with Open status and the matching appointment reference. |
| AF3-101 | BLOCKED | No Notified yet-unbooked waitlist entry can be bound. All seven entries are Waiting or Booked; the available action combines notification with immediate booking and edit has no status field. |
| AF3-102 | PASS | The explicit Apply control submits selected date and filters; resulting heading and calendar agree. |
| AF3-103 | FAIL | Check-in identity surface shows the patient's name but omits MRN and DOB required for identification. |
| AF3-104 | FAIL | Check-in provides only a Demographics checkbox, with no phone editor or demographics navigation; a phone correction cannot be made during this step. |

AF3-091 native confirmation timeout is preserved. Recovery confirmed no dialog and appointment310 still Scheduled after fresh Front Desk login; editing does not expose a cancellation status alternative. The recovery folder is evidence of inspection only, not a second adjudicated attempt. Native-confirm automation is not proven fixed. AF3-095 lacks a Cancelled fixture, AF3-096 lacks a Completed checkout fixture, and AF3-101 lacks a Notified unbooked waitlist fixture.

New application failures: AF3-097 configured25-minute type still defaults to30 when booked; AF3-099 matching action books immediately without offering available matches; AF3-103 check-in omits MRN/DOB; AF3-104 check-in offers no phone editor and cannot save the demographic step alone. AF3-100 notification evidence is a separate explicitly simulated task229 linked to appointment313; waitlist history itself only records booking. AF3-102 JavaScript-disabled behavior remains unverified.

Original Chrome screenshot bytes and timestamped actual CUA invocation logs are retained and SHA-256 indexed. Logs are evaluator-authored tool traces, not native browser event exports. Only permitted UI interactions changed synthetic fixtures; no application code/API/DOM/Playwright was used. Frozen472 definitions and hashes remain unchanged. Served application commit, browser version, model and effort remain unverified/unexposed.

Historical AF3-064–068 original screenshot export loss and missing attempt times remain disclosed. Their recovered outcomes are retained without invented evidence or re-execution. The results validator therefore retains its known five timestamp failures.

[Results](results.json), [evidence index](evidence-index.json), [recovery](recovery-20261130T2135Z.json), [checkpoint](checkpoint.json). Upload confirmation is recorded in the next ledger receipt because a commit cannot contain its own SHA.
