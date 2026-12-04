---
title: "Research Roadmap: What I'm Learning Next"
date: 2026-12-04
last_modified_at: 2026-12-04
categories:
  - notes
tags:
  - roadmap
  - clinical-ml
  - mlops
  - representation-learning
toc: true
toc_sticky: true
---

I keep a running list of what I'm trying to get better at. Posting it is a forcing function: it turns "I should learn this someday" into something I can plan and check.

The first version (April 2026) listed six gaps. This is the December update: what got closed by real work, and what is next.

## What changed since April

- **Regulatory (SaMD)**: no longer a reading goal. I now work under IEC 62304 and IEC 62366-1 on the clinical app, including change control, traceability, usability files, and cybersecurity requirements. See [Clinical Analysis App](/portfolio/03-clinical-software/).
- **Validation methodology**: patient-level CV, multi-seed paired comparisons, leave-one-sensor-lot-out evaluation, and a fixed practical-difference floor are now the default for every experiment.
- **Data pipelines**: the manual, USB-based flow became a multi-site platform with automated ingestion and per-file provenance. See [Data Platform](/portfolio/02-clinical-data-platform/).
- **Self-supervised learning**: moved from "might be relevant" to the model behind the current detection score. See [Self-Supervised Spectral Encoder](/portfolio/04-dl-vs-classical/).

The biggest lesson of the year was not on the original list: most of the early performance came from collection site and sensor lot, not disease. Finding where a number comes from mattered more than any new model.

## Next

### 1. Representations that ignore how a spectrum was measured

The SSL features still carry sensor-lot information. Next is separating measurement state (lot, day, device) from sample content inside the encoder, and testing it with held-out lots and days, not just held-out patients.

### 2. Monitoring for measurement drift

Sensor lots and instruments change over time, and a screening tool can degrade silently. I want lot- and day-level drift monitoring tied to the provenance data the platform already records, with clear rules for when to recalibrate or retrain.

### 3. Calibration and clinical utility

AUC is not what a clinician uses. Calibration, decision-curve analysis, and operating-point choices per cancer type, reported with paired comparisons.

### 4. Explanations that survive a domain check

Which spectral regions drive the SSL-based score, and are they biochemistry or measurement artifacts? Comparing attribution methods on 1D spectra against standard-material peaks and known lot effects.

### 5. Causal thinking for confounding

Site, lot, and measurement day kept masquerading as signal. I want a more formal toolkit for this (causal graphs, matched designs) instead of finding each confounder after the fact.

## How I keep this honest

Parts of this list will be wrong. I update it openly, with what changed and why, rather than quietly rewriting the past.
