# Lifecycle Risk (Retention / Activation / Winback)

**Status:** WIP (validated offline/batch; production integration pending)  
**Scope:** Analytics + ML layer only (commercial gym platform is private)  
**Goal:** Transform operational data into **analytics-ready features** and **risk/propensity scores** for lifecycle decision support.

---

## Overview
This repository contains the **analytics/ML layer** for a gym operations platform (the production system is a commercial product and remains private).  
It focuses on **data modeling, feature pipelines, model training/evaluation, and scoring outputs** that can be integrated into an operational system.

Use cases covered:
- **Non-renewal risk** (next-cycle churn probability)
- **Activation risk** (early inactivity / failure-to-activate)
- **Winback propensity** (reactivation likelihood within a target horizon)

---

## What you’ll find here
- Analytics schema and dataset builders
- Feature generation with **strict temporal validation** (no leakage)
- Baseline models + evaluation reports
- Batch/offline scoring scripts (integration adapters planned)

---

## Data
**Inputs (expected):**
- Membership cycles/plans
- Payments 
- Attendance events 
- Optional demographics 

**Privacy:** This repo contains **no PII**. Examples use **anonymized IDs** and/or **synthetic sample data**.

---

## Modeling approach (high level)
- Define the prediction unit 
- Build rolling-window features 
- Use **time-based splits** for evaluation
- Train baselines (e.g., Logistic Regression / tree-based)
- Evaluate with:
  - AUC / PR-AUC (as appropriate)
  - Top-K precision/recall for action policies
  - Calibration checks (optional)

---

## Current results (placeholder)
> Replace with results you can support with figures.
- Early churn is concentrated in the first month (observed on historical data).
- Activity streak and recency features provide strong lift for early risk.
- Models run as offline/batch scoring; production integration is pending.

---

## Repo structure
```text
.
├─ data/                      # synthetic or small sample data 
├─ notebooks/                 # EDA + experiments
├─ src/
│  ├─ datasets/               # dataset builders / schema
│  ├─ features/               # windowed features
│  ├─ models/                 # train/eval/score
│  ├─ monitoring/             # drift/SPC (optional)
│  └─ utils/
├─ reports/                   # metrics + figures + model cards
├─ requirements.txt
└─ README.md
