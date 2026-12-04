---
title: "Research Roadmap: What I'm Learning Next"
date: 2026-04-07
categories:
  - notes
tags:
  - roadmap
  - clinical-ml
  - mlops
  - regulatory
  - xai
toc: true
toc_sticky: true
---

I keep a running list of things I'm trying to get better at. Posting it publicly is a forcing function: it makes the gaps concrete and turns vague "I should learn this someday" into something I can plan around.

This is the first version. Each section names a gap, why it matters for the kind of work I want to do (biomedical AI, especially clinical ML for cancer screening), what I plan to read or build, and what artifact I want to leave behind.

## 1. MLOps for clinical ML

**Why it matters.** A model that gets deployed to a clinical setting is not the same artifact as a model that wins an offline benchmark. It needs to be served reliably, versioned together with its training data, and monitored for drift — because spectral instruments age, patient populations shift, and silent degradation in a screening tool is a patient-safety issue.

**What I want to learn.** Model serving patterns (FastAPI, BentoML, Triton), data + model versioning (DVC, MLflow Model Registry), drift detection methods (population stability, KS tests, Evidently AI), and shadow deployment / canary patterns.

**Artifact I want to leave behind.** A small, end-to-end serving + monitoring demo on top of one of my SERS models, written up as a Notes post.

## 2. Clinical AI validation methodology

**Why it matters.** Most ML papers report a single AUC and call it a day. Clinicians and regulators want confidence intervals, calibration, decision-curve analysis, and statistical comparisons that account for paired evaluations. I already do some of this, but not as fluently as I want.

**What I want to learn.** Bootstrap confidence intervals (the right way, accounting for hierarchical sampling), DeLong's test for paired AUC comparison, calibration curves and Brier scores, decision-curve analysis, and net reclassification improvement.

**Artifact.** A reusable validation utility module I can drop into any clinical ML project, plus a Notes post explaining each method with worked examples.

## 3. Regulatory frameworks (SaMD)

**Why it matters.** If a model is going to be used to make clinical decisions, the path to deployment runs through regulatory frameworks — IEC 62304 for medical-device software lifecycle, SaMD guidance from IMDRF, and country-specific submissions (MFDS in Korea, FDA in the US, CE in the EU). Knowing this up front shapes how I document, version, and test models from day one, instead of retrofitting compliance later.

**What I want to learn.** IEC 62304 software lifecycle requirements, SaMD risk categorization, model traceability and change-control practices, and how validation evidence is structured for regulatory dossiers.

**Artifact.** A short Notes post mapping IEC 62304 lifecycle stages onto a typical ML project, written from a researcher's perspective rather than a compliance officer's.

## 4. Explainability beyond SHAP

**Why it matters.** SHAP is the default for tabular models, but for spectral data and clinical AI more broadly, we need explanations that connect model decisions to **mechanism** — which biochemical signals is the model using, and does that align with what we know about the disease? That's a different question than "which feature has the highest Shapley value."

**What I want to learn.** LIME for local explanations, attention visualization for transformer-based models, integrated gradients, concept-based explanations (TCAV), and saliency methods for 1D spectral data. Most importantly: how to compare these methods rigorously rather than just picking the prettiest visualization.

**Artifact.** A side-by-side comparison of explanation methods on the SERS multi-cancer model, with a discussion of which methods produce explanations that survive a domain-expert sanity check.

## 5. Large-scale spectral data pipelines

**Why it matters.** Today my pipelines handle ~1,700 patients comfortably. To scale to prospective studies and post-market surveillance, I need pipelines that handle 10k–100k patients efficiently — which means thinking about parallel preprocessing, efficient storage formats, and incremental processing rather than full reruns.

**What I want to learn.** Polars / DuckDB for tabular pipelines, Parquet + columnar layouts for spectral data, Dask or Ray for distributed preprocessing, and incremental QC pipelines with proper lineage tracking.

**Artifact.** A refactored version of my SERS preprocessing pipeline that demonstrates the patterns above on a synthetic 10k-patient dataset.

## 6. Foundational AI knowledge

**Why it matters.** It's easy to use modern AI tools without ever revisiting the fundamentals — and that's how you end up with subtle mistakes and shallow intuitions. I want to keep deepening the theoretical and methodological base.

**What I want to learn.** Probabilistic modeling (PRML, Murphy), modern deep learning theory (generalization, double descent, scaling laws), causal inference for clinical data (Hernán & Robins), and self-supervised / foundation-model approaches that might be relevant for spectroscopic data.

**Artifact.** Reading notes posted here as I work through specific chapters or papers — not exhaustive summaries, but the parts that change how I think.

## How I'll keep this honest

This roadmap will be wrong in places, and parts of it will get reordered as I find that some gaps matter more than I thought. I'll update it openly rather than quietly editing the past — that's the whole point of putting it on the website instead of in a private notebook.
