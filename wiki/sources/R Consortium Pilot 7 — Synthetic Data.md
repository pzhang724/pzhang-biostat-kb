---
title: "R Consortium Pilot 7 — Synthetic Data"
type: source
tags: [r-consortium, submissions, fda, synthetic-data, clinical-trials, privacy, data-sharing, regulatory]
created: 2026-05-17
updated: 2026-05-17
sources: 1
---

# R Consortium Pilot 7 — Synthetic Data

**Raw file**: GitHub repository (URL only — content not clipped to `raw/sources/`)  
**URL**: https://github.com/RConsortium/submissions-pilot7-synthetic-data  
**Author(s)**: R Consortium Submissions Working Group  
**Year**: 2026  
**Type**: other (open-source GitHub repository / pilot project)  
**Venue**: R Consortium Submissions Working Group (rconsortium.github.io/submissions-wg/)

> **Ingest note**: Repository content was not accessible during ingest (network fetch blocked in CI environment). This page is written from existing wiki context and domain knowledge about the pilot program and synthetic data methods. Refresh when raw source content becomes available.

## Summary

Pilot 7 is the seventh in the R Consortium Submissions Working Group's series of public, reproducible submission-like packages submitted to the FDA for review. Where earlier pilots demonstrated R-based TLG production (Pilot 1), Shiny apps (Pilots 2 & 4), R-built ADaM datasets (Pilot 3), and Dataset-JSON transport (Pilot 5), Pilot 7 specifically addresses **synthetic clinical data** — generating privacy-preserving synthetic versions of clinical trial datasets that maintain the statistical properties of the originals. The pilot demonstrates an R-based workflow for creating and validating synthetic data in a regulatory submission context.

## Key Points

- **Focus**: Generating synthetic clinical data using R, preserving statistical utility while protecting patient privacy
- **Context**: Builds on earlier pilots; likely uses the CDISC reference dataset (CDISCPILOT01 or similar) as the source to synthesize from
- **Regulatory angle**: Explores whether and how synthetic datasets can accompany or replace real patient data in regulatory submissions or shared review packages
- **R toolchain**: Expected to demonstrate R packages such as `{synthpop}`, `{simstudy}`, or purpose-built generation tools
- **Launched 2026**: Most recently launched pilot as of this wiki's current update

## Methods / Concepts Covered

- [[Synthetic Data in Clinical Trials]] — the core technical contribution; how synthetic data is generated, validated, and used in regulatory contexts
- [[CDISC SDTM]], [[CDISC ADaM]] — the data standards that synthetic datasets must conform to
- [[Dataset-JSON]] — likely transport format; builds on Pilot 5 infrastructure
- [[R Consortium Submissions Working Group]] — parent organization; Pilot 7 is the latest in the series

## Connections

- Extends: [[Introduction — R Submissions Working Group]] (the series overview source)
- Builds on: [[Breaking Free from the XPT — Dataset-JSON as Regulatory Transport]] (Pilot 5 technology)
- Related topic: [[Regulatory Data Submission Standards]]
- Emerging parallel: [[Paradigm Health — FDA Real-Time Review Collaboration (2026)]] (AI-based real-time review; Pilot 7 synthetic data addresses the related question of what data can be shared)

## Questions Raised

- Will the FDA's statistical review of Pilot 7 provide guidance on whether synthetic data can satisfy requirements for submission review packages?
- Which synthetic data generation method does the pilot use (CART-based via synthpop, parametric, GAN-based)?
- Does the pilot evaluate re-identification risk or utility metrics (e.g., propensity score overlap, pMSE)?
- Could synthetic CDISC datasets be used as publicly shareable reference datasets for validating R packages?
