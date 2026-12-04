---
title: "Multi-Cancer Detection from Urine SERS Spectra"
excerpt: "Data platform, modeling, validation, and clinical software for a urine-based multi-cancer test across 9 institutions"
header:
  teaser: /assets/images/portfolio-sers-pipeline.png
toc: true
toc_sticky: true
---

## Overview

An AI system that detects cancer, and estimates cancer type, from Surface-Enhanced Raman Spectroscopy (SERS) of a urine sample. I own the ML side end to end: the multi-site data platform, preprocessing and QC, models, validation design, and the software used to read results.

**Organization**: SOLUM Healthcare  
**Role**: AI Engineer  
**Data**: 9 institutions, retrospective + prospective + external cohorts, 6–8 cancer types

## Data Platform

Hospitals sent clinical information in different formats, and spectra moved between machines on USB drives with no record of origin.

- Standardized clinical variables (demographics, labs, tumor markers, history) into one PostgreSQL schema
- Structured measurement metadata: sample ID, date, operator, instrument, sensor lot, site, QC status, linked per patient
- Automated device → NAS/DB ingestion with per-file hashes for provenance, backup and network separation
- Result: anyone can trace which device, lot, and day produced a given prediction

## Where the Performance Came From

Early internal tests looked excellent. Before trusting them I asked what the model was actually using.

- **Site confounding**: diagnosis labels overlapped with collection site, so a model could score well by recognizing the hospital. Validation moved to new-site prospective samples and site-matched comparisons.
- **Sensor lot**: re-analysis showed the main source of spectral variation was the sensor strip lot, not the patient, even after accounting for age, BMI, urinalysis, collection year, and storage time. I designed reference-sample calibration experiments and QC rules (patent filed).
- **Preprocessing**: standard materials with known peaks (polystyrene, silicon) showed that a smoothing setting was distorting peak shapes. Fixing it also reduced the measurements needed per sample.
- **Process change**: after a reagent change in strip manufacturing, performance collapsed. Same-sample before/after measurements located the shift; retraining restored it and supported the go decision.

## Results

- Combining spectra with age, sex, BMI and tumor markers (PSA for prostate, CA19-9 for pancreatic) clearly improves on spectra alone
- Under stricter splits, performance is well below what I reported early in the project on an easier split. The stricter numbers are the ones I trust.
- Posters: AACR 2026, Korean Cancer Association 2026 (Best Poster Award); see [Publications](/publications/)

## Representation Learning

The current detection score uses a self-supervised spectral encoder. See [Self-Supervised Spectral Encoder](/portfolio/04-dl-vs-classical/).

## Clinical Software

- On-premise analysis application and clinical reading UI (final report, batch testing, QC aligned with the AI pipeline)
- pytest, GitHub Actions, Playwright, Windows installer tests; requirement-to-test traceability
- IEC 62304 / 62366-1 documentation; medical-device cybersecurity (DB encryption, access control, audit trail)
- Change-request-based development and review with an overseas development team

## Stack

`Python` `PyTorch` `scikit-learn` `PostgreSQL` `MLflow` `Docker` `GitHub Actions` `pytest` `Playwright`
