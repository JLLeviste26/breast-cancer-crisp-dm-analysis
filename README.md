# Breast Cancer Diagnostic Analysis: A CRISP-DM Approach

## Project Motivation
Early and accurate detection of malignant tumors significantly improves patient survival rates. Using the Breast Cancer Wisconsin (Diagnostic) dataset, this project follows the **CRISP-DM** methodology to explore how microscopic cell measurements differ between benign and malignant biopsies, and builds a machine learning classifier to flag high-risk borderline cases.

## Libraries Used
* `pandas` — Data loading, structuring, and summary statistics
* `numpy` — Numerical operations and array handling
* `scikit-learn` — Principal Component Analysis (PCA), train/test splitting, feature scaling, Random Forest modeling, and evaluation metrics
* `matplotlib` & `seaborn` — Exploratory distribution plots, confusion matrices, and feature importance charts

## Repository Structure
* `crisp_dm_analysis.ipynb` — Main Jupyter Notebook containing the complete CRISP-DM workflow, exploratory data analysis, data preparation, model training, evaluation, and new scenario prediction.
* `images/` — High-resolution PNG charts generated during analysis (`eda_distributions.png`, `eda_pca.png`, `model_evaluation.png`).
* `requirements.txt` — List of Python dependencies required to run the notebook.
* `README.md` — Project overview, repository guide, and summary of findings.

## Summary of Results
1. **Clear Physical Separation:** Malignant biopsy samples exhibit a **+43.7% higher mean radius** and **+111.4% larger mean area** than benign samples, forming distinct clusters in PCA space.
2. **Extreme Outliers Matter Most:** Feature importance analysis revealed that "worst" (largest/most irregular) cell measurements—such as `worst perimeter`, `worst radius`, and `worst concave points`—are stronger predictors than average cell dimensions.
3. **High Screening Sensitivity:** The Random Forest classifier achieved **95.6% overall accuracy** and **95.2% recall on malignant cases** on unseen test data, minimizing false negatives in high-risk screenings.

## Blog Post
Read the non-technical summary of these findings on Medium: [What Microscopic Cell Shapes Reveal About Early Cancer Detection](#) *(replace `#` with your published Medium URL)*

## Acknowledgements
* Dataset provided via `scikit-learn` (`load_breast_cancer`), originally created by Dr. William H. Wolberg, W. Nick Street, and Olvi L. Mangasarian at the University of Wisconsin.
* Structured following the Cross-Industry Standard Process for Data Mining (CRISP-DM).
