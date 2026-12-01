# Batch010 — frozen AF3-167–186

15 PASS, 2 FAIL, 3 BLOCKED. Next AF3-187. BLOCKED preflight is not completed measured execution.

| Test | Status | Observation |
| --- | --- | --- |
| AF3-167 | PASS | Selected Resolved through the status editor, saved once, reloaded and reopened original record from the Resolved list. Original note and creation history remain. |
| AF3-168 | PASS | Changed original resolved problem203 to Active through status edit and saved once. Reload retains Active and prior history; patient chart has one E11.9 problem, no duplicate. |
| AF3-169 | PASS | Created one curatedI10 diagnosis explicitly associated to newerENC205; reopening205showsI10, olderENC202 retains only preexistingE11.9. |
| AF3-170 | PASS | Read explanatory text, changed uncheckedPrimary tochecked, oneSave, reloadshowsPrimaryYes on same diagnosis. |
| AF3-171 | PASS | Verified PrimaryYes, unchecked, saved once, and reloaded. ExplicitPrimaryNo persists; priorchecked state didnotreturn. |
| AF3-172 | PASS | Missing code submission produced native required-selection error while Primary stayedchecked. SelectedcuratedE11.9 andsaved; resultingdiagnosis205 hasPrimaryYes. |
| AF3-173 | PASS | After verifying one primary and two secondary diagnoses, added two separate secondary records, saved each once, reopened encounter and verified all five entries plus primary designation. |
| AF3-174 | PASS | Native catalog type-ahead selection R53.83 Other fatigue matched saved diagnosis; help explicitly describes terminology catalogs as small curated examples. |
| AF3-175 | PASS | Saved laboratory order202 with selected secondaryI10; reopened detail retainsI10 andENC206, not firstE11.9. |
| AF3-176 | PASS | A scoped form hides B diagnosis; observed B form with B diagnosis then changed to A was rejected on Save. A/B diagnoses intact. |
| AF3-177 | PASS | Active medication271 displays requested clinical fields and correctJamieElm association. |
| AF3-178 | FAIL | Required medication catalog search/strength selection is not available in observed New Medications workflow; known medication entry only available as free text. |
| AF3-179 | BLOCKED | Frozen precondition requires a curated medication; observed medication workflow has no catalog selection/search. Existing free-text medication is not evidence of catalog membership. |
| AF3-180 | FAIL | Evaluator attempted replace30with60 but Control+a did not select numeric field; type appended60 yielding3060. Saved before reviewing screenshot. This is a conclusive agent task failure, not product defect. Recovered original30 by supportedUI, no retry of test. |
| AF3-181 | PASS | Read-only prescription detail review matches saved regimen and remainsDraft withSignedAtblank. |
| AF3-182 | BLOCKED | Prescription signing uses the previously observed native confirm path with repeated CUA timeouts. No verified environment fix; retained draft and deferred sign, not a new executed signing attempt. |
| AF3-183 | PASS | Blank dose on otherwise completeDraft302 rejected by native required-field validation; persistedrecordunchanged. |
| AF3-184 | PASS | Quantity-1 rejected by readable browser min-value validation; invalid quantity never saved or signed. |
| AF3-185 | PASS | Nurse opened physician prescription page: no state transitions/signing available. Previously observed doctor editURL explicitlyrestricted; unchangedDraftSignedAtblank. |
| AF3-186 | BLOCKED | ExistingactiveMverified, but required same curated medication draft cannot be bound to catalog because catalog UI unavailable. Did not substitute free-text-name duplicate for frozen curated-item workflow. |

## Findings and limits

167 resolved longitudinalproblem203 persisted and remainedaccessible.168 reactivatedsameentrywithoutduplicate.169 createdI10problem204forENC205andverifiedolderENC202unchanged;170/171primaryYes/Noedits persisted.172missingcodevalidationpreservedPrimarycheckedbeforevalidSavecreatedprimaryproblem205forENC206.

173 explicitly preparedtwo secondaryrecords206I10/207J06.9besideexistingprimary205, then measured additions208R53.83and209I10withdistinctmarkers; allfiveentries andprimarydistinction survivedreopen. RepeatedI10wasintentional separateentry.174nativecatalogtypeaheadRselectedR53.83Otherfatigue, savedproblem210forpatient202ENC203matches;helpdescribessmallcuratedexamples.175newlaborder202 retainedsecondaryI10andENC206, notfirstE11.9. Encounter hadfiveentries including first/second pair; additionalentriesdisclosed.

176AformdidnotexposeBdiagnosissearchresult. B203formselectedBproblem210, switchingtoA206leftstaleBselectionvisually; Save rejectedinvalidchoice. A/Bdiagnoses andonlyexistingAorder202unchanged. This is scoped UIvalidation evidence, not exhaustivebackendsecurityproof.

177ActiveAtorvastatin271JamieElmshowsrequiredregimen/provider/status/datefields; optionalenddateblank.178requiredcatalogsearch/strengthselectionmissingafterphysicianchart/list/newformchecks; typedknownAtorvastatinreturnednocatalogchoices.179and186downstreamcurated-itemfixtureunavailable, preflightBLOCKEDratherthanfree-textsubstitution.186freshverifiedexistingActiveMbutdidnotcreateduplicate.

180 FAIL/AGENT: intended30to60edit insteadappended60,result3060. Savewasissuedbeforeevaluatorreviewedscreenshot. This is evaluatorerror, notapplicationdefect. Saved3060wasverified; exactoriginal30restoredthroughUIandreload, withhistoryretained. No passingretryoroverwrittenfailure.181read-onlydetailreviewmatchesrestoredcompleteDraft302, SignedAtblank.182nativeconfirmationhandlingremainsunresolved; noSignclick.183emptyDoseSave rejectedwithrequiredtooltip, unchangedrecordverifiedafterunexpectedlogin/publicdemorecovery.184negative-1rejectedwithmin0tooltip; zeroalternative nottested; Draft30unsignedunchanged.185nursehasnostatetransitions; directobservededitURLrestricted, no signaturecreated. No dedicatedsignURLobserved, noPOSTsecurityclaim.

An earlier169statement thattheformdefaultedtooldENC201 wasnotestablished: PageDownwhileEncounterselectfocusedmayhavechangedselection. Correctedcurrentresult andseparate[erratum](observation-corrections.json);originalattemptstatementpreserved. Saved205associationchecksremainvalid.

174 originalPNG screenshots plus authored timestamped actualCUAinvocation logs, allhashed. Noappsource/API/DOM/Playwright/Seleniumused. Frozenfilesunchanged. ServedSHA/model/effort/browserversionunverified/unexposed. Historical064–068missingtime/screenshotgapsremain, exactlyfiveknownvalidatorerrors.

[Results](results.json) · [Evidence](evidence-index.json) · [Checkpoint](checkpoint.json) · [Validation](validation.json). Uploadreceipt isrecordedafterverifiedremoteref; thecommitcannotcontainitsownSHA.
