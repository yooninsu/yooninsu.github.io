---
title: "Self-Supervised Spectral Encoder"
excerpt: "Masked-reconstruction pretraining on point-level SERS spectra — what it adds, what doesn't help, and how I tested it"
header:
  teaser: /assets/images/portfolio-model-comparison.png
toc: true
toc_sticky: true
---

## Background

Early in the project, deep learning lost. End-to-end CNNs, a Transformer, and a SimCLR-style contrastive model all trailed a regularized logistic regression on hand-built spectral features. I wrote that up as "evidence-based model selection".

That conclusion held for *those* models on *that* setup. What changed it was not a bigger network but a different way of learning the representation.

## Approach

- **Encoder**: ResNet18-1D on single-point spectra (each sample has many measurement points)
- **Pretraining**: masked reconstruction (contiguous blocks of each spectrum hidden and reconstructed), **no cancer labels**
- **Data**: training-fold points plus an out-of-cohort pool of spectra that never enter evaluation; re-pretrained for every seed × fold so test samples are never seen
- **Use**: encoder frozen → feature vector per point → averaged per sample → simple linear classifier

## What It Adds

Evaluated with multi-seed, patient-level cross-validation and paired comparisons on identical splits.

- **Same classifier, different input**: swapping the mean spectrum for SSL features improves cancer detection consistently across every seed, with the largest gain in early-stage pancreatic cancer
- **Replaces the ensemble**: a few learners on SSL features match a stacking ensemble that also used derivative and peak-table views, so the stack was dropped
- **Robustness to sensor lot**: under leave-one-sensor-lot-out evaluation the frozen pretrained encoder beats the same network trained from raw input, for both detection and cancer-type classification

## What Did Not Help

Rules were fixed before each run, including a project-wide practical-difference floor before any gain is claimed.

- **Bigger encoder**: 2× deeper (ResNet34-style) or 2× wider: no meaningful change. Capacity is not the bottleneck.
- **ResNet decoder for reconstruction**: consistently worse features. A decoder that can copy detail from skip-level feature maps leaves less for the pooled vector to carry.
- **On top of the frozen encoder**: MLP head, full fine-tuning, and point-level attention pooling: no gain over the linear head.
- **Larger pretraining pool** (re-measurements, QC-rejected spectra): no difference in a pilot.

## How I Work on This

- Every experiment is pre-registered (reservation → protocol commit → run) and logged to a database registry
- An independent audit pass re-checks every number against output files; when it finds an overclaim, the correction is appended rather than the original edited
- Comparisons report per-seed paired differences, not just a pooled confidence interval

## Next

Separating measurement state (lot, day, device) from sample content inside the encoder, so the representation is less sensitive to how a spectrum was measured.

`PyTorch` `ResNet-1D` `self-supervised learning` `masked reconstruction` `scikit-learn` `PostgreSQL`
