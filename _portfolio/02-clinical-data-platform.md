---
title: "Multi-Site Clinical & Spectral Data Platform"
excerpt: "Standardized clinical data from 9 institutions, automated device-to-NAS/DB ingestion, and full provenance from measurement to prediction"
toc: true
toc_sticky: true
---

## Problem

Each hospital and cohort sent clinical information in its own format. Spectra moved from the measurement PCs on USB drives, so there was no reliable record of where a file came from or whether it had been changed. Without that, no model result could be traced back to the measurement behind it.

## What I Built

### Common schema
- Normalized clinical data from 9 institutions into standard features in one PostgreSQL schema: demographics, lab values, tumor markers, medical history
- Structured measurement metadata: sample ID, measurement date, operator, instrument, sensor lot, site code, QC status
- Linked every spectrum to its patient's clinical record at the patient level

### Automated ingestion
- Pipeline from measurement PCs → server → NAS and database, replacing manual USB transfer
- Per-file hashes recorded at ingestion, so every raw file can be traced and checked for changes

### Storage and access
- Introduced an analysis server and NAS: original and backup copies kept separately, encrypted storage
- Storage-only network separation and SSH-based access control

### Data for collaborators
- Prepared datasets and evaluation designs for external research groups, including held-out measurement days and sensor lots so their results are not inflated by measurement conditions

## Outcome

- Manual file transfer removed; every file kept in two places, so a single failure no longer loses data
- Meets data-integrity requirements for digital GMP
- For any prediction, we can answer who measured the sample, when, on which instrument, with which sensor lot. This is what made the later root-cause work on sensor lots possible ([Multi-Cancer Detection](/portfolio/01-sers-cancer-screening/)).

`PostgreSQL` `SQL` `Python` `NAS` `SSH` `data provenance` `dGMP`
