---
title: "CV"
permalink: /cv/
toc: true
toc_sticky: true
---

## Experience

### SOLUM Healthcare — AI Engineer (R&BD)
*2026.01 – present*

Urine SERS-based multi-cancer detection AI: data platform, modeling, validation, clinical software.

- **Data pipeline**: standardized clinical + spectral data from 9 institutions into a common PostgreSQL schema; automated device → NAS/DB ingestion with hash-based provenance, backup and network separation
- **Root-cause analysis & QC**: identified sensor strip lot as the main source of spectral variation; designed reference-sample calibration experiments and QC rules; related patent filed
- **Modeling**: cancer vs. non-cancer and cancer-type models (PyTorch, scikit-learn), combining spectra with clinical variables and tumor markers
- **Self-supervised learning**: masked-reconstruction pretraining of a 1D ResNet encoder on point-level spectra; its frozen features match a full stacking ensemble on their own (see [Research](/portfolio/))
- **Process-change recovery**: diagnosed a performance collapse after a reagent change and retrained the model back to its prior level
- **Preprocessing validation**: standard-material (PS/Si) checks found smoothing that distorted peaks; fewer measurements needed per sample
- **Software**: on-premise analysis app and clinical reading UI; pytest · GitHub Actions · Playwright; IEC 62304 / 62366-1 documentation; medical-device cybersecurity requirements
- **Collaboration**: GitHub change-request workflow with an overseas development team; datasets and evaluation designs for external research groups

### National Cancer Center (Korea) — Researcher / Data Scientist
*2024.09 – 2025.12*

- Led a Vision Transformer model for multiplex IHC panel image analysis (with Akoya Biosciences)
- Cross-sectional cancer prediction modeling on ~150,000 patients' clinical data
- Oral microbiome–metabolome modeling; data evidence for a pancreatic-cancer microbiome patent
- Integrated IHC images, EMR, and multi-omics (ASV, LC-MS) on a reproducible AWS environment

## Education

**University of Toronto** — H.B.Sc., Statistics Specialist · *2016 – 2021*

**POSCO AI·Big Data Academy / POSTECH** · *2024.04 – 2024.07*

## Technical Skills

| Category | Skills |
|----------|--------|
| **Languages** | Python, SQL, R |
| **ML / DL** | PyTorch, TensorFlow, scikit-learn, XGBoost · self-supervised learning (masked reconstruction), CNN / ResNet-1D, ViT |
| **Data** | PostgreSQL, schema design, Apache Airflow, Pandas, NumPy |
| **MLOps / Software** | Docker, MLflow, Git, GitHub Actions, pytest, Playwright, FastAPI, Streamlit, AWS (S3, RDS, EC2) |
| **Validation** | patient-level CV, multi-seed paired comparison, bootstrap CI, leave-one-lot-out, confounding analysis |
| **Regulatory** | IEC 62304, IEC 62366-1, digital GMP, medical-device cybersecurity |

## Awards & Certifications

- Best Poster Award, Korean Cancer Association (2026.06)
- Project Award, POSCO AI·Big Data Academy (2024.07)
- Grand Prize, Seoul Big Data Campus Competition (2023.11)
- Big Data Analysis Engineer (2023.12) · ADsP (2023.12) · SQLD (2024.09)
- TOEIC 915 (2024.02) · OPIc IH (2024.03)

See [Publications](/publications/) for posters and patents.
