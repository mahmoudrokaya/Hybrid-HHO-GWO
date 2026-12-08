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

```text
Revision Materials/
│
├── Figures and supplementary tables.zip
├── Supplement S5 - flow experiment.zip
├── Supplement S6 - flow threshold follow-up.zip
├── Supplement S7 - flow false-positive trade-off.zip
├── Supplement S8 - additional reviewer experiments.zip
├── Supplement S9 - capture-held-out packet experiment.zip
├── Supplement S10 - packet ablations and sensitivity.zip
├── Supplement S11 - Experiment 4 flow prediction replay.zip
└── Supplement S12 - transfer to six unseen packet attack families.zip
```

The Zenodo revision record additionally includes:

```text
LICENSE-SOFTWARE-MIT.txt
README - revision materials.txt
SHA256SUMS.txt
```

The supplementary archives contain the implementations, experimental configurations, archived outputs, partition information, statistical analyses, and documentation supporting the revised manuscript.

---

## Supplementary Materials

| Supplementary archive | Description |
|---|---|
| Figures and supplementary tables | Updated publication figures, Tables S1–S4, experimental summaries, and reconstructed partition information. |
| Supplement S5 | Capture-file-held-out flow evaluation, matched-budget optimizer comparisons, penalty sensitivity, statistical uncertainty, and convergence analysis. |
| Supplement S6 | Nested flow evaluation, inner capture validation, decision-threshold selection, and matched baseline comparisons. |
| Supplement S7 | False-positive and detection-recall trade-off analysis using validation-based threshold retention rules. |
| Supplement S8 | Additional reviewer-requested experiments, unseen-family flow evaluation, external dataset transfer, prevalence sensitivity, measurement-loss sensitivity, and Raspberry Pi 5 benchmarking. |
| Supplement S9 | Capture-file-held-out packet evaluation with matched random-search and full-feature Random Forest baselines. |
| Supplement S10 | Packet optimizer ablation studies, penalty-weight sensitivity, multiple-seed evaluation, and feature-selection stability. |
| Supplement S11 | Reconstruction of Experiment 4 flow predictions and verification of corrected classification metrics. |
| Supplement S12 | Packet-model transfer to six attack families excluded from training, including matched baseline comparisons and family-level uncertainty analysis. |

All supplementary archives are publicly available at:

- GitHub: https://github.com/mahmoudrokaya/Hybrid-HHO-GWO/tree/output
- Zenodo: https://doi.org/10.5281/zenodo.24983648

---

## Dataset

The six original experiments used the packet-based and flow-based feature files of **CIC IoT-DIAD 2024** from the Canadian Institute for Cybersecurity, University of New Brunswick.

Official dataset source:

https://www.unb.ca/cic/datasets/iot-diad-2024.html

The dataset includes:

- Packet-based traffic representations.
- Flow-based traffic representations.
- Traffic collected from 105 IoT devices.
- 33 attack subtypes.
- Seven attack families.
- Benign traffic.

The attack families include:

- Distributed Denial-of-Service (DDoS).
- Denial-of-Service (DoS).
- Mirai.
- Reconnaissance.
- Spoofing.
- Web-Based attacks.
- Brute Force attacks.

Both packet-based and flow-based branches are processed independently because they exhibit distinct structural characteristics, feature representations, and predictive behavior.

The experiments do not fuse the predictions of the two branches into a combined detector.

### External Dataset

The revised experimental framework additionally uses a selected cohort from **CSE-CIC-IDS2018** to investigate cross-dataset transfer and distribution-shift limitations.

Official dataset source:

https://www.unb.ca/cic/datasets/ids-2018.html

Third-party datasets remain subject to their respective providers' licensing and distribution conditions.

---

## Methodology

The experimental framework consists of six original experiments and additional validation experiments introduced during manuscript revision.

### Experiment 1 — Dataset Audit and Attack Selection

**Purpose**

