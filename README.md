# Phishing URL Explainability Study

This repository contains the notebooks and supporting files for our study
on explanation agreement, behavioral faithfulness, and cross-dataset
stability in phishing URL detection.

## Repository contents

- `notebooks/` — notebooks for the three research questions:
  - `RQ1_XAI_Agreement_Consensus.ipynb` — SHAP, LIME, and PFI ranking agreement and consensus.
  - `RQ2_Behavioral_Faithfulness_Redundancy.ipynb` — feature perturbation, behavioral faithfulness, and feature dependency analysis.
  - `RQ3_Cross_Dataset_Explanation_Stability.ipynb` — cross-dataset explanation stability analysis.
- `data/README.md` — dataset sources and instructions for preparing the data.
- `supplementary/` — tables and figures generated for the study.
- `requirements.txt` — Python packages required to run the notebooks.

## Datasets

The experiments use the PhiUSIIL dataset and the Phishing Attack Dataset (PAD).
The datasets are not included in this repository. See `data/README.md` for
their sources and preparation instructions.

## How to run

1. Install the required packages:

   ```bash
   pip install -r requirements.txt
