---
title: "Why Logistic Regression Beat Transformers"
excerpt: "Systematic comparison of 6 model architectures on spectral data — evidence-based model selection over hype"
header:
  teaser: /assets/images/portfolio-model-comparison.png
toc: true
toc_sticky: true
---

## Overview

Conducted a rigorous comparison of **classical ML vs. deep learning** for cancer-type classification from SERS spectra. The conclusion: a well-designed Logistic Regression with domain features outperformed every deep learning architecture tested.

This is not an argument against deep learning — it's an argument for **evidence-based model selection**.

## Models Tested

| Model | Architecture | Type ID F1 | Detection AUC |
|-------|-------------|-----------|---------------|
| **LR + 3-view + clinical** | **Linear + L2** | **0.914** | **0.966** |
| Stacking Ensemble | LR + RF + XGB | 0.877 | 0.980 |
| Simple Average Ensemble | LR + RF + XGB | 0.873 | 0.981 |
| Contrastive Learning | SimCLR-style | 0.666 | 0.952 |
| Transformer | Self-attention | 0.654 | 0.948 |
| SERS-Net (Custom CNN) | 1D CNN | 0.650 | 0.987 |
| ResNet-1D | Residual blocks | 0.540–0.700 | 0.960 |

## Analysis

### Why Detection AUC Was Similar
Cancer vs. normal is a **binary task** with strong signal. Even raw spectra in a simple model achieve AUC > 0.95. The signal is strong enough that architecture doesn't matter much.

### Why Type ID Diverged
7-way cancer classification requires **fine-grained discrimination** between similar spectral patterns. This is where:
- **Feature engineering** provides explicit discriminative information (peak positions, derivative shapes)
- **Deep learning** struggles with N ≈ 1,700 — insufficient data to learn these patterns from scratch
- **Regularized linear models** generalize better in this high-dimensional, low-sample regime

### SERS-Net Paradox
The custom CNN achieved the **highest Detection AUC (0.987)** but the **lowest Type ID F1 (0.650)**:
- Learned strong cancer-vs-normal representations
- Failed to differentiate between cancer subtypes
- Classic overfitting to the easier binary task

## When to Choose What

| Scenario | Recommended Approach |
|----------|---------------------|
| Strong domain knowledge + small data | Classical ML + feature engineering |
| Weak domain knowledge + large data | Deep learning |
| Binary detection (strong signal) | Either works |
| Fine-grained multi-class | Domain features critical |
| Need interpretability | Classical ML |
| Time series / sequential | Consider DL |

## Takeaway

> "Use the right tool for the job" sounds obvious, but in practice, many biomedical ML papers default to deep learning without comparing against well-designed classical baselines. Our systematic comparison shows that **domain expertise encoded as features** is a more sample-efficient inductive bias than neural network architecture for spectral classification at this data scale.
