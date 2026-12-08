# Assignment 03 — Improved Log Anomaly Detection

## Research Title

Improving Cross-Dataset Generalization in Parameter-Efficient
Log Anomaly Detection through Semantic Normalization and
Multi-Source Training

## Academic Information

- University: Bahria University, Islamabad H-11 Campus
- Department: Computer Science
- Course: Deep Learning (AIC 401)
- Class: BSCS 7A
- Instructor: Ma'am Nabeela Bibi
- Muhammad Abdullah Abrar — 01-134232-223
- Shehryar Zafar — 01-134232-236

## Overview

This project extends the LogADReft research implementation
by investigating semantic normalization and multi-source
training for cross-dataset log anomaly detection.

The proposed approach retains the RoBERTa-base backbone
and LoReFT interventions while modifying the input
preprocessing and training strategy.

HDFS and BGL are used as source datasets, while Spirit
is held out from training and validation.

## Research Objectives

- Investigate cross-dataset generalization.
- Evaluate semantic log normalization.
- Evaluate multi-source training.
- Conduct controlled ablation experiments.
- Analyze threshold-dependent and independent performance.
- Preserve parameter-efficient model adaptation.

## Experimental Configurations

| ID | Training Source | Semantic Normalization |
|----|-----------------|------------------------|
| E1 | HDFS | No |
| E2 | HDFS | Yes |
| E3 | BGL | No |
| E4 | HDFS + BGL | No |
| E5 | HDFS + BGL | Yes |

## Model Configuration

- Backbone: RoBERTa-base
- Adaptation method: LoReFT
- Transformer layers: 12
- Hidden dimension: 768
- Intervention rank: 8
- Trainable parameters: 739,682
- Maximum sequence length: 510
- Epochs: 3
- Learning rate: 0.0001
- Optimizer: AdamW
- Batch size: 16
- Gradient accumulation: 2
- Random seed: 42
- GPU: NVIDIA Tesla T4

## Dataset Configuration

Each experiment uses:

- Training sequences: 2,700
- Validation sequences: 300
- Test sequences per dataset: 3,000
- Controlled anomaly prevalence: 10%

Dataset source:
https://zenodo.org/records/8115559

Spirit is excluded from model training and validation.

## Main Results — Spirit Dataset

| Experiment | AUROC | Average Precision | Default Binary F1 |
|------------|-------|-------------------|-------------------|
| E1 | 0.7167 | 0.2059 | 0.0065 |
| E2 | 0.6133 | 0.1412 | 0.0000 |
| E3 | 0.7353 | 0.2085 | 0.0065 |
| E4 | 0.7282 | 0.2113 | 0.0066 |
| E5 | 0.7844 | 0.2657 | 0.0000 |

The proposed E5 configuration achieves the highest AUROC
and average precision among the five experiments.

Compared with E1, E5 achieves approximately:

- 9.44% relative AUROC improvement.
- 29.02% relative average precision improvement.

These improvements demonstrate better anomaly ranking,
but not superior default-threshold classification.

## Exploratory Threshold Analysis

Thresholds were selected using source-validation predictions
without using Spirit labels in the threshold search.

| Experiment | Threshold | Adjusted Binary F1 |
|------------|-----------|--------------------|
| E1 | 0.1252 | 0.2840 |
| E2 | 0.2838 | 0.0187 |
| E3 | 0.2039 | 0.1844 |
| E4 | 0.2261 | 0.1780 |
| E5 | 0.1601 | 0.2719 |

E5 achieves improved binary F1 relative to E4 but does
not outperform E1 on binary F1.

This analysis is exploratory and was conducted after
the initial test evaluation.

## Repository Structure

```text
Assignment03/
├── LogADReft_Improved.ipynb
├── backup/
├── checkpoints/
├── configs/
├── diagrams/
├── manifests/
├── report/
├── results/
├── requirements.txt
├── README.md
└── .gitignore
```

## Reproduction Instructions

1. Clone the repository.
2. Open LogADReft_Improved.ipynb in Google Colab.
3. Enable a GPU runtime.
4. Review the Google Drive paths in the notebook.
5. Execute the environment setup cells.
6. Execute dataset acquisition and preparation.
7. Execute model initialization and smoke testing.
8. Execute experiments E1 through E5.
9. Execute evaluation and diagnostic analysis.
10. Execute exploratory threshold analysis.
11. Execute the final reproducibility audit.

The notebook contains the original executed outputs.
Saved configurations and checkpoints are provided
for experimental inspection.

Exact reproduction may depend on package versions,
dataset availability and hardware configuration.

## Reproducibility Evidence

The recorded final audit passed 79 out of 79 checks.

Experimental evidence includes:

- Model configurations
- Dataset manifests
- Training histories
- Model checkpoints
- Prediction CSV files
- Evaluation tables
- Performance figures
- Threshold analysis
- Final audit summaries

## Limitations

- Single random seed.
- Subsampled datasets.
- Artificial anomaly prevalence.
- Severe sequence truncation on Spirit.
- Limited number of unseen target datasets.
- Exploratory threshold selection.
- Unresolved validation/checkpoint metric discrepancies.
- No claim of statistical significance.

## Conclusion

Semantic normalization combined with multi-source
training improves cross-dataset anomaly ranking
without increasing the trainable parameter count.

However, classification performance remains sensitive
to threshold selection and dataset distribution shifts.

## References and Attribution

Original research:
Lim, Y. F., Zhu, J., and Pang, G. (2025).
Adapting Large Language Models for Parameter-Efficient
Log Anomaly Detection.

https://doi.org/10.1007/978-981-96-8298-0_26

Original implementation:
https://github.com/mala-lab/LogADReft

Dataset:
https://zenodo.org/records/8115559

ReFT:
https://arxiv.org/abs/2404.03592

This repository contains an academic reproduction and
extension of the original research.

## AI Assistance Disclosure

ChatGPT assisted with code development, experimental
analysis, documentation and report drafting.
EOF
