---
title: "Systematic ML Experimentation Framework"
excerpt: "40+ controlled experiment phases with ablation studies, fair comparison protocols, and MLflow tracking"
header:
  teaser: /assets/images/portfolio-experiment.png
toc: true
toc_sticky: true
---

> **Early-phase write-up (2025 – early 2026).** The numbers below come from the first evaluation setup. Later re-validation found site and sensor-lot confounding and lowered them; see [Multi-Cancer Detection](/portfolio/01-sers-cancer-screening/) for current results and [Self-Supervised Spectral Encoder](/portfolio/04-dl-vs-classical/) for the current model.
{: .notice--warning}

## Overview

Designed and executed a **systematic experimentation framework** for evaluating ML models on biomedical spectral data. Over 40 experiment phases and 90+ individual runs, each with controlled variables and reproducible configurations.

**Organization**: SOLUM Healthcare  
**Role**: ML Engineer  
**Duration**: 6+ months of iterative experimentation

## Why This Matters

In biomedical ML, it's easy to claim "State-of-the-art AUC!" by cherry-picking favorable data splits, class compositions, or evaluation protocols. This framework ensures every comparison is fair and every conclusion is defensible.

## Comparison Protocol

Every experiment follows strict rules:

1. **Same aggregation mode** — mean vs. medoid changes results dramatically (AUC 0.956 → 0.989)
2. **Same cancer set** — 4-cancer vs. 7-cancer results are incomparable
3. **Same non-cancer set** — Different healthy control compositions change difficulty
4. **Same sample count** — Excluding post-op samples reduces N, affecting variance
5. **Same evaluation split** — Hold-out (60/20/20) vs. cross-validation yield different estimates

## Key Ablation Studies

### Normalization Ablation (Phase L)
- **Question**: Is model performance an artifact of normalization?
- **Method**: Compared 6 normalization methods vs. raw spectra
- **Finding**: Linear separability is **intrinsic** to the data; normalization affects magnitude but not class structure
- **Impact**: Eliminated concern that preprocessing creates artificial signals

### Confounding Analysis (Phase M)
- **Question**: Does the model detect cancer metabolites or just demographic patterns?
- **Method**: Tested detection performance after matching age/sex/BMI distributions across cancer and control groups
- **Finding**: SERS detects **metabolite signatures**, not demographics
- **Impact**: Strengthened clinical validity argument for regulatory submission

### Aggregation Study
- **Question**: How should 5 replicate spectra per patient be combined?
- **Method**: Compared mean, median, medoid, and individual-level approaches
- **Finding**: Mean aggregation is optimal (AUC 0.956 → 0.989 vs. medoid)
- **Impact**: Standardized aggregation across all subsequent experiments

### Deep Learning vs. Classical ML
- **Question**: Do neural networks capture patterns that LR misses?
- **Method**: Tested Transformer, CNN (SERS-Net), ResNet-1D, Contrastive Learning
- **Finding**: All DL models underperformed LR on Type ID (F1 0.54–0.67 vs. 0.91)
- **Impact**: Chose LR for production, avoiding unnecessary complexity

## Experiment Tracking

All experiments tracked in **MLflow** with:
- Hyperparameters, feature sets, preprocessing configs
- Metrics: AUC, F1, precision, recall per class
- Artifacts: confusion matrices, ROC curves, feature importance plots
- Reproducibility: random seeds, data version hashes

## Phases Timeline (Selected)

| Phase | Experiment | Key Finding |
|-------|-----------|-------------|
| A–E | Baseline models | LR establishes strong baseline |
| L | Normalization ablation | Separability is intrinsic |
| M | Confounding analysis | Real metabolite signal confirmed |
| Q | Sex constraint | +4pp F1 from biological prior |
| T | BLC addition (7→8 class) | Maintained performance with new cancer |
| X | Clean cohort | Post-op exclusion improves validity |
| 3-view | Feature fusion | 1st deriv + Voigt peaks + clinical = best |

## Takeaways

1. **Fair comparison > novel model**: Most "improvements" in literature come from easier evaluation setups, not better modeling
2. **Ablation > accumulation**: Understanding *why* something works prevents fragile pipelines
3. **Track everything**: MLflow logging caught several cases where apparent improvements were artifacts of different data subsets