- Audit the CIC IoT-DIAD 2024 packet and flow feature files.
- Inspect attack distributions.
- Compare packet-based and flow-based branches.
- Analyze feature schemas.
- Evaluate missing values.
- Determine suitable attack families.

**Outputs**

- Dataset summaries.
- Feature inventories.
- Attack distributions.
- Packet-flow comparisons.
- Missing-value analyses.
- Source-file inventories.

### Experiment 2 — Baseline DDoS Detection

**Baseline classifiers**

- Random Forest.
- Extra Trees.
- Logistic Regression.

**Evaluation metrics**

- Accuracy.
- Precision.
- Recall.
- F1-score.
- ROC-AUC.

**Purpose**

Establish baseline classification performance before feature selection and joint optimization.

### Experiment 3 — Feature Selection Benchmark

**Feature-selection methods**

- All Features.
- Mutual Information.
- Random Forest Importance.
- Harris Hawks Optimization.
- Grey Wolf Optimization.
- Hybrid HHO-GWO.

**Evaluation metrics**

- Accuracy.
- Macro-F1.
- ROC-AUC.
- Feature reduction.
- Optimization time.

**Purpose**

Evaluate the trade-offs between predictive performance, feature compactness, and optimization cost across competing feature-selection approaches.

### Experiment 4 — Proposed Hybrid HHO-GWO Framework

This experiment represents the original joint optimization component of the proposed framework.

The optimization variables include:

- Feature subset.
- Number of estimators.
- Maximum tree depth.
- Minimum split size.
- Minimum leaf size.
- Maximum feature ratio.
- Classifier type.

The evaluation includes:

- Accuracy.
- Macro-F1.
- Recall.
- False-positive rate.
- ROC-AUC.
- Feature reduction.
- Training time.
- Inference time.
- Optimization history.

The corrected flow classification results are supported by the reconstructed prediction records and replay implementation provided in Supplement S11.

### Experiment 5 — Lightweight Model and Computational-Efficiency Assessment

Evaluates the computational characteristics of the original optimized models using workstation-based measurements.

**Compared models**

- Full-feature model.
- Hybrid HHO-GWO optimized model.

**Measured quantities**

- Peak traced memory.
- Serialized model size.
- Model-fitting time.
- Batch prediction time.
- Latency per sample.
- Accuracy retention.
- Macro-F1 retention.

Additional physical edge-device measurements are provided in Supplement S8.

### Experiment 6 — Generalization Across Attack Categories

**Training categories**

- DDoS.
- Benign.

**Previously unseen attack families**

- DoS.
- Mirai.
- Reconnaissance.
- Spoofing.
- Web-Based.
- Brute Force.

**Purpose**

Investigate the extent to which models trained on DDoS-versus-Benign traffic can detect attack families excluded from training.

The revised framework extends this investigation through capture-held-out evaluations, matched baseline comparisons, family-level metrics, and uncertainty analyses.

---

## Additional Experiments Introduced During Revision

### Capture-File-Held-Out Flow Evaluation

The additional flow experiments investigate classification performance using source-file-disjoint training, validation, and test partitions.

The evaluation includes training-only preprocessing, matched optimization budgets, multiple optimizer seeds, feature-selection stability, capture-level uncertainty estimates, and convergence histories.

**Associated materials:** Supplement S5.

### Nested Flow Evaluation and Threshold Optimization

The nested evaluation introduces inner capture validation for model configuration and decision-threshold selection.

The outer test captures are excluded from candidate selection and threshold fitting.

The experiments investigate Macro-F1, detection recall, false-positive rates, matched baseline comparisons, and validation-based operating-threshold selection.

**Associated materials:** Supplements S6 and S7.

### Extended Optimizer Comparisons

The revised framework includes matched-budget comparisons involving:

- Harris Hawks Optimization.
- Grey Wolf Optimization.
- Hybrid HHO-GWO.
- Random Search.
- Particle Swarm Optimization.
- Genetic Algorithm.
- Differential Evolution.
- Alternating PSO-GWO.

