# Hybrid HHO-GWO: A Lightweight Optimization Framework for IoT Intrusion Detection

[![Zenodo — Revised Research Materials](https://zenodo.org/badge/DOI/10.5281/zenodo.24983648.svg)](https://doi.org/10.5281/zenodo.24983648)
[![Zenodo — Original Experimental Materials](https://zenodo.org/badge/DOI/10.5281/zenodo.23212241.svg)](https://doi.org/10.5281/zenodo.23212241)
[![License: MIT](https://img.shields.io/badge/Software%20License-MIT-yellow.svg)](https://opensource.org/license/mit)
[![Research Materials: CC BY 4.0](https://img.shields.io/badge/Research%20Materials-CC%20BY%204.0-blue.svg)](https://creativecommons.org/licenses/by/4.0/)

## Overview

This repository contains the official implementation, experimental results, supplementary analyses, and reproducibility materials accompanying the research manuscript:

> **Hybrid HHO-GWO: A Lightweight Optimization Framework for Simultaneous Feature Selection and Classifier Optimization in IoT Intrusion Detection**

**Journal:** Applied Artificial Intelligence  
**Manuscript ID:** 266261186

The proposed framework introduces a hybrid metaheuristic optimization strategy combining **Harris Hawks Optimization (HHO)** and **Grey Wolf Optimization (GWO)** to jointly optimize:

- Informative feature selection.
- Classifier selection.
- Classifier hyperparameters.
- Lightweight model construction.

The framework investigates the trade-offs between predictive performance, feature compactness, computational efficiency, and deployment suitability in Internet of Things (IoT) intrusion detection.

The experimental investigation includes independent packet-based and flow-based modeling, matched-budget optimizer comparisons, capture-held-out evaluation, statistical uncertainty analysis, unseen attack-family evaluation, external dataset transfer, and physical Raspberry Pi 5 benchmarking.

---

## Repository Update — December 8, 2026

**The additional research materials associated with the revised manuscript have been uploaded to GitHub and published as a new version of the Zenodo research archive.**

All nine newly generated supplementary ZIP archives are available in the GitHub `output` branch and in the published Zenodo revision record.

The updated research materials include:

- Additional experimental implementations.
- Capture-file-held-out packet and flow evaluations.
- Matched-budget optimizer comparisons.
- Feature-only and hyperparameter-only ablation studies.
- Fitness-weight sensitivity analyses.
- Multiple-seed statistical evaluations.
- Capture-level confidence intervals.
- Feature-selection stability measurements.
- Nested validation and decision-threshold optimization.
- False-positive and detection-recall trade-off analyses.
- Cross-dataset generalization evaluation.
- Class-prevalence sensitivity analysis.
- Random measurement-loss sensitivity analysis.
- Physical Raspberry Pi 5 benchmarking.
- Reconstructed flow prediction records.
- Updated publication figures and supplementary tables.
- Extended unseen attack-family evaluations.

The original six experiments are retained through the preceding Zenodo record for historical reproducibility and comparison with the additional evaluation protocols.

---

## Access to Code, Experimental Results, and Research Materials

The implementation and experimental materials are distributed through GitHub and versioned Zenodo records.

| Resource | Description | Access |
|---|---|---|
| GitHub repository | Main repository and project documentation | [GitHub](https://github.com/mahmoudrokaya/Hybrid-HHO-GWO) |
| GitHub output branch | Nine newly generated supplementary ZIP archives | [Output branch](https://github.com/mahmoudrokaya/Hybrid-HHO-GWO/tree/output) |
| Zenodo v3 | Revised experimental materials, Tables S1–S4, and Supplements S5–S12 | [10.5281/zenodo.24983648](https://doi.org/10.5281/zenodo.24983648) |
| Zenodo v2 | Original experimental archive, including the six original scripts | [10.5281/zenodo.23212241](https://doi.org/10.5281/zenodo.23212241) |
| Zenodo initial release | Initial public software release | [10.5281/zenodo.21225009](https://doi.org/10.5281/zenodo.21225009) |
| Zenodo concept DOI | Persistent identifier covering all published versions | [10.5281/zenodo.21225008](https://doi.org/10.5281/zenodo.21225008) |

For reproducibility and academic citation, users should cite the version-specific DOI corresponding to the research materials used.

The recommended DOI for the revised experimental materials is:

**https://doi.org/10.5281/zenodo.24983648**

---

## Highlights

- Hybrid Harris Hawks Optimization and Grey Wolf Optimization.
- Joint feature selection and hyperparameter optimization.
- Random Forest and Extra Trees classifier optimization.
- Independent packet-based and flow-based traffic evaluation.
- Capture-file-held-out evaluation protocols.
- Matched-budget optimizer benchmarking.
- Statistical uncertainty and feature-selection stability analysis.
- Workstation computational-efficiency assessment.
- Physical Raspberry Pi 5 benchmarking.
- Unseen attack-family and cross-dataset evaluation.
- Decision-threshold and false-positive trade-off analysis.
- Reproducibility-oriented experimental pipeline.
- Publicly archived implementations, predictions, tables, figures, and reports.
- Versioned research materials with checksum-based integrity verification.

---

## Repository and Research Archive Structure

The research materials are organized into the six original experiments and the additional supplementary experiments associated with the revised manuscript.

### Original Experimental Implementation

The six original experimental scripts are available in the `Codes` directory of the `CIC IoT.zip` archive deposited at:

https://doi.org/10.5281/zenodo.23212241

The original archive follows the experimental structure below:

```text
CIC IoT/
│
├── Codes/
│   ├── Experiment_1_CICIoT_Dataset_Audit_Attack_Selection.py
│   ├── Experiment_2_Baseline_DDoS_vs_Benign_Classification.py
│   ├── Experiment_3_Feature_Selection_HHO_GWO_Hybrid.py
│   ├── Experiment_4_Proposed_Hybrid_HHO_GWO_Lightweight_Model.py
│   ├── Experiment_5_Lightweight_Edge_Suitability.py
│   └── Experiment_6_Robustness_Across_Attack_Categories.py
│
├── Data/
│
└── Outputs/
    ├── Experiment1/
    ├── Experiment2/
    ├── Experiment3/
    ├── Experiment4/
    ├── Experiment5/
    └── Experiment6/
```

The original implementation is preserved to support historical reproducibility and comparison with the additional revision experiments.

### Revised Experimental Materials

The following nine supplementary ZIP archives are available through both the GitHub `output` branch and the Zenodo v3 record:

