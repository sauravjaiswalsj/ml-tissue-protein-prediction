# ml-tissue-protein-prediction

Predicting protein expression levels from histopathological tissue images using classical ML and deep learning. Built as part of MSc Computer Science coursework at the University of Warwick.

---

## Overview

In multiplexed tissue imaging (CODEX, imaging mass cytometry), directly measuring protein expression is expensive and destructive. This project investigates whether standard histology images alone contain enough morphological information to **infer the expression levels of 38 proteins** — potentially enabling retrospective analysis of large archived tissue banks at a fraction of the cost.

**Hypothesis:** Tissue morphology captured by histopathological images contains sufficient information to predict protein expression, with deep learning models outperforming classical feature-based approaches — but specimen-level domain shift will limit cross-specimen generalisation.

---

## Dataset

- 4 tissue specimens (A1, B1, C1, D1) from spatial proteomics experiments
- Each spatial location ("spot") has a 256×256 RGB image patch + 38-dimensional protein expression vector
- Proteins include cMYC, CDK4, Ki67, and 35 others
- Train/validation: specimens A1, B1, C1 — Test (held-out): specimen D1

---

## Project Structure

```
├── Machine_Learning.ipynb       # Classical ML: kNN, SVM, Random Forest on image classification
├── Task-2.ipynb                 # Deep learning: CNN-based protein expression prediction
└── README.md
```

---

## Approach

### Part 1 — Representation Alignment (Unsupervised)
- Constructed two feature spaces: protein expression vectors and image-derived features (RGB + HED channels)
- Applied **PCA** for dimensionality reduction and intrinsic dimensionality analysis
- **K-means clustering** in both spaces with **Normalised Mutual Information (NMI)** to assess shared biological structure vs specimen-level domain shift

### Part 2 — Classical Regression
- H-channel intensity correlation with cMYC expression (Pearson + Spearman)
- Linear regression and **Random Forest** models for CDK4 and cMYC prediction
- Feature engineering: 12 summary statistics from RGB and HED channels (mean + std per channel)

### Part 3 — Deep Learning (PyTorch CNNs)
- **Single-target CNN** for cMYC expression prediction from raw image patches
- **Multi-target CNN** predicting all 38 proteins simultaneously
- **Leave-One-Specimen-Out (LOSO)** cross-validation for rigorous generalisation assessment
- Evaluation: RMSE, Pearson correlation, Spearman correlation, R² per protein

---

## Key Results

| Model | Target | Pearson r | Spearman r | R² |
|-------|--------|-----------|------------|-----|
| Random Forest | CDK4 | reported in notebook | reported in notebook | reported in notebook |
| CNN (single-target) | cMYC | reported in notebook | reported in notebook | reported in notebook |
| CNN (multi-target) | All 38 proteins | LOSO avg in notebook | LOSO avg in notebook | LOSO avg in notebook |

> Full metrics, scatter plots, and training curves are in `Task-2.ipynb`

---

## ML Notebook — Binary Image Classification

Separate notebook implementing and comparing three classifiers on a **class-imbalanced** (80/20) image dataset:

- **kNN** — k=5, 5-fold stratified cross-validation → AUC-ROC: 0.938 ± 0.010, MCC: 0.802 ± 0.017
- **SVM** — RBF kernel with grid search over C and gamma
- **Random Forest** — with hyperparameter tuning

Evaluation emphasises **AUC-PR and MCC** over accuracy due to class imbalance — accuracy alone is misleading when 80% of data belongs to one class.

---

## Technical Stack

```
Python 3.x
PyTorch — CNN training and GPU acceleration
scikit-learn — classical ML, cross-validation, metrics
NumPy / Pandas — data processing
skimage — HED colour deconvolution (Ruifrok & Johnston, 2001)
Matplotlib / Seaborn — visualisation
statsmodels — statistical regression analysis
```

---

## Setup

```bash
git clone https://github.com/sauravjaiswalsj/ml-tissue-protein-prediction
cd ml-tissue-protein-prediction
pip install torch torchvision scikit-learn numpy pandas matplotlib seaborn scikit-image statsmodels
```

Data download is handled inside `Task-2.ipynb` (cell 2) — pulls tissue image patches directly from Warwick servers.

---

## References

- Goltsev et al. (2018). Deep profiling of mouse splenic architecture with CODEX multiplexed imaging. *Cell*, 174(4), 968–981.
- Schmauch et al. (2020). A deep learning model to predict RNA-Seq expression of tumours from whole slide images. *Nature Communications*, 11(1), 3877.
- Ruifrok & Johnston (2001). Quantification of histochemical staining by color deconvolution. *Analytical and Quantitative Cytology and Histology*, 23(4), 291–299.
- He et al. (2016). Deep residual learning for image recognition. *CVPR*, 770–778.

---

## Author

**Saurav Jaiswal** — MSc Computer Science, University of Warwick  
[GitHub](https://github.com/sauravjaiswalsj) · [LinkedIn](https://linkedin.com/in/sauravjaiswal999)