The flow optimizer comparisons use a common search space, fitness function, data partitions, and evaluation budget.

Feature-only and hyperparameter-only controls are also included to distinguish the effects of different optimization components.

**Associated materials:** Supplements S5 and S10.

### Fitness-Weight Sensitivity Analysis

The additional experiments investigate the influence of feature-reduction and model-complexity penalties on classification performance, feature compactness, model complexity, optimization behavior, and feature-selection stability.

**Associated materials:** Supplements S5 and S10.

### Physical Raspberry Pi 5 Benchmarking

The revised framework includes benchmarking on a physical Raspberry Pi 5 platform.

The measurements include:

- Flow-processing throughput.
- Batch-processing latency.
- CPU utilization.
- Energy consumption.
- Model-processing efficiency.

The benchmark processes pre-extracted flow records and includes parsing, imputation, classifier inference, and decision thresholding.

Live network capture and feature extraction are outside the measured processing boundary.

**Associated materials:** Supplement S8.

### Capture-File-Held-Out Packet Evaluation

The additional packet experiments investigate model performance when entire source files are excluded from training and validation.

The evaluation includes file-disjoint partitioning, training-only preprocessing, matched optimizer comparisons, random-search and full-feature baselines, multiple seeds, capture-level confidence intervals, and feature-selection stability.

**Associated materials:** Supplements S9 and S10.

### Extended Generalization and Robustness Assessment

The revised framework investigates generalization through:

- Capture-held-out unseen-family flow evaluation.
- Capture-held-out unseen-family packet evaluation.
- External dataset transfer.
- Class-prevalence sensitivity.
- Random measurement-loss sensitivity.
- Family-level classification metrics.
- Matched baseline comparisons.

These experiments characterize both successful transfer and generalization failures.

Random measurement-loss experiments are not equivalent to adversarial attack evaluation.

**Associated materials:** Supplements S8 and S12.

### Flow Prediction Reconstruction

The original Experiment 4 flow classification metrics were reconstructed using the archived model configuration and reconstructed data partitions.

The supplementary materials include source-file identifiers, record identifiers, true labels, predicted labels, prediction probabilities, corrected classification metrics, and the prediction replay implementation.

The reconstructed predictions reproduce the archived aggregate confusion-matrix counts and corrected classification metrics. The original historical prediction log was unavailable.

**Associated materials:** Supplement S11.

---

## Hybrid HHO-GWO Optimization

The proposed optimizer combines two population-based metaheuristic search strategies.

### Harris Hawks Optimization

HHO contributes search mechanisms intended to support:

- Adaptive exploration.
- Local exploitation.
- Exploration of alternative candidate solutions.

### Grey Wolf Optimization

GWO contributes:

- Leadership-guided search.
- Population-based candidate updating.
- Exploitation of promising search regions.

### Hybrid Optimization Strategy

Each candidate solution represents:

- A feature-selection mask.
- A classifier family.
- Classifier hyperparameters.

The optimization objective balances:

- Macro-F1 classification performance.
- Selected-feature ratio.
- Tree-ensemble complexity.

The revised manuscript provides the mathematical formulation, switching strategy, mixed-variable decoding, penalty definitions, stopping conditions, and algorithm pseudocode.

The supplementary experiments investigate whether hybridization provides measurable advantages over individual optimizers and simpler search alternatives.

The reported results demonstrate feature-compactness and computational trade-offs but do not establish universal superiority of the hybrid update mechanism.

---

## Experimental Pipeline

### Original Experimental Pipeline

```text
Dataset Audit
        │
        ▼
Baseline Classification
        │
        ▼
Feature Selection Benchmark
        │
        ▼
Hybrid HHO-GWO Joint Optimization
        │
        ▼
Workstation Computational Assessment
        │
        ▼
Cross-Attack Generalization Analysis
```

