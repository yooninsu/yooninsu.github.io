---
title: "Clinical Analysis App (Medical Device Software)"
excerpt: "On-premise analysis application and clinical reading app for the cancer test: development, V&V, usability, and cybersecurity under IEC 62304 / 62366-1"
toc: true
toc_sticky: true
---

## Overview

The detection model is used through two pieces of software: an on-premise analysis application that runs next to the measurement device, and a clinical reading app for reviewing results. Both are developed as medical device software (SaMD), so the work covers the product itself and the evidence that it does what it should.

## The Apps

- Reworked the user flow from measurement to final report
- Final report, batch testing of many samples, and QC rules shared with the AI pipeline, so the app and the model reject the same bad measurements
- Defined what happens when a sample fails quality checks: re-upload, re-measurement, or an invalid report

## Verification & Validation

- Structured requirements by work area and rated how well existing tests covered each one (covers / partial / none)
- Test stack: pytest, GitHub Actions, Playwright for UI, and tests on the Windows installer build
- Built synthetic test data so an external verification body could test the software without real patient data
- Found a mismatch between the installer build and the main branch, and cases where the same person wrote both the code and its test; fixed both to keep verification independent

## Standards & Usability

- **IEC 62304** (Class C activities): development plan, Git-based change control, audit trail, requirement-to-test traceability
- **IEC 62366-1** usability file: use specification, UI characteristics, use-related hazards, use scenarios, IFU
- Feedback from a university-hospital usability evaluation incorporated into the app and its documents

## Cybersecurity & Data Integrity

- Reviewed medical-device cybersecurity requirements; triaged source-code vulnerability scan results (true vs. false positives) and supported network vulnerability re-assessment
- Implemented DB encryption, password expiry, re-authentication, recovery-key management, no internal details on error screens, and input length limits
- Backup and recovery, audit logs, integrity checks, and access control mapped to QMS documents; digital GMP / CSV strategy agreed with company IT governance

## Working with the Development Team

- Development with an overseas software team through GitHub change requests (CRs), each reviewed and approved before merge
- Quality loop: requirement → code → test → verdict → change request
- Agent-assisted PR review: several independent review agents per PR, with reproduction scripts and extra tests run before approval

`Python` `pytest` `GitHub Actions` `Playwright` `IEC 62304` `IEC 62366-1` `dGMP` `medical device cybersecurity`
