# Resting-State EEG Analysis in Alzheimer's Disease, FTD, and Healthy Controls

## Overview
This project implements an end-to-end Python pipeline for analyzing clinical eyes-closed resting-state EEG recordings to identify spectral biomarkers differentiating Alzheimer's Disease (AD), Frontotemporal Dementia (FTD), and cognitively normal Healthy Controls (CN). The workflow covers signal quality control, Power Spectral Density (PSD) estimation, non-parametric group comparisons, and binary classification (CN vs. AD).

## Dataset
The analysis uses the publicly available **OpenNeuro ds004504 (v1.0.9)** dataset:
- **Participants:** 88 subjects in total — 36 Alzheimer's Disease (`AD`), 23 Frontotemporal Dementia (`FTD`), and 29 Healthy Controls (`CN`), with clinical metadata (age, sex, MMSE scores).
- **Acquisition:** 19-electrode 10–20 scalp montage with 2 reference electrodes (A1 & A2), sampled at 500 Hz during eyes-closed resting state.
- **Preprocessing (`derivatives/`):** Preprocessed EEGLAB (`.set`) files including a 0.5–45 Hz Butterworth band-pass filter, re-referencing to the A1–A2 average, Artifact Subspace Reconstruction (ASR), and ICA-based removal of ocular and jaw artifacts.

> **Reference:** Miltiadous et al. (2023), *Data*, 8(6), 95. [DOI: 10.3390/data8060095](https://doi.org/10.3390/data8060095) | [OpenNeuro ds004504](https://openneuro.org/datasets/ds004504/versions/1.0.9)

*Note: Raw and preprocessed EEG files are not included in this repository due to file size limits and can be downloaded directly from OpenNeuro.*

## Analysis Pipeline
1. **Quality Control & Sanity Checks:**
   - Inspection of raw channel properties, signal finiteness, and voltage distributions.
   - Side-by-side 10-second time-series snapshots and Welch PSD curves (0.5–50 Hz) across age- and sex-matched representative subjects (`sub-005` AD, `sub-039` CN, `sub-069` FTD) to verify the 45 Hz low-pass cutoff and compare global vs. posterior channels (`O1`, `O2`, `P3`, `P4`, `Pz`).
2. **Spectral Feature Extraction:**
   - Batch computation of Welch Power Spectral Density (`n_fft=2048`, 50% overlap, Hann window) across canonical frequency bands: Delta (0.5–4 Hz), Theta (4–8 Hz), Alpha (8–12 Hz), and Beta (12–30 Hz).
   - Regional extraction of Alpha peak frequency and spectral power metrics across Frontal, Temporal, and Posterior regions.
3. **Statistical Analysis:**
   - Non-parametric group comparisons across AD, FTD, and CN using Kruskal-Wallis tests followed by pairwise Mann-Whitney U tests with Bonferroni correction.
4. **Classification & Validation:**
   - Binary Logistic Regression pipeline (`StandardScaler` + `LogisticRegression`) trained to distinguish CN from AD, evaluated with Stratified K-Fold cross-validation (ROC-AUC, confusion matrix, classification report) and an external hold-out validation set.

## Key Findings
- Resting-state spectral profiles demonstrate characteristic EEG slowing in AD compared to Healthy Controls, most prominently reflected in reduced Alpha peak frequency across posterior and global channels.
- Non-parametric testing confirmed statistically significant differences in Alpha metrics primarily between CN and AD groups.

## Tools & Libraries
- **Signal Processing:** MNE-Python
- **Data Manipulation & Statistics:** NumPy, Pandas, SciPy
- **Visualization:** Matplotlib
- **Machine Learning:** scikit-learn

## Usage
1. Install the required dependencies by running `pip install -r requirements.txt`.
2. Download the preprocessed `derivatives/` folder and `participants.tsv` from [OpenNeuro ds004504](https://openneuro.org/datasets/ds004504/versions/1.0.9).
3. Update `DATA_DIR` in the notebook to point to your local dataset directory.
4. Run `Resting-State EEG in Alzheimer's Disease, FTD, and Healthy Controls.ipynb` in Jupyter Notebook (recommended via the MNE-Python environment).
