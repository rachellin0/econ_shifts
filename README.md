# Econ Shifts

> Predicting metropolitan economic change from regional industry structure.

![Population change analysis](https://github.com/rachellin0/econ_shifts/assets/91289121/95edd9b5-637b-4915-8eb4-96537b8d294c)

**Econ Shifts** is an economics and machine learning project that examines whether metropolitan industry composition can explain or predict population, income, and employment changes across 378 U.S. Metropolitan Statistical Areas (MSAs). The project compares Bayesian networks, Random Forest classifiers, and RBF Support Vector Machines.

---

## Key Findings

### Main Conclusions

- **Bayesian networks provided the strongest relative performance for income and employment change.** Their results were more consistent for these outcomes than for population change.
- **Industry combinations provide useful predictive signal.** In the SVM feature-combination search, adding relevant industry features generally improved predictive performance.
- **Classification granularity substantially affects performance.** Random Forest results varied across label definitions, with finer income and employment categories proving more difficult to predict.
- **Economic change is not driven by a single industry.** Population, income, and employment had different useful feature combinations, suggesting that each outcome has a distinct relationship with regional industry structure.

---

## Research Questions

1. Can an MSA's industry composition predict population change?
2. Which industry combinations are associated with income growth or decline?
3. Which industry features explain employment change?
4. Which approach is most suitable for this small, high-dimensional dataset: Bayesian networks, Random Forest, or SVM?

---

## Dataset

The project uses data for **378 MSAs** across the following 20 industry sectors:

<table>
  <tr>
    <td>Agriculture</td><td>Mining / Oil / Gas</td><td>Utilities</td><td>Construction</td>
  </tr>
  <tr>
    <td>Manufacturing</td><td>Wholesale Trade</td><td>Retail Trade</td><td>Transportation & Warehousing</td>
  </tr>
  <tr>
    <td>Information</td><td>Finance & Insurance</td><td>Real Estate</td><td>Professional Services</td>
  </tr>
  <tr>
    <td>Management</td><td>Administrative</td><td>Educational</td><td>Health Care</td>
  </tr>
  <tr>
    <td>Arts & Entertainment</td><td>Accommodation & Food</td><td>Other Services</td><td>Public Administration</td>
  </tr>
</table>

The source data was merged, standardized, and in some experiments binarized. Several notebooks use the median as a threshold to identify whether an industry value is above or below the median for that sector. Target variables are divided into decreasing, modestly increasing, and clearly increasing categories.

---

## Classification Setup

Population, income, and employment changes were converted into class labels.

| Category | Definition |
|---|---|
| `Decrease` | Change value is less than 0 |
| `Small Increase` | Change value is greater than or equal to 0 and less than or equal to 1 |
| `Obvious Increase` | Change value is greater than 1 |

Some notebooks binarized industry variables using median thresholds and evaluated models with random 70/30 or 80/20 train-test splits.

---

## Visualizations

### Population Change

![Population change distribution](https://github.com/rachellin0/econ_shifts/assets/91289121/368c5b19-9229-467e-b1ab-892310291a06)

### Income and Employment Change

![Income and employment feature analysis](assets/income-employment-no-accuracy.png)

---

## Models

The project includes several independent experiment notebooks:

- **`Distribution_plot_+_SVM_classification.ipynb`**  
  Creates change-distribution plots and searches industry feature combinations using PCA, Kernel PCA, and RBF SVM.

- **`RandomForestFinalCodeDeliverable.ipynb`**  
  Uses Random Forest to predict population, income, and employment categories and reports feature importance.

- **`RandomForestPop_Income_EmploymentMed.ipynb`**  
  Binarizes variables using median thresholds and compares three Random Forest classification tasks.

- **`RandomForestPop_Income_EmploymentNonMed.ipynb`**  
  Runs Random Forest experiments using alternative classification and feature-processing choices.

- **`Bayesian_network_analysis.ipynb`**  
  Builds Bayesian networks and analyzes joint classification of population, income, and employment change.

- **`BayesNet.ipynb`**  
  Uses conditional-independence testing and Bayesian estimation to explore relationships among industry variables.

- **`data_analysis.ipynb`**  
  Handles data merging, standardization, distribution analysis, SVM feature search, and Bagging experiments.

---

## Reproduce

The notebooks were originally developed in Google Colab and Jupyter. They may depend on CSV files stored locally or in Google Drive.

### Environment

```bash
python >= 3.7
jupyter
pandas
numpy
scikit-learn
matplotlib
pgmpy
```

### Run

```bash
git clone https://github.com/rachellin0/econ_shifts.git
cd econ_shifts
jupyter notebook
```

Open a notebook and update its source-data paths if necessary before running the cells.

> Several notebooks use older Colab paths or deprecated `pgmpy` APIs. Some dependency and path updates may be required in a newer environment.

---

## Project Structure

```text
econ_shifts/
├── data_analysis.ipynb
├── Distribution_plot_+_SVM_classification.ipynb
├── RandomForestFinalCodeDeliverable.ipynb
├── RandomForestPop_Income_EmploymentMed.ipynb
├── RandomForestPop_Income_EmploymentNonMed.ipynb
├── Bayesian_network_analysis.ipynb
├── BayesNet.ipynb
└── README.md
```
