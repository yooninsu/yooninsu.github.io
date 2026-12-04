---
title: "About"
permalink: /about/
toc: true
toc_sticky: true
---

## Who I Am

I'm **Insu Yoon**, a Data & AI engineer working on biomedical AI. At SOLUM Healthcare I build a urine-based multi-cancer detection system end to end: the multi-site data platform, the models, the validation, and the software that clinicians use.

What I care about most is **knowing where a model's performance comes from**. Several of my most useful results were not new models but findings that an impressive number was coming from the wrong place (collection site, sensor lot, a preprocessing step) and changing the evaluation so it could not happen again.

## What I Work On

- **Data pipelines for real clinical data**: multi-hospital clinical and measurement data standardized into one relational schema (PostgreSQL), automated device → NAS/DB ingestion with hash-based provenance
- **Self-supervised representation learning for spectra**: masked-reconstruction pretraining of a 1D ResNet on point-level spectra, used as a frozen feature extractor for cancer detection (see [Research](/portfolio/))
- **Validation that survives scrutiny**: patient-level CV, multi-seed paired comparisons, leave-one-lot-out and measurement-date splits, a fixed practical-difference floor before claiming any gain
- **Measurement QC and root-cause analysis**: separating sensor-lot, measurement-day, and site effects from disease signal
- **Shipping models**: on-premise analysis application and clinical reading UI, tested with pytest · GitHub Actions · Playwright, built to medical-device software and cybersecurity requirements

## Experience

### SOLUM Healthcare — AI Engineer (R&BD) · 2026.01 – present
Urine SERS-based multi-cancer detection AI, from data platform to clinical software.
- Multi-site data platform: clinical + spectral data from 9 institutions in a common PostgreSQL schema, automated ingestion with hash-based provenance, backup and network separation
- Found that the main driver of spectral variation was the sensor strip lot rather than the patient, designed reference-sample calibration experiments and QC rules (patent filed)
- Diagnosed and recovered a model that collapsed after a manufacturing process change, and gave the evidence for the go decision
- Standard-material-based preprocessing checks: fixed a smoothing setting that distorted peaks and substantially reduced the measurements needed per sample
- Self-supervised spectral encoder now behind the main detection score (details on the [Research](/portfolio/) page)
- Co-inventor on an AI cancer-diagnosis patent; posters at AACR 2026 and the Korean Cancer Association (Best Poster Award)

### National Cancer Center (Korea) — Researcher / Data Scientist · 2024.09 – 2025.12
- Led a Vision Transformer model for multiplex IHC image analysis (with Akoya Biosciences)
- Cancer prediction modeling on clinical data from ~150,000 cancer patients
- Oral microbiome–metabolome modeling (Veillonella parvula and uric acid); data modeling for a pancreatic-cancer microbiome patent

## Education

**University of Toronto** — H.B.Sc., Statistics Specialist, 2016–2021

## Certifications

Big Data Analysis Engineer (빅데이터분석기사) · SQLD · ADsP · TOEIC 915 · OPIc IH

## Contact

- Email: [yooninsu1201@gmail.com](mailto:yooninsu1201@gmail.com)
- LinkedIn: [linkedin.com/in/insu-yoon-889429263](https://www.linkedin.com/in/insu-yoon-889429263)
- GitHub: [github.com/yooninsu](https://github.com/yooninsu)