### Extended Revision Pipeline

```text
Source-File Inventory
        │
        ▼
Capture-File-Held-Out Partitioning
        │
        ▼
Training-Only Preprocessing
        │
        ▼
Matched-Budget Optimizer Comparisons
        │
        ▼
Nested Validation and Threshold Selection
        │
        ▼
Outer-Test Evaluation
        │
        ▼
Statistical and Sensitivity Analysis
        │
        ▼
Unseen-Family and External Dataset Evaluation
        │
        ▼
Physical Raspberry Pi 5 Benchmarking
```

The extended pipeline summarizes the additional experimental components. Individual supplementary experiments implement the relevant subsets of these stages.

---

## Main Contributions

- Structural analysis of CIC IoT-DIAD 2024.
- Independent packet-based and flow-based intrusion-detection modeling.
- Unified feature selection and classifier hyperparameter optimization.
- Hybrid HHO-GWO search within a mixed-variable optimization space.
- Matched-budget comparisons with established optimization methods.
- Feature-only and hyperparameter-only ablation studies.
- Capture-file-held-out evaluation protocols.
- Nested validation and decision-threshold optimization.
- Statistical uncertainty and feature-selection stability analysis.
- Computational-efficiency and feature-compactness assessment.
- Physical Raspberry Pi 5 benchmarking.
- Unseen attack-family and cross-dataset generalization assessment.
- Transparent reporting of false-positive rates and generalization limitations.
- Public distribution of implementations, configurations, experimental outputs, and prediction records through GitHub and Zenodo.

---

## Requirements

Python 3.10 or later is recommended for the original experimental scripts.

Experiment-specific Python and package versions should follow the documentation included in the corresponding supplementary archive.

### Main Libraries

```text
numpy
pandas
scikit-learn
matplotlib
scipy
```

The implementations also use standard Python modules, including:

```text
pathlib
pickle
json
```

Install the main dependencies using:

```bash
pip install -r requirements.txt
```

Some supplementary experiments may require additional dependencies or specific package versions.

The Experiment 4 flow prediction replay uses **scikit-learn 1.7.2** to reproduce the archived aggregate results.

---

## Running the Original Experiments

1. Download `CIC IoT.zip` from the original experimental archive:

   https://doi.org/10.5281/zenodo.23212241

2. Extract the archive.
3. Obtain the required CIC IoT-DIAD 2024 dataset.
4. Configure the input and output paths.
5. Install the required dependencies.
6. Navigate to the `Codes` directory.

Execute the original experiments in the following order:

```bash
python Experiment_1_CICIoT_Dataset_Audit_Attack_Selection.py
python Experiment_2_Baseline_DDoS_vs_Benign_Classification.py
python Experiment_3_Feature_Selection_HHO_GWO_Hybrid.py
python Experiment_4_Proposed_Hybrid_HHO_GWO_Lightweight_Model.py
python Experiment_5_Lightweight_Edge_Suitability.py
python Experiment_6_Robustness_Across_Attack_Categories.py
```

---

## Running the Additional Experiments

The additional experimental implementations and archived results are publicly available through two complementary distribution channels.

### Option 1 — GitHub Output Branch

https://github.com/mahmoudrokaya/Hybrid-HHO-GWO/tree/output

Download the required ZIP archive directly or clone the branch using:

```bash
git clone --branch output --single-branch https://github.com/mahmoudrokaya/Hybrid-HHO-GWO.git Hybrid-HHO-GWO-output
```

### Option 2 — Versioned Zenodo Research Archive

Download the supplementary materials from the published revision record:

https://doi.org/10.5281/zenodo.24983648

This version was published on December 8, 2026, and provides a persistent, citable archive of the additional experimental materials.

### Execution Procedure

For each supplementary experiment:

