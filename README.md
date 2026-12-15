<p align="center"><img src="assets/research_banner.svg" alt="Cross-dataset log anomaly detection research banner" width="100%"></p>

<div align="center">

# Improving Cross-Dataset Generalization in Parameter-Efficient Log Anomaly Detection

**Semantic Normalization and Multi-Source Training**

Muhammad Abdullah Abrar · Shehryar Zafar  
Bahria University Islamabad · Deep Learning (AIC 401) · 2026

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white) ![Transformers](https://img.shields.io/badge/Transformers-FFD21E) ![LoReFT](https://img.shields.io/badge/LoReFT-rank%208-0891b2) ![LaTeX](https://img.shields.io/badge/LaTeX-008080?logo=latex)

[**Research paper**](Assignment04/Improving_Cross_Dataset_Generalization_in_Parameter_Efficient_Log_Anomaly_Detection_through_Semantic_Normalization_and_Multi_Source_Training.pdf) · [**Slides**](Assignment04/Research_Presentation.pdf) · [**LaTeX source**](Assignment04/Assignment04_Overleaf.zip) · [**Implementation**](Assignment03/LogADReft_Improved.ipynb)

</div>

## Research at a glance

| +9.44% | +29.02% | 77.63% fewer | 739,682 |
|:---:|:---:|:---:|:---:|
| Relative AUROC gain | Relative AP gain | False positives (adjusted) | Trainable parameters |

E5 versus the controlled HDFS baseline E1 on held-out Spirit. The false-positive reduction uses exploratory source-validation thresholds and comes with lower recall and binary F1. These are not gains over the published paper.

## Problem and approach

Log detectors can struggle when transferred to systems with different event vocabulary and anomaly patterns. We retain a frozen RoBERTa backbone with rank-8 LoReFT interventions and a trainable classifier, then investigate rule-based vocabulary normalization and fixed-budget multi-source training. Spirit is excluded from training and validation.

<p align="center"><img src="Assignment03/diagrams/02_Proposed_Architecture.png" alt="Proposed architecture" width="95%"></p>

## Experimental results

| Experiment | Source | Normalized | AUROC | AP | F1 @ 0.5 |
|---|---|:---:|---:|---:|---:|
| E1 | HDFS | No | 0.7167 | 0.2059 | 0.0065 |
| E2 | HDFS | Yes | 0.6133 | 0.1412 | 0.0000 |
| E3 | BGL | No | 0.7353 | 0.2085 | 0.0065 |
| E4 | HDFS + BGL | No | 0.7282 | 0.2113 | 0.0066 |
| E5 | HDFS + BGL | Yes | 0.7844 | 0.2657 | 0.0000 |

<p align="center"><img src="Assignment03/results/figures/diagnostic_spirit_ranking_performance.png" alt="Spirit AUROC and average precision comparison" width="95%"></p>

AP is average precision (stored as AUPRC in the CSV). E5 ranks anomalies best among the five runs but detects none at the default 0.5 threshold.

### Threshold trade-off

| Metric | E1 | E5 |
|---|---:|---:|
| Precision | 0.1844 | 0.2934 |
| Recall | 0.6167 | 0.2533 |
| Binary F1 | 0.2840 | 0.2719 |
| False positives | 818 | 183 |

<p align="center"><img src="Assignment03/results/threshold_analysis/figures/spirit_f1_threshold_comparison.png" alt="Default versus validation-selected F1" width="90%"></p>

Thresholds maximize source-validation F1; this analysis was motivated by the initial test results and is exploratory.

## Research journey

| Stage | Evidence |
|---|---|
| 01 — Proposal | Research gap and objectives summarized in the final manuscript |
| 02 — Reproduction | [Notebook](LogADReft_Reproduction.ipynb) · [Report](Paper-Report.pdf) · [Detailed reproduction notes](BASELINE_REPRODUCTION.md) · [Results](Results/) |
| 03 — Extension | [Experiment documentation](Assignment03/) · [Configurations](Assignment03/configs/) · [Results](Assignment03/results/) |
| 04 — Manuscript | [Research paper and presentation hub](Assignment04/) |

## Reproduce and inspect

Open the baseline or improved notebook in Colab with a GPU. Review data and Drive paths before running. The extension uses 2,700 training and 300 validation sequences, 3,000 test sequences per dataset, seed 42, three epochs, AdamW at 1e-4 and effective batch size 32. See [recorded settings](Assignment03/configs/full_training_config.json), [dependencies](Assignment03/configs/requirements.txt), [checkpoints](Assignment03/checkpoints/) and [audit](Assignment03/results/final_audit/). Raw datasets are obtained from the cited archive; Assignment 02 weights were not retained. Exact reruns depend on environment and data availability.

## Limitations

Single seed, one unseen target, controlled 10% anomaly prevalence, severe Spirit truncation, unresolved baseline parity and validation/checkpoint discrepancies. The hypothesis is partially supported; statistical significance and superiority over the published paper are not established.

## Research Team

| Researcher | Affiliation |
|---|---|
| Muhammad Abdullah Abrar | Bahria University Islamabad |
| Shehryar Zafar | Bahria University Islamabad |

**Course:** Deep Learning (AIC 401)

**Supervisor:** Ma'am Nabeela Bibi

**Academic Session:** Fall 2026

## Credits

Academic reproduction and extension of Lim, Zhu and Pang (PAKDD 2025): [paper](https://doi.org/10.1007/978-981-96-8298-0_26) · [original code](https://github.com/mala-lab/LogADReft). Data: [Le and Zhang, Zenodo 8115559](https://zenodo.org/records/8115559). Adaptation: [ReFT](https://arxiv.org/abs/2404.03592). AI assistance is disclosed in the manuscript.
