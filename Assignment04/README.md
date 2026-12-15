<p align="center"><img src="../assets/research_banner.svg" width="100%" alt="Research banner"></p>

# Final research paper & presentation

**Assignment 04 · AIC 401 · Bahria University Islamabad**

Muhammad Abdullah Abrar and Shehryar Zafar

[← Project home](../README.md)

## Research deliverables

| Artifact | Open |
|---|---|
| IEEE-style manuscript | [PDF](Improving_Cross_Dataset_Generalization_in_Parameter_Efficient_Log_Anomaly_Detection_through_Semantic_Normalization_and_Multi_Source_Training.pdf) |
| Editable LaTeX | [Overleaf-ready ZIP](Assignment04_Overleaf.zip) |
| Presentation | [PowerPoint](Research_Presentation.pptx) · [PDF](Research_Presentation.pdf) |
| Online manuscript | [Overleaf access instructions](Overleaf_Link.txt) |
| Code | [Baseline](../LogADReft_Reproduction.ipynb) · [Improved](../Assignment03/LogADReft_Improved.ipynb) |

## Abstract

This study investigates cross-system log anomaly detection through rule-based semantic normalization and multi-source training with RoBERTa-LoReFT. Five controlled experiments use HDFS and BGL as sources and Spirit as an unseen target. The combined method achieves AUROC 0.7844 and AP 0.2657 versus 0.7167 and 0.2059 for E1. However, its default-threshold binary F1 is zero; exploratory source-validation threshold selection yields F1 0.2719 versus 0.2840 for E1. The results support improved ranking rather than universal classification superiority.

## Methodology

![Experimental workflow](../Assignment03/diagrams/03_Experimental_Workflow.png)

## Results

| Experiment | Source | Normalized | AUROC | AP | F1 @ 0.5 |
|---|---|:---:|---:|---:|---:|
| E1 | HDFS | No | 0.7167 | 0.2059 | 0.0065 |
| E2 | HDFS | Yes | 0.6133 | 0.1412 | 0.0000 |
| E3 | BGL | No | 0.7353 | 0.2085 | 0.0065 |
| E4 | HDFS + BGL | No | 0.7282 | 0.2113 | 0.0066 |
| E5 | HDFS + BGL | Yes | 0.7844 | 0.2657 | 0.0000 |

![Ranking comparison](../Assignment03/results/figures/diagnostic_spirit_ranking_performance.png)

![Precision recall curves](../Assignment03/results/figures/diagnostic_spirit_precision_recall_curves.png)

## Evidence and reproducibility

[Training histories](../Assignment03/results/logs/) · [Prediction CSVs](../Assignment03/results/predictions/) · [Threshold analysis](../Assignment03/results/threshold_analysis/) · [Final audit](../Assignment03/results/final_audit/)

The final audit records 79 passed checks; this does not establish complete scientific validity. Single-seed evaluation, severe target truncation and baseline parity remain limitations.

## Suggested project citation

```bibtex
@misc{abrar2026logad,
  author = {Abrar, Muhammad Abdullah and Zafar, Shehryar},
  title = {Improving Cross-Dataset Generalization in
           Parameter-Efficient Log Anomaly Detection through
           Semantic Normalization and Multi-Source Training},
  year = {2026},
  howpublished = {Undergraduate research project, Bahria University Islamabad},
  url = {https://github.com/mabdullahabrar/DeepLearning-Paper}
}
```

This is an academic project, not a claim of peer-reviewed publication. See the manuscript for references and AI assistance disclosure.