1. Download the corresponding ZIP archive.
2. Extract the archive into a separate directory.
3. Read the accompanying README or execution instructions.
4. Install the experiment-specific dependencies.
5. Configure the dataset and output paths.
6. Execute the corresponding experimental scripts.
7. Compare the generated outputs with the archived reference results.

Some experiments require source datasets, previously generated artifacts, or platform-specific configurations.

---

## Generated Outputs

Depending on the experiment, the implementations generate or provide:

```text
tables/
figures/
reports/
results/
models/
Excel workbooks
CSV summaries
JSON configurations
Markdown reports
```

The outputs include:

- Dataset audit results.
- Source-file inventories.
- Experimental partition information.
- Feature-selection results.
- Selected feature lists.
- Optimized classifier configurations.
- Optimization histories.
- Convergence analyses.
- Confusion matrices.
- ROC statistics.
- Classification reports.
- Prediction probabilities.
- Multiple-seed experimental results.
- Confidence intervals.
- Feature-selection stability measurements.
- Fitness-weight sensitivity results.
- False-positive trade-off analyses.
- Cross-family generalization results.
- External dataset evaluation results.
- Workstation computational metrics.
- Raspberry Pi 5 benchmarking results.
- Publication-ready figures and supplementary tables.

---

## Reproducibility

The research archives preserve both the original experimental materials and the additional revision experiments.

### Original Experiments

The original experiments use documented random seeds, row-level data partitioning, independent packet and flow evaluation, and automated result generation.

In the original row-level experiments, some preprocessing operations were performed before data partitioning. Consequently, these results should be interpreted as historical or exploratory evaluations involving observations from shared source files.

The original implementations and supporting materials are available at:

https://doi.org/10.5281/zenodo.23212241

### Revised Experiments

The additional experiments incorporate:

- Source-file-disjoint data partitioning.
- Training-only preprocessing.
- Explicit training, validation, and test assignments.
- Matched optimization budgets.
- Multiple optimizer seeds.
- Archived model configurations.
- Capture-level statistical uncertainty.
- Feature-selection stability measurements.
- Validation-based decision-threshold selection.
- Matched baseline comparisons.
- Archived predictions and experimental outputs.

The supplementary archives contain the implementations and supporting materials needed to investigate and reproduce the reported analyses, subject to dataset availability, software compatibility, and experiment-specific requirements.

The revised research materials are publicly available at:

https://doi.org/10.5281/zenodo.24983648

### Integrity and Verification

The Zenodo v3 record includes a SHA-256 checksum manifest:

```text
SHA256SUMS.txt
```

Users can verify downloaded research materials against the corresponding entries in the manifest.

On Linux systems, checksum verification can be performed using:

```bash
sha256sum -c SHA256SUMS.txt
```

Files retained in the preceding research archive may also be required for complete manifest verification.

The archived experimental results allow users to inspect reported metrics without necessarily repeating every computationally intensive optimization experiment.

### Versioned Research Archives

