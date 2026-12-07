---
title: "Multi-Site Clinical & Spectral Data Platform"
excerpt: "Automated, hash-verified path from instrument PC to clinical database: same-day delivery, originals never overwritten, every Thermo spectrum traceable to its source file"
toc: true
toc_sticky: true
---

## Problem

Each hospital and cohort sent clinical information in its own format. Spectra moved from the instrument PCs on USB drives, so there was no reliable record of where a file came from or whether it had been changed. Without that, no model result could be traced back to the measurement behind it.

## Principle

Every spectrum used for modeling must trace back to an unaltered original file, together with who measured it, when, on which instrument and with which sensor lot. Each step below exists to keep that true.

## Ingestion: instrument PC → ingest server

- Replaced USB transfer with an automated uploader on each instrument PC: it sends files over SFTP once they have stopped changing
- The ingest server SHA-256-hashes every file on receipt, stores it on the NAS and records it in a ledger
- **Originals are never overwritten**: 87 re-uploads that reused an existing name with different content were refused
- **Re-sending is safe**: 6,611 identical re-uploads were recognized by hash and not stored twice
- **809,678 files / 36.8 GB** ingested by Dec 3, 2026

## Delivery time

- On the main Raman instrument, every measurement day from Nov 11 to Dec 3, 2026 reached the server the same day (**8 of 8**), vs a median of 1 day and up to 6 days in the uploader's first weeks (Oct 16 – Nov 6)
- On Dec 7, files from a newly connected instrument arrived a median of 15 minutes after measurement. Split by stage, most of that was the uploader's own waiting rules: a 10-minute hold meant for renaming numbered folders also applied to folders that needed no renaming. The uploader now skips that hold when there is nothing to rename (covered by its self-test); the effect will be measured after rollout to the instrument PCs

## Loading: ledger → PostgreSQL

- Clinical database of **221,479 spectra from 3,100 subjects**, with clinical data from 9 institutions normalized into one schema (demographics, lab values, tumor markers, history) and measurement metadata (date, operator, instrument, sensor lot, site, QC status)
- Gated, reversible loads: plan → dry-run with count verification and rollback → commit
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

- Manual USB transfer removed; measurements reach the server the same day, and a changed or duplicated file can no longer slip in silently
- Built to the data-integrity expectations of digital GMP
- For any prediction, we can answer who measured the sample, when, on which instrument, with which sensor lot. This is what made the root-cause work on sensor lots possible ([Multi-Cancer Detection](/portfolio/01-sers-cancer-screening/)).

`PostgreSQL` `SQL` `Python` `PowerShell` `SFTP` `SHA-256` `NAS` `SSH` `data provenance` `dGMP`
