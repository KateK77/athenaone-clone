# Batch009 — twenty frozen case records

AF3-147–166:7 PASS,2 FAIL,11 BLOCKED. NextAF3-167. A BLOCKED preflight is not a completed measured test.

| Test | Status | Observation |
|---|---|---|
| AF3-147 | PASS | Only Plan changed, one Save draft, reload verifies persistence and original Subjective with no signature. |
| AF3-148 | FAIL | Preview matches saved SOAP but omits patient identity and recorded vitals from preview. |
| AF3-149 | PASS | Visible Insert SOAP prompts template populated editable sections; Assessment-only edit persisted on reload. |
| AF3-150 | BLOCKED | Required documented macro catalog/expansion could not be bound from frozen specification or visible workflow guide; scope item8 explicitly requires binding macro catalog. |
| AF3-151 | BLOCKED | Copy prior signed note opened native confirm. accept timed out; follow-up dialog/state query timed out. Copy outcome unknown; Save draft was never clicked. |
| AF3-152 | PASS | Incomplete Subjective-only draft saved from verified InProgress encounter; Documentation Pending persists after reload separately from appointment InProgress. |
| AF3-153 | FAIL | Complete reviewed draft exposes Save draft and Sign saved note but no Ready for Sign-off transition; save retains Documentation Pending. Unsigned-note workqueue entry present. |
| AF3-154 | BLOCKED | Sign saved note triggered native confirm before application validation could be observed. Known automatic-confirm failure remains; no accept or second Sign click attempted. |
| AF3-155 | BLOCKED | Preflight only. Required Sign saved note uses the native-confirm path that remains unavailable after AF3-154. No Sign, acknowledgment, Save or edit was attempted in155; no missing-diagnosis validation outcome inferred. |
| AF3-156 | BLOCKED | No documented order status that blocks sign-off could be bound. Frozen description_v3 11.4 requires order-status validation but defines no blocking status; full visible workflow guide only instructs placing/signing orders. FIXTURES forbids inferring missing policy. No signing or order changes attempted. |
| AF3-157 | BLOCKED | Step1 observed required checkbox validation; step2 completed acknowledgment. Step3 acknowledged-sign retry deferred because native-confirm operation failure observed154 remains unresolved. Do not infer C2 from C1. |
| AF3-158 | BLOCKED | Preflight only; explicit signing is required but native-confirm acceptance remains unavailable (151/154 environment evidence). No Sign action in158; no signing details/persistence conclusion. |
| AF3-159 | BLOCKED | Frozen prerequisite requires edit-page URL recorded before signing. Candidate201 was signedNov18, already signed before this benchmark's first observation; saved history has no verified pre-sign edit URL for this signed record. Native-confirm blocker prevents constructing a new signed fixture with captured pre-sign URL. No substitute prerequisite or silent edit attempted. |
| AF3-160 | PASS | One Sign addendum activation succeeded; reload retains original signedSOAP/version2 and separately signed correction with author/time. |
| AF3-161 | BLOCKED | All18 records on one-page physician encounter queue inspected; observed Closed or DocumentationPending records, no Signed-but-open candidate. Known201 is alreadyClosed. Creating a newly signed candidate requires unresolved native-confirm signing operation. No Close performed. |
| AF3-162 | BLOCKED | Closed signed candidate201 verified but no prior draft-edit URL for that record in saved evidence; route was first observed alreadyClosed. A current detail URL is not substituted for a verified prior draft edit URL. Newly signed/closed fixture construction blocked by native-confirm limitation. |
| AF3-163 | PASS | Two deliberate draft saves v2to3to4; reload matches second marker, history retains first marker asversion3 with physician.demo/time. |
| AF3-164 | BLOCKED | Current assigned physician queue Scheduled filter returns No matching records. No Scheduled encounter containing an authored draft bound. Existing authored drafts are DocumentationPending; earlier UI saves transition tothatstate. Cannot alter fixtures throughAPI/source or reset lifecycle tosimulate prerequisite. |
| AF3-165 | PASS | Created one curatedE11.9 Active longitudinalproblem withmarker note, encounterblank. Afterreload login interruption, samephysician restored and exactcreatedrecord reopened; allvaluespersist. No repeatSave. |
| AF3-166 | PASS | AppendedAF166note toexistingactiveproblem202; oneSave,reloadretainsnewnote+oldnote; identity unchanged. Separately comparedunrelatedproblem201 fullfields andhistoryunchanged. |

## Evidence and limitations

147 singlePlanedit retained otherSOAP;149 inserted template then editedAssessment;152 firstdraftSave movedInProgress toDocumentationPending whileappointment stayedInProgress.148 Preview omittedpatientcontext;153 noReadyforSign-offtransition wasexposed.

150 macro catalog oracle missing.156 exactblockingorderstatus undefined; proposedclarification is separate and unapplied.159 and162 lack verified prior draft-edit URL for historicallysignedcandidate201; no guessedURLsubstitution.161 all18 physicianqueue records inspected, noSigned-openfixture.164 Scheduledfilter returnednomatches, requiredScheduled-authoreddraft unavailable. These blockers are not applicationPASS/FAIL.

151 CopypriorSigned nativeconfirm acceptance timedout. UserlaterCancel; recovery151proved205v2templateunchanged.154 Signsavednote nativeconfirm beforevalidation; aftertakeover userreportednodialog, subsequent206v2unsignedscreenshot. Howdialogclearedunconfirmed. Recovery154 storedscreenshot is croppedviewport, previousfullscreenshot alsoobservedunsigned.155/158 preflightonly, noSign;157 uncheckedSign producedrequiredcheckbox validation, thencheckedbox butdidnotretry native-confirmSign. Knownenvironmentblock notsilentlyconvertedtoapplicationfailure. Originalattemptsretained.

160 oneSignaddendum viafocusedbuttonEnter completed; reloadretainsoriginalSOAP/signaturev2 plusdistinctphysician.demo correctionNov30 7:09PM.163 twoSaveactions producev3firstmarker/v4secondmarker; currentv4andhistoryv3/authorverified.165 createdproblem203E11.9Active forpatient202 noencounter; reload unexpectedlyredirectedlogin, recoveredpublicdemophysician andreopenedrecordwithoutrepeatingSave.166 onlyappendednote toproblem202 forpatient201, originalAF076note retained; unrelatedproblem201fullfields/activityhistoryunchanged.

All472 frozen definitions unchanged. Original PNGs and genuine timestamped CUAinvocation records hashed. Actionlogs are evaluator-authored invocation traces, notnativebrowser eventexports. Screenshot/scrolltimeouterrors retained whereavailable; subsequentstate checked. No appsource/API/DOM/Playwright/Selenium used. ServedapplicationSHA/model/effort/browserversionunverified/unexposed. Historical064–068 missingoriginalscreens/times remain; validator retains exactlyfiveknownerrors.

[Results](results.json) · [Evidence](evidence-index.json) · [Checkpoint](checkpoint.json) · [Validation](validation.json). Uploadreceipt followsremoteverification; commitcannotcontainitsownSHA.
