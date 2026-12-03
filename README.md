
# EcoBuild — Building Energy Prediction and Reliability Research

**Researcher:** Veronica Broadway  
**Institution:** University of North Texas  
**Project:** EcoBuild — Building Energy Efficiency Predictor  
**Year:** 2026

## Overview

This repository documents my individual EcoBuild research examining prediction reliability across simulated building configurations and the communication of model findings and limitations through an interactive research dashboard.

The primary research contributions are normalized building-height prediction reliability analysis and an exploratory dashboard comprehension evaluation.

Exploratory data analysis, data quality, predictive model comparisons, feature importance, and validation sensitivity analyses provide supporting evidence.

## Research Questions

**RQ1:** How do prediction errors differ between shorter and taller simulated building configurations after accounting for differences in average heating and cooling loads?

**RQ2:** How does comprehension of model reliability and limitations change after nontechnical users explore an interactive research dashboard?

### Hypotheses

- **H1:** The difference in normalized prediction error between height groups varies between heating and cooling predictions.
- **H2:** Participants achieve higher comprehension scores after dashboard exploration than before.

## Research Resources

| Resource | Link |
|---|---|
| Research notebook | [GitHub Notebook](https://github.com/bwayvs/Ecobuild/blob/main/notebooks/EcoBuild_Research.ipynb) |
| Execute research online | [Open in Google Colab](https://colab.research.google.com/github/bwayvs/Ecobuild/blob/main/notebooks/EcoBuild_Research.ipynb) |
| Interactive research dashboard | [EcoBuild Energy Intelligence](https://bwayvs.github.io/Ecobuild/notebooks/EcoBuild_Energy_Intelligence_Research_Story.html#eda) |
| Dashboard HTML source | [HTML Source](https://github.com/bwayvs/Ecobuild/blob/main/notebooks/EcoBuild_Energy_Intelligence_Research_Story.html) |
| Original dataset | [UCI Energy Efficiency Dataset](https://archive.ics.uci.edu/dataset/242/energy+efficiency) |
| Team project repository | [EcoBuild Team Application](https://github.com/njoanna12/ecobuild-app) |

## Repository Structure

```text
Ecobuild/
├── README.md
└── notebooks/
    ├── EcoBuild Data - ENB2012_data.xlsx
    ├── EcoBuild_Research.ipynb
    └── EcoBuild_Energy_Intelligence_Research_Story.html
```

## Dataset

The research uses the publicly available UCI Energy Efficiency dataset (ID 242), originally described by Tsanas and Xifara (2012).

The dataset contains:

- 768 simulated building configurations.
- Eight input variables.
- Two prediction targets.
- 192 distinct designs, each evaluated in four orientations.
- Two overall building heights: 3.5 m and 7.0 m.

| Variable | Description |
|---|---|
| X1 | Relative compactness |
| X2 | Surface area |
| X3 | Wall area |
| X4 | Roof area |
| X5 | Overall height |
| X6 | Orientation |
| X7 | Glazing area |
| X8 | Glazing area distribution |
| Y1 | Heating load |
| Y2 | Cooling load |

The dataset contains simulation-generated heating and cooling loads, not measurements from occupied buildings.

## Research Methodology

The research notebook includes:

1. Dataset provenance and data-quality assessment.
2. Exploratory data analysis.
3. Fixed 80/20 random-row training and testing partitions.
4. Comparison of a training-mean baseline, Linear Regression, Random Forest, and Gradient Boosting.
5. Five-fold training-only cross-validation.
6. Held-out model performance evaluation using MAE, RMSE, and R².
7. Absolute and normalized prediction error analysis by building height.
8. Residual analysis and permutation importance.
9. Geometry-grouped validation sensitivity analysis.
10. Whole-design validation.
11. Repeated validation comparisons across 20 splits using seeds 42–61.
12. Exploratory paired t-tests and exact sign-flip tests with Holm adjustments.
13. Exploratory dashboard comprehension evaluation.
14. Export of research tables, figures, and methodology metadata.

### Normalized Prediction Error

Normalized mean absolute error (NMAE) is calculated as:

**NMAE (%) = 100 × Group MAE / Group Mean Actual Simulated Load**

This measure accounts for differences in average simulated loads between building-height groups.

Unlike mean absolute percentage error (MAPE), NMAE normalizes the group mean error rather than individual prediction errors.

## Principal Research Findings

### Overall Model Performance

Gradient Boosting achieved the strongest predictive performance among the evaluated candidate models.

| Prediction target | MAE | RMSE | R² |
|---|---:|---:|---:|
| Heating | 0.3645 | 0.5014 | 0.9976 |
| Cooling | 1.0724 | 1.5297 | 0.9747 |

These results are based on the fixed random-row test partition.

### Prediction Reliability by Building Height

| Target | Building height | Test records | Normalized MAE |
|---|---:|---:|---:|
| Heating | 3.5 m | 72 | 1.65% |
| Heating | 7.0 m | 82 | 1.57% |
| Cooling | 3.5 m | 72 | 2.74% |
| Cooling | 7.0 m | 82 | 4.88% |

Although taller configurations experienced larger absolute heating errors, normalized heating errors were nearly equivalent.

Taller configurations retained approximately 1.78 times the normalized cooling error of shorter configurations.

These findings demonstrate the importance of evaluating relative prediction reliability alongside absolute prediction errors.

### Validation Strategy

| Target | Random-row mean MAE | Whole-design mean MAE | Increase |
|---|---:|---:|---:|
| Heating | 0.3315 | 0.4701 | 41.8% |
| Cooling | 1.0506 | 1.1142 | 6.0% |

Results are based on 20 repeated validation splits.

Repeated splits overlap. Statistical comparisons are exploratory and non-confirmatory rather than evidence of independent-sample statistical significance.

### Dashboard Comprehension Evaluation

An exploratory pretest-posttest evaluation involved four adult volunteers who independently explored the research dashboard for approximately five minutes.

Participants answered five comprehension questions before and after dashboard exploration.

| Evaluation metric | Result |
|---|---:|
| Participants | 4 |
| Mean comprehension before exploration | 45% |
| Mean comprehension after exploration | 95% |
| Mean improvement | 50 percentage points |
| Participants who improved | 4 of 4 |
| Mean ease-of-understanding rating | 4.5/5 |

These results are descriptive. The small convenience sample, repeated questions, uniform correct-answer pattern, and absence of a control group prevent causal conclusions about dashboard effectiveness.

## Interactive Research Dashboard

The standalone EcoBuild Energy Intelligence Research Story dashboard communicates the research through seven interactive views:

1. Explore the data.
2. What the evidence says.
3. How well do the models predict?
4. Does validation change the answer?
5. Where is the model less reliable?
6. Which design features matter?
7. What can we responsibly conclude?

The dashboard allows users to switch between heating and cooling predictions and explore model performance, subgroup reliability, validation results, feature importance, and data governance.

It displays precomputed research results rather than dynamically training models.

The published dashboard includes minor terminology and documentation corrections following the exploratory comprehension assessment.

[Open the Interactive Dashboard](https://bwayvs.github.io/Ecobuild/notebooks/EcoBuild_Energy_Intelligence_Research_Story.html#eda)

The HTML file may also be downloaded and opened directly in a compatible web browser without running the Python notebook.

## Reproducing the Research

### Option A — Google Colab

1. Open the [research notebook in Google Colab](https://colab.research.google.com/github/bwayvs/Ecobuild/blob/main/notebooks/EcoBuild_Research.ipynb).
2. Sign in to Google if necessary.
3. Select **Runtime → Run all**.
4. Allow the notebook to retrieve the public UCI dataset.
5. Review the generated tables and figures.
6. Download the generated `EcoBuild_Research_Results.zip` archive.

Internet access may be required for dependency installation and dataset retrieval.

If automatic dataset retrieval fails, upload an authentic copy of the ENB2012 dataset to the notebook's working directory.

Supported fallback filenames include:

- `EcoBuild Data - ENB2012_data.xlsx`
- `ENB2012_data.xlsx`
- `ENB2012_data.csv`

No synthetic replacement data are generated.

### Option B — Local Python Environment

Clone the repository:

```bash
git clone https://github.com/bwayvs/Ecobuild.git
cd Ecobuild
```

Install the required packages:

```bash
python -m pip install jupyter numpy pandas matplotlib scikit-learn scipy ucimlrepo openpyxl ipython
```

Launch the notebook:

```bash
jupyter notebook notebooks/EcoBuild_Research.ipynb
```

Select **Run All Cells**.

### Recorded Software Environment

The final research notebook recorded the following software versions:

| Software | Version |
|---|---|
| Python | 3.13.18 |
| pandas | 2.2.3 |
| NumPy | 2.4.6 |
| scikit-learn | 1.6.1 |
| SciPy | 1.16.3 |

Software versions and execution settings are exported in `methods_metadata.json`.

### Reproducibility Settings

- Random seed: 42.
- Initial training/test partition: 80/20.
- Training cross-validation: five folds.
- Repeated validation comparisons: 20.
- Repeated validation seeds: 42–61.
- Random Forest estimators: 100.

The final research configuration uses 20 repeated splits. Increasing the repetition count would change the reported results and make the exhaustive sign-flip calculation computationally impractical.

## Generated Research Outputs

Executing the notebook generates research figures, CSV tables, methodology metadata, and a downloadable ZIP archive.

Important output files include:

| File | Description |
|---|---|
| `table_01_data_quality.csv` | Dataset quality assessment |
| `table_02_target_descriptives.csv` | Target descriptive statistics |
| `table_03_height_group_descriptives.csv` | Building-height descriptive statistics |
| `table_04_training_cross_validation.csv` | Training cross-validation results |
| `table_05_final_holdout_models.csv` | Held-out model performance |
| `table_06_selected_model_predictions.csv` | Selected-model predictions |
| `table_07_height_group_reliability.csv` | Absolute and normalized subgroup errors |
| `table_08_height_disparity_summary.csv` | Subgroup differences and error ratios |
| `table_09_permutation_importance.csv` | Model feature importance |
| `table_10_geometry_group_validation.csv` | Geometry-grouped sensitivity analysis |
| `table_11_row_vs_design_fixed_holdouts.csv` | Fixed validation comparison |
| `table_12_repeated_split_raw.csv` | Individual repeated split results |
| `table_13_repeated_split_summary.csv` | Repeated validation summary |
| `table_14_grouped_holdout_height_audit.csv` | Grouped validation reliability audit |
| `table_15_grouped_holdout_height_disparity.csv` | Grouped validation subgroup differences |
| `table_16_statistical_comparison.csv` | Exploratory statistical comparisons |
| `table_17_seed_level_mae_differences.csv` | Paired seed-level MAE differences |
| `table_18_comprehension_participant_scores.csv` | Anonymized participant scores |
| `table_19_comprehension_summary.csv` | Dashboard comprehension summary |
| `methods_metadata.json` | Methodology and software environment |

Generated files are saved in:

```text
ecobuild_research_outputs/
```

The complete output archive is:

```text
EcoBuild_Research_Results.zip
```

## Research Limitations and Responsible Use

- The dataset represents simulated building configurations rather than measured building performance.
- Only two building heights and a limited set of geometries are represented.
- Prediction-error differences do not establish causal effects of building height.
- Repeated validation splits are not independent.
- The comprehension evaluation does not establish causal dashboard effectiveness.
- Findings do not establish effectiveness for professional building-design decisions.
- Predictions should not be interpreted as verified energy, financial, or emissions savings.
- The research does not replace professional building-energy simulations or engineering evaluations.

## Individual Research and Acknowledgments

This repository documents Veronica Broadway's individual research contributions, including exploratory analytics, model comparison, normalized reliability analysis, data governance, interactive dashboard development, and dashboard comprehension evaluation.

Namita Moses contributed team machine-learning development, grouped validation, model tuning, and SHAP analysis.

Anthony Chavez contributed intended-user research, product marketing, and go-to-market strategy.

The individual research notebook is distinct from the team's application-specific modeling pipeline and Streamlit application.

[Team Project Repository](https://github.com/njoanna12/ecobuild-app)

## Dataset Citation

Tsanas, A., and Xifara, A. (2012). Accurate quantitative estimation of energy performance of residential buildings using statistical machine learning tools. *Energy and Buildings*, 49, 560–567.

https://doi.org/10.1016/j.enbuild.2012.03.003
