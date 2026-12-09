---
title: "C2Mamba: Cross-Timescale Consistent State-Space Models for Long-Sequence Modeling"
date: 2026-12-09
authors:
  - me
publication_types:
  - paper-conference
publication:
  name: AAAI Conference on Artificial Intelligence (accepted)
  short_name: "AAAI 2027 (accepted)"
abstract: >
  C2Mamba processes the same long sequence along parallel state trajectories
  that share continuous-time dynamics. Each branch uses a different
  discretisation to capture a distinct memory horizon, and a consistency
  objective aligns state evolution across timescales. The model is evaluated
  on long-term time-series forecasting and whole-slide pathology classification.
summary: >
  A selective state-space model that shares continuous-time dynamics across
  multiple timescales for efficient long-sequence modelling.
tags:
  - State Space Models
  - Long-Sequence Modelling
  - Time-Series Forecasting
  - Computational Pathology
featured: true
peer_reviewed: true
---

Shenglei Fang is the first author of this paper, which has been accepted at
AAAI 2027. The public PyTorch repository includes reference training scripts for
long-term forecasting and pathology multiple-instance learning.

[Code on GitHub](https://github.com/Fcam34/C2Mamba)
