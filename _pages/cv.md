---
title: "CV"
permalink: /cv/
toc: true
toc_sticky: true
---

Data & AI engineer in biomedical AI. Multi-site clinical data platforms, spectral ML with rigorous validation, and medical device software.

## Education

**University of Toronto** — H.B.Sc., Statistics Specialist · *2016 – 2021*

## Experience

### SOLUM Healthcare — AI Engineer (R&BD)
*2026.01 – present · Seoul*

Urine SERS-based multi-cancer detection: data platform, models, validation, and the clinical software they ship in.

**Data platform**
- Designed the measurement-data flow so that spectra used for modeling trace back to unaltered original files, in line with digital GMP data-integrity expectations
- Replaced USB transfer with an automated uploader: instrument PCs send each file to an ingest server that SHA-256-hashes it on receipt and never overwrites an existing original; once stabilized, every measurement day on the main Raman instrument reached the server the same day (8 of 8), vs a median of 1 day and up to 6 days in its first weeks
- Loaded a PostgreSQL clinical database (221,479 spectra, 3,100 subjects, 9 institutions) through gated, reversible loads (plan → dry-run with count verification → commit); each spectrum keeps its source file's hash and its measurement run, and all 172,894 Thermo spectra hash-match the ingest ledger
- Storage on its own network; key-only SSH, upload-only accounts pinned to their instrument PC; automated daily database backup
- Datasets and evaluation designs (held-out measurement days and lots) for external research groups

**Modeling & validation**
- Cancer vs. non-cancer and cancer-type models combining spectra with age, sex, BMI and tumor markers (PSA, CA19-9)
- Self-supervised spectral encoder (masked reconstruction, 1D ResNet) now behind the main detection score
- Validation: patient-level CV, multi-seed paired comparisons, leave-one-lot-out, confounding checks for site, lot, day and demographics; pre-registered experiments with an independent audit pass

**Measurement QC & root cause**
- Identified sensor strip lot, not the patient, as the main source of spectral variation; designed reference-sample calibration experiments and QC rules
- Standard-material (PS/Si) preprocessing checks: fixed a smoothing setting that distorted peaks and reduced measurements per sample
- Diagnosed a performance collapse after a strip manufacturing change and retrained the model back to its prior level, supporting the go decision

**Medical device software**
- On-premise analysis app and clinical reading app: user flow, final report, batch testing, QC aligned with the AI pipeline
- IEC 62304 (Class C activities) development plan, change control, audit trail, traceability; IEC 62366-1 usability file
- Verification: requirement coverage review, pytest, GitHub Actions, Playwright, Windows installer tests, synthetic test data for an external verification body
- Medical-device cybersecurity and digital GMP: vulnerability triage, DB encryption, re-authentication, access control, backup/recovery, audit logs
- Change-request-based development and review with an overseas software team

**Automation**
- Agent-assisted PR review (independent review agents, reproduction scripts, extra tests) for regulated software
- QC and reporting automation design with Microsoft Lists, Power Automate, Power BI, Copilot Studio

**Research output**
- Co-inventor on 9 Korean patent applications filed Oct–Dec 2026 (AI analysis of urine SERS spectra for cancer detection): restructured the invention portfolio, drafted embodiments, reviewed claims
- Co-author on posters at AACR Annual Meeting 2026, AACR-KCA Joint Conference 2026, Korean Cancer Association (Best Poster Award) and Korean BioChip Society; analysis and figures for IASGO 2026; research presentation at AACR Korea Night 2026
- Clinical data analysis for a manuscript with a university lab

### National Cancer Center (Korea) — Researcher / Data Scientist
*2024.09 – 2025.12 · Goyang*

- Led a Vision Transformer model for multiplex IHC panel image analysis (with Akoya Biosciences)
- Cross-sectional cancer prediction modeling on clinical data from ~150,000 cancer patients
- Oral microbiome–metabolome modeling (Veillonella parvula and uric acid); data evidence for a pancreatic-cancer microbiome patent
- Integrated IHC images, EMR, and multi-omics (ASV, LC-MS) on a reproducible AWS environment

### Yoonikon — Co-founder & CEO
*2019.06 – 2021.02 · Toronto*

- Co-founded a cosmetics platform for Asian consumers in the Canadian health & beauty market; built retail and wholesale partnerships

## Teaching & Mentoring

- **Yonsei University Coding DX Camp** — lead facilitator, statistics-based data analysis for 40+ students (2025.07 – 2025.08)
- **Asia Economy Education Center, medical big-data program** — project mentor, AI protein design pipeline (AlphaFold, RFdiffusion, docking) and Gradio/Docker web service (2025.02 – 2025.03)
- **NAVER Connect boostcamp** — teaching assistant, customer churn prediction projects (2024.01 – 2024.02)
- **Seoul AI Hub** — operations manager, AI/SW education program with 10+ projects (2023.12 – 2024.02)

## Technical Skills

| Category | Skills |
|----------|--------|
| **Languages** | Python, SQL, R |
| **ML / DL** | PyTorch, TensorFlow, scikit-learn, XGBoost · self-supervised learning, CNN / ResNet-1D, ViT |
| **Data** | PostgreSQL, schema design, Apache Airflow, Pandas, NumPy, AWS (S3, RDS, EC2) |
| **Software & MLOps** | Docker, MLflow, Git, GitHub Actions, pytest, Playwright, FastAPI, Streamlit |
| **Validation** | patient-level CV, multi-seed paired comparison, bootstrap CI, leave-one-lot-out, confounding analysis |
| **Regulatory** | IEC 62304, IEC 62366-1, digital GMP, medical-device cybersecurity |
| **Automation** | LLM agents for code review, Power Automate, Power BI, Copilot Studio |

## Awards & Certifications

- Best Poster Award, Korean Cancer Association (2026.06)
- Project Award, POSCO AI·Big Data Academy (2024.07)
- Grand Prize, Seoul Big Data Campus Competition (2023.11)
- SQLD (2024.09) · Big Data Analysis Engineer (2023.12) · ADsP (2023.12)

## Extracurricular

- **POSCO AI·Big Data Academy / POSTECH** — AIoT, algorithms, ML/DL, computer vision, NLP · *2024.04 – 2024.07*
- **Korea Biomedical Industry Association** — clinical statistics for in-vitro diagnostic devices · *2026.05*

See [Publications](/publications/) for posters, patent applications, and press.
