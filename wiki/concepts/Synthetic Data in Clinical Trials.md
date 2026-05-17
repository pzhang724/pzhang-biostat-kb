---
title: "Synthetic Data in Clinical Trials"
type: concept
tags: [synthetic-data, privacy, data-sharing, simulation, clinical-trials, regulatory, r-packages]
created: 2026-05-17
updated: 2026-05-17
sources: 1
---

# Synthetic Data in Clinical Trials

Algorithmically generated datasets that statistically mimic real clinical trial data without containing actual patient records.

## Overview

Synthetic data occupies a middle ground between fully simulated data (generated from assumed distributions, used in power calculations) and real patient data (collected during the trial, protected under HIPAA/GDPR). Synthetic data is *derived from* real data: it learns the joint distribution of variables in a source dataset and generates new records that preserve statistical patterns — correlations, marginal distributions, missingness mechanisms — without being traceable to any individual patient.

In the clinical trial context, synthetic data addresses a persistent tension: regulators, methods researchers, package developers, and educators all need access to realistic-looking clinical datasets, but sharing actual trial data creates privacy and legal risk. Synthetic data allows data holders to publish or share datasets that are statistically useful but not re-identifiable.

The R Consortium's [[R Consortium Pilot 7 — Synthetic Data]] pilot specifically demonstrates this workflow in a regulatory submission context, showing how synthetic CDISC-structured datasets can be generated from real trial data and shared for review purposes.

## Generation Methods

### CART-Based Synthesis (synthpop approach)

The most widely used approach in pharma. Classification and Regression Trees (CART) model each variable conditioned on all previously synthesized variables. No distributional assumptions needed; handles mixed-type data naturally.

- **R package**: `{synthpop}` (`syn()` function)
- **Strengths**: Flexible, handles interactions automatically, works well with clinical data complexity
- **Weaknesses**: Can overfit to small datasets; slow for large datasets (> 100K rows)

### Parametric Synthesis

Fit standard distributions (normal, gamma, Poisson, etc.) and correlation structure (e.g., Gaussian copula) to the real data, then sample from the fitted model. Faster and more interpretable than CART but requires distributional assumptions.

- **R packages**: `{simstudy}` (trial simulation), `{mvtnorm}`, `{copula}`
- **Strengths**: Transparent assumptions; fast; easy to control marginal distributions
- **Weaknesses**: May miss complex interactions; assumes parametric families

### Sequential Regression (multiple imputation framework)

Treat each variable as a "missing" variable and impute it using multiple imputation techniques (e.g., predictive mean matching, logistic regression). Similar spirit to CART but uses standard MI machinery.

- **R package**: `{mice}` can be adapted for synthesis

### Deep Learning / GAN-Based Synthesis

Generative Adversarial Networks (GANs) or Variational Autoencoders (VAEs) trained on the real data. High fidelity for complex patterns but require large datasets and are harder to audit.

- **Packages**: Python-dominant (`SDV`, `ctgan`); limited R support
- **Regulatory caution**: Harder to explain to FDA; black-box generation may be harder to validate

## Key Concepts

### Utility

A synthetic dataset is only useful if it produces similar analytical results as the original. Utility metrics include:

| Metric | Description |
|--------|-------------|
| **pMSE** (propensity score MSE) | Train a classifier to distinguish real vs. synthetic; good synthesis → classifier can't tell them apart (pMSE ≈ 0) |
| **Standardized mean differences** | Compare marginal distributions variable-by-variable |
| **Regression coefficient similarity** | Key regression outputs (HR, OR, β) should replicate |
| **KM curve overlap** | Time-to-event curves should visually and statistically match |

### Privacy / Re-identification Risk

Synthetic data is not automatically safe. Risks include:
- **Membership inference**: Can an adversary determine whether a specific person was in the training data?
- **Attribute inference**: Given some known attributes, can the adversary infer sensitive ones?
- **Nearest-neighbor attack**: Are any synthetic records essentially identical to real records?

The `{synthpop}` package includes utility and disclosure risk functions (`utility.tables()`, `disclosure()`).

### CDISC Conformance

For regulatory submission contexts, synthetic datasets must still conform to SDTM and ADaM structure: correct domain variables, controlled terminology, proper relationships between datasets. Generating realistic synthetic data that also passes Pinnacle 21 validation adds a layer of complexity beyond purely statistical synthesis.

## Software

| Package | Language | Method | Primary Use |
|---------|----------|--------|-------------|
| `synthpop` | R | CART / parametric | General tabular synthesis; pharma-friendly |
| `simstudy` | R | Parametric | Clinical trial simulation and planning |
| `mice` | R | Sequential regression | Can be adapted for synthesis |
| `copula` | R | Copula | Multivariate continuous data |
| `SDV` | Python | GAN / CTGAN | Complex tabular synthesis |
| `faker` | Python/R | Rule-based | Realistic-looking demographic fields |

## Use Cases in Clinical Trials

1. **Data sharing for regulatory review**: Share synthetic datasets with external reviewers without exposing real patient data (Pilot 7 context)
2. **Software testing**: Pharma companies need realistic clinical datasets to develop and test R packages (`{admiral}`, `{tern}`, etc.) without using proprietary patient data
3. **Training and education**: Synthetic CDISC datasets for teaching data standards and programming
4. **Internal QA/QC**: Test statistical programs against synthetic data before production runs on real data
5. **Augmentation for rare events**: Augment sparse subgroups (rare disease endpoints, specific adverse events) for exploratory analyses — though this requires careful labeling and regulatory disclosure

## Regulatory Landscape

- **FDA**: No explicit guidance on synthetic data submission acceptability as of 2026; Pilot 7 represents a test case
- **EMA**: Published guidance on synthetic data for sharing (relevant to patient-level data sharing obligations)
- **PMDA**: Japan; less public guidance available
- **ICH E9(R1)**: Estimand framework does not directly address synthetic data, but the concept of population inference is relevant — synthetic data must represent the same estimand population as the real trial

## Key Assumptions and Cautions

- Synthetic data should not be used to derive regulatory conclusions; it is a tool for process demonstration, sharing, and software testing
- Utility is conditional on the method and the source data; always validate analytically
- More variables → harder synthesis; missingness patterns are particularly challenging
- The legal framework for treating synthetic data as non-personal data is jurisdiction-specific

## Connections

- Implemented in: [[R Consortium Pilot 7 — Synthetic Data]]
- Related concept: [[CDISC ADaM]], [[CDISC SDTM]] — structural standards synthetic data must satisfy
- Related concept: [[Group Sequential Design]] — trial simulation (simstudy) overlaps with synthetic data tooling
- Related topic: [[Regulatory Data Submission Standards]] — the broader regulatory context
- Related entity: [[R Consortium Submissions Working Group]] — Pilot 7 parent organization
