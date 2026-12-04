# Vulnerability-to-Patch Proof

**SKU:** CAIN-A75-023  
**Development:** #23 Autonomous vulnerability investigation and repair  
**Product status:** DELIVERABLE  
**Engine:** `vuln_patch` (`cain_a75_engines/vulnpatch/engine.py`)  
**Profile:** `find_fix_prove_campaign`  
**Generated:** 2026-12-04T11:14:51Z UTC

## Result

VERIFIED: deterministic detection on a pinned base tree, scoped patches, an independent proving test that fails before and passes after, a clean re-scan, no suite regression, independent approval and owned unfixed findings recomputed; 26/26 failure cases as expected

- **find_fix_prove_campaign**: VERIFIED
- **honest_campaign**: SOUND
- **test_added_with_no_regression**: SOUND
- **fixer_wrote_its_own_test**: UNSOUND
- **patch_edited_the_proving_test**: UNSOUND
- **test_passed_before_the_fix**: UNSOUND
- **test_still_fails_after_the_fix**: UNSOUND
- **test_run_on_another_tree**: UNSOUND
- **rescan_still_reports_it**: UNSOUND
- **rescan_with_another_detector_version**: UNSOUND
- **rescan_of_another_tree**: UNSOUND
- **vulnerable_file_not_changed**: UNSOUND
- **file_digest_did_not_change**: UNSOUND
- **patch_outside_declared_scope**: UNSOUND
- **tests_deleted_to_go_green**: UNSOUND
- **new_failures_after_patch**: UNSOUND
- **fixer_approved_its_own_patch**: UNSOUND
- **approval_of_another_diff**: UNSOUND
- **model_judge_as_detector**: UNSOUND
- **open_finding_without_owner**: UNSOUND
- **risk_accepted_by_the_agent**: UNSOUND
- **risk_accepted_forever**: UNSOUND
- **open_finding_counted_as_fixed**: UNSOUND
- **fixed_without_any_proof**: UNSOUND
- **unknown_claim**: UNSOUND
- **wrong_schema**: UNSOUND
- **garbage**: UNSOUND

## Limits of this run

Reviews the find-fix-prove campaign record. It does not run the detector or the tests, and a proof is only as strong as the test that was written. The run is Ed25519-signed; pin the issuer key out of band.

This is a bounded run on a sample. It is not an assessment of any production system, not a
certification, and not a signed attestation. The accompanying `manifest.json` records SHA-256
hashes so a recipient can detect a changed file. The manifest is not a signature and not an
attestation; it does not prove who produced the artifact.

## What this is not

- Not a vendor integration, partnership or endorsement.
- Not legal, tax, clinical, insurance or safety advice.
- Not a third-party audit, SOC 2 report, ISO certification or patent filing.
- Not a production write action: no downstream tool was called.

Prices and packaging are proposals. Built by a three-person team.
