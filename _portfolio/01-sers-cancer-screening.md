---
title: "Multi-Cancer Screening via SERS Spectroscopy"
excerpt: "End-to-end ML pipeline for 7-cancer detection from urine SERS spectra — 1,700 patients, AUC 0.97, Type ID F1 0.91"
header:
  teaser: /assets/images/portfolio-sers-pipeline.png
toc: true
toc_sticky: true
---

## Overview

Built a complete machine learning pipeline for **multi-cancer screening** using Surface-Enhanced Raman Spectroscopy (SERS) analysis of urine samples. The system detects cancer presence and identifies cancer type from a single urine test.

**Organization**: SOLUM Healthcare  
**Role**: ML Engineer (sole ML developer)  
**Scale**: 1,700 patients, 8,500 spectra, 7 cancer types + healthy controls

## Problem

Early cancer detection dramatically improves survival rates, but current screening methods are invasive, expensive, or cancer-type-specific. SERS-based urine analysis offers a non-invasive, multi-cancer screening approach — but requires robust ML to extract clinically meaningful signals from complex spectral data.

## Architecture

```
Raw Spectra (.txt)
    │
    ▼
┌─────────────────────┐
│   Data Ingestion     │  Multi-hospital, multi-instrument
│   & QC Pipeline      │  RSD < 5%, Correlation > 0.95
└─────────┬───────────┘
          ▼
┌─────────────────────┐
│   Preprocessing      │  Baseline correction, normalization
│   & Aggregation      │  Mean aggregation per patient
└─────────┬───────────┘
          ▼
┌─────────────────────┐
│  Feature Engineering │  3-view: Full spectrum + 1st derivative
│                      │         + Voigt peak decomposition
│                      │  + Clinical: age, sex, BMI
└─────────┬───────────┘
          ▼
┌─────────────────────┐
│   Two-Stage Model    │  Stage 1: Cancer vs. Normal (Detection)
│                      │  Stage 2: Cancer Type ID (7 classes)
└─────────┬───────────┘
          ▼
┌─────────────────────┐
│   Evaluation         │  Held-out splits, cross-validation
│   & MLflow Tracking  │  40+ experiment phases logged
└─────────────────────┘
```

## Key Results

| Metric | Value | Context |
|--------|-------|---------|
| **Detection AUC** | 0.966 | Cancer vs. Normal |
| **Detection F1** | 0.931 | Stacking ensemble |
| **Type ID F1** | 0.914 ± 0.023 | 7-cancer classification |
| **Subjects** | 1,700 | Multi-hospital cohort |
| **Cancer Types** | 7 | PRO, OVA, LUN, CRC, PAN, BRE, BLC |

## Technical Highlights

### 1. Systematic Experimentation (40+ Phases)

Conducted 40+ controlled experiment phases with strict comparison protocols:
- Same aggregation mode, cancer set, and sample count across comparisons
- Ablation studies isolating each design decision's impact
- All runs tracked in MLflow with reproducible configurations

### 2. Feature Engineering with Domain Knowledge

Designed a **3-view feature fusion** approach combining:
- **Full spectrum** (834 Raman shift features): Raw spectral fingerprint
- **1st derivative spectrum**: Emphasizes spectral shape changes, robust to baseline drift
- **Voigt peak decomposition** (280 features): Physics-informed peak fitting capturing band positions, widths, and intensities

Combined with clinical metadata (age, sex, BMI) = **1,948 total features**, achieving the best Type ID performance.

### 3. Biological Constraint Integration

Discovered that the model confused prostate cancer (PRO, male-only) with ovarian cancer (OVA, female-only). Integrated a **sex-based biological constraint** that eliminates impossible predictions:
- **Before**: PRO ↔ OVA cross-classification errors
- **After**: +4.0 percentage points F1 improvement
- **Insight**: Domain knowledge as model constraint > more data or complex models

### 4. Evidence-Based Model Selection

Systematically compared classical ML vs. deep learning:

| Model | Type ID F1 | Notes |
|-------|-----------|-------|
| **LR + 3-view + clinical** | **0.914** | Best overall |
| Stacking Ensemble | 0.877 | LR + RF + XGB |
| SERS-Net (custom CNN) | 0.650 | Overfit to spectral noise |
| Transformer | 0.654 | Insufficient samples |
| Contrastive Learning | 0.666 | Better representations, still < LR |
| ResNet-1D | 0.540–0.700 | Unstable across seeds |

**Conclusion**: With structured tabular features from domain expertise, a well-regularized linear model outperforms deep learning on N ≈ 1,700 biomedical data.

### 5. QC Pipeline Engineering

Built automated quality control filtering:
- **Replicate consistency**: RSD (Relative Standard Deviation) < 5% across 5 replicate measurements per patient
- **Spectral correlation**: Pearson correlation > 0.95 between replicates
- **Aggregation study**: Mean aggregation improved AUC from 0.956 to 0.989 vs. medoid selection

### 6. Confounding Analysis

Validated that the model detects **metabolite signatures**, not demographic confounders:
- Normalization ablation (Phase L): Linear separability is intrinsic to SERS data, not an artifact of preprocessing
- Confounding analysis (Phase M): Cancer detection performance persists after controlling for age, sex, and BMI distributions

## Challenges & Learnings

### Cross-Instrument Generalization Failure
- Thermo vs. Medical-grade instruments: AUC dropped to 0.48–0.62
- Root cause: Instrument-specific spectral characteristics dominate cancer signals
- Takeaway: Domain shift is the #1 practical barrier for clinical deployment, not model architecture

### Post-operative Sample Contamination
- Discovered that some "cancer" samples were collected post-surgery, distorting the screening use case
- Built filtering pipeline to identify and exclude post-operative samples based on clinical metadata
- Takeaway: Data provenance matters more than model complexity

## Tools & Stack

`Python` `scikit-learn` `PyTorch` `MLflow` `SciPy` `Pandas` `NumPy` `Matplotlib` `Plotly` `PostgreSQL` `Supabase` `Docker` `Git`
