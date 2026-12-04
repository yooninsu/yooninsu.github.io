---
title: "Domain-Informed Feature Engineering for Spectral Data"
excerpt: "3-view feature fusion combining spectral derivatives, Voigt peak decomposition, and clinical metadata — F1 0.91 on 7-cancer classification"
header:
  teaser: /assets/images/portfolio-features.png
toc: true
toc_sticky: true
---

> **Early-phase write-up (2025 – early 2026).** The numbers below come from the first evaluation setup. Later re-validation found site and sensor-lot confounding and lowered them, and a self-supervised encoder has since overtaken these hand-built features; see [Self-Supervised Spectral Encoder](/portfolio/04-dl-vs-classical/).
{: .notice--warning}

## Overview

Designed a **domain-informed feature engineering** strategy that outperformed all deep learning approaches on spectral cancer classification. By combining physics-based spectral analysis with clinical metadata, achieved the best 7-cancer Type ID performance (F1 0.914).

## The Problem with Raw Spectra

SERS spectra contain ~834 Raman shift features per measurement. Feeding raw spectra into models has limitations:
- **High dimensionality** relative to sample size (834 features, ~1,700 patients)
- **Noise and baseline drift** obscure subtle cancer-specific peaks
- **No explicit encoding** of domain-relevant properties (peak positions, widths, shapes)

## 3-View Feature Fusion

### View 1: Full Spectrum (834 features)
Raw preprocessed spectral intensities across the Raman shift range. Captures the overall spectral fingerprint.

### View 2: 1st Derivative Spectrum (834 features)
First-order numerical derivative of the spectrum:
- Eliminates baseline offset effects
- Emphasizes **spectral shape changes** — where peaks rise and fall
- More robust to instrument-to-instrument baseline drift

### View 3: Voigt Peak Decomposition (280 features)
Physics-informed peak fitting using Voigt profiles (convolution of Gaussian and Lorentzian):
- Each peak characterized by: **position**, **width**, **height**, **area**
- Captures the underlying molecular vibration bands
- Reduces noise by fitting parametric models to spectral regions

### Clinical Features (+3)
- Age, Sex, BMI
- Sex enables biological constraints (e.g., prostate cancer = male only)

**Total: 1,948 features** fed into a regularized Logistic Regression.

## Results Comparison

| Feature Set | Type ID F1 | Detection AUC |
|-------------|-----------|---------------|
| Full spectrum only | 0.874 | 0.961 |
| 1st derivative only | 0.891 | 0.958 |
| Voigt peaks only | 0.782 | 0.934 |
| **3-view + clinical** | **0.914** | **0.966** |
| Deep learning (best) | 0.666 | 0.970 |

## Why Domain Features Beat Deep Learning

1. **Sample efficiency**: 1,700 patients is insufficient for neural networks to learn spectral decomposition from scratch
2. **Explicit encoding**: Voigt decomposition gives the model pre-computed physics — what a CNN would need to discover via filters
3. **Interpretability**: Each feature has physical meaning (e.g., "peak at 1,003 cm⁻¹ = phenylalanine ring breathing")
4. **Regularization-friendly**: L1/L2 regularization on meaningful features is more effective than on raw pixel-like inputs

## Biological Constraint as Feature

The sex-based constraint is an example of **domain knowledge as feature engineering**:

```
If patient is male  → P(ovarian cancer) = 0
If patient is female → P(prostate cancer) = 0
```

This simple rule eliminated the largest source of classification error (+4pp F1), something no amount of training data or model complexity could achieve.

## Key Insight

> Feature engineering is not "old-school ML." It's encoding domain expertise that makes models more sample-efficient, interpretable, and robust. In biomedical applications where data is expensive and stakes are high, this matters more than architectural novelty.