| Version | Publication date | DOI |
|---|---|---|
| v3 — Revised research materials | December 8, 2026 | [10.5281/zenodo.24983648](https://doi.org/10.5281/zenodo.24983648) |
| v2 — Original experimental archive | October 7, 2026 | [10.5281/zenodo.23212241](https://doi.org/10.5281/zenodo.23212241) |
| v1.0.0 — Initial public release | July 6, 2026 | [10.5281/zenodo.21225009](https://doi.org/10.5281/zenodo.21225009) |

The persistent concept DOI covering all versions is:

https://doi.org/10.5281/zenodo.21225008

---

## Interpretation and Limitations

The framework investigates the relationship between classification performance, feature compactness, optimization strategy, and computational efficiency.

The revised experimental results demonstrate that:

- Feature reduction does not necessarily improve all computational metrics.
- The hybrid optimizer does not consistently outperform GWO or random search.
- Capture-held-out evaluation provides a more demanding assessment than random row-level partitioning.
- Generalization performance varies substantially across unseen attack families.
- High detection recall can be accompanied by substantial false-positive rates.
- External dataset transfer remains challenging.
- Selected feature subsets can vary across independent optimizer runs.
- Source-file separation does not necessarily establish complete device-level or recording-session independence.
- Raspberry Pi 5 benchmarking demonstrates processing efficiency for pre-extracted flow records rather than complete live intrusion-detection deployment.

These limitations are explicitly documented in the revised manuscript and supporting experimental materials.

---

## Citation

If you use this repository, its implementation, or its supplementary experimental materials, please cite the associated manuscript:

```text
Rokaya, M., Ibrahim, D., Mahmoud, B., Alwateer, M.,
Alalwany, E., Almars, A. M., Khedr, W. I.,
Alyanbaawi, A., Elmarhomy, G., and Atlam, E.-S.

Hybrid HHO-GWO: A Lightweight Optimization Framework
for Simultaneous Feature Selection and Classifier
Optimization in IoT Intrusion Detection.

Applied Artificial Intelligence.
Manuscript ID: 266261186.
Manuscript under revision, 2026.
```

### Revised Research Materials

When using the additional experimental materials, cite the published Zenodo v3 record:

https://doi.org/10.5281/zenodo.24983648

```bibtex
@misc{hybrid_hho_gwo_revision_2026,
  title     = {Hybrid HHO-GWO: Revised Experimental and
               Reproducibility Materials},
  author    = {Rokaya, Mahmoud},
  year      = {2026},
  month     = {December},
  publisher = {Zenodo},
  version   = {v3},
  doi       = {10.5281/zenodo.24983648},
  url       = {https://doi.org/10.5281/zenodo.24983648}
}
```

### Original Experimental Materials

When using the original six experimental implementations, cite:

https://doi.org/10.5281/zenodo.23212241

### All Versions

To reference the research archive independently of a specific version, use:

https://doi.org/10.5281/zenodo.21225008

Please also cite the relevant dataset publications when using the associated experimental data.

The final manuscript citation and publication DOI will be updated following publication.

---

## License

The software implementations are distributed under the **MIT License**.

The author-created research materials in the revised Zenodo record are distributed under the **Creative Commons Attribution 4.0 International License (CC BY 4.0)**.

The revised Zenodo record includes a separate MIT software license notice:

```text
LICENSE-SOFTWARE-MIT.txt
```

Third-party datasets remain subject to their original providers' licensing and distribution conditions.

- MIT License: https://opensource.org/license/mit
- CC BY 4.0: https://creativecommons.org/licenses/by/4.0/

---

## Contact

**Dr. Mahmoud Rokaya**

Associate Professor

College of Computers and Information Technology

Taif University

Saudi Arabia

GitHub:

https://github.com/mahmoudrokaya

Email:

mahmoudrokaya@tu.edu.sa

---

## Repository and Research Archive Status

| Component | Status |
|---|---|
| Original experimental framework | Available |
| Original six experimental scripts | Archived in CIC IoT.zip |
| Revised experimental implementations | Uploaded and published |
| Additional experimental results | Uploaded and published |
| Nine supplementary ZIP archives | Available on GitHub and Zenodo |
| Updated figures and supplementary tables | Published |
| Capture-held-out evaluations | Included |
| Statistical and sensitivity analyses | Included |
| Raspberry Pi 5 benchmarking | Included |
| Reconstructed flow predictions | Included |
| Extended unseen-family evaluations | Included |
| SHA-256 checksum manifest | Published |
| MIT software license notice | Published |
| CC BY 4.0 research materials license | Published |
| Version-specific revision DOI | Assigned |
| Public access to revised materials | Enabled |

**All nine newly generated supplementary ZIP archives associated with the revised manuscript have been uploaded to the GitHub output branch and published in the Zenodo v3 research record.**

**Revision DOI:** https://doi.org/10.5281/zenodo.24983648

**Last updated: December 8, 2026.**
