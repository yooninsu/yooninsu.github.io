---
title: "Multi-Site Clinical & Spectral Data Platform"
excerpt: "Hash-verified path from instrument PC to clinical database: 809,678 files ingested, 221,479 spectra loaded, every row traceable to its source file"
toc: true
toc_sticky: true
---

## Problem

Each hospital and cohort sent clinical information in its own format. Spectra moved from the instrument PCs on USB drives, so there was no reliable record of where a file came from or whether it had been changed. Without that, no model result could be traced back to the measurement behind it.

## Ingestion: instrument PC → ingest server

- Instrument PCs upload to an ingest server that SHA-256-hashes every file on receipt and records it in a ledger
- Oct–Dec 2026: **809,678 files / 36.8 GB** from 3 instrument PCs
- **6,611** identical re-uploads recognized and not stored twice
- **87** re-uploads with an existing name but different content refused instead of overwriting the original

## Loading: ledger → PostgreSQL

- Clinical database of **221,479 spectra from 3,100 subjects**, with clinical data from 9 institutions normalized into one schema (demographics, lab values, tumor markers, history) and measurement metadata (date, operator, instrument, sensor lot, site, QC status)
- Gated loaders: plan → dry-run with count verification and rollback → commit
- Every spectrum row must carry its source file's SHA-256; all **172,894** Thermo spectra hash-match a file in the NAS ledger
- Byte-identity checks found duplicated files in historical data: **110** repeated replicate pairs removed, and two samples identical at the source flagged invalid

## Storage and access

- Storage on its own network, separated from the internet and office networks; external vulnerability assessment with findings remediated or formally risk-accepted
- Instrument PCs upload over SFTP with SSH key authentication only (password and root login disabled); each account can connect only from its assigned PC
- Upload accounts can only upload: SFTP-only, confined to their own folder, no shell or port forwarding
- Ingest and backup scripts readable only by root; raw data read through a fixed read-only container, not directly
- Automated daily database backup to the NAS

## Data for collaborators

- Datasets and evaluation designs for external research groups, with held-out measurement days and sensor lots so their results are not inflated by measurement conditions

## Outcome

- Manual USB transfer removed; a changed or duplicated file can no longer slip in silently
- Built to the data-integrity expectations of digital GMP
- For any prediction, we can answer who measured the sample, when, on which instrument, with which sensor lot. This is what made the root-cause work on sensor lots possible ([Multi-Cancer Detection](/portfolio/01-sers-cancer-screening/)).

`PostgreSQL` `SQL` `Python` `SHA-256` `NAS` `SSH` `data provenance` `dGMP`
