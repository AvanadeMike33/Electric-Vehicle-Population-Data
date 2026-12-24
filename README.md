# Electric Vehicle Type Classification

## Machine Learning Foundations | Project 3

**Author:** Michele Giammarini

## Project Overview

This project applies supervised machine learning to classify electric vehicles as Battery Electric Vehicles (BEV) or Plug-in Hybrid Electric Vehicles (PHEV).

A Random Forest Classifier is trained using vehicle manufacturer, model, and model year.

The objective is to evaluate classification performance and identify the most influential predictive features.

## Dataset

**Source:** Washington State Department of Licensing

**Dataset:** Electric Vehicle Population Data

https://catalog.data.gov/dataset/electric-vehicle-population-data

The dataset contains:

- 305,661 observations
- 16 original columns
- 246,636 Battery Electric Vehicles (80.69%)
- 59,025 Plug-in Hybrid Electric Vehicles (19.31%)

The dataset contains real vehicle registration information and is publicly available through Data.gov.

## Machine Learning Approach

**Problem Type:** Supervised Binary Classification

**Target Variable:** Electric Vehicle Type

**Selected Features:**
- Make
- Model
- Model Year

**Algorithm:** Random Forest Classifier

### Preprocessing

- Data quality assessment
- Missing value analysis
- Feature selection
- One-Hot Encoding
- Stratified train-test split (80/20)

The categorical encoder is fitted exclusively on the training data to prevent data leakage.

### Model Configuration

- Number of trees: 100
- Maximum depth: 20
- Class weights: Balanced
- Random state: 42

## Model Performance

The model was evaluated on 61,133 test observations.

**Overall Accuracy: 97.17%**

| Metric | BEV | PHEV |
|---|---|---|
| Precision | 1.0000 | 0.8722 |
| Recall | 0.9649 | 1.0000 |
| F1-score | 0.9822 | 0.9318 |
| Support | 49,328 | 11,805 |

The model significantly outperformed the majority-class baseline accuracy of 80.69%.

## Feature Importance

| Feature | Importance |
|---|---|
| Model | 53.59% |
| Make | 42.21% |
| Model Year | 4.20% |

Vehicle model and manufacturer were the most influential predictors.

These values represent relative impurity-based feature importance rather than causal relationships.

## Limitations

- The dataset represents vehicles registered in Washington State.
- BEV vehicles are more represented than PHEV vehicles.
- The model may perform differently on previously unseen vehicle models.
- Random record-level splitting may overestimate generalization to unfamiliar models.
- Feature importance scores may be influenced by categorical encoding.

Future improvements could include cross-validation, hyperparameter optimization, and evaluation on unseen vehicle models.

## Project Structure

```text
Electric-Vehicle-Population-Data/
├── modeling.ipynb
├── module_summary.pdf
├── requirements.txt
├── export.csv
└── README.md
```

## Installation

Clone the repository:

```bash
git clone https://github.com/AvanadeMike33/Electric-Vehicle-Population-Data.git
```

Navigate to the project directory:

```bash
cd Electric-Vehicle-Population-Data
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook modeling.ipynb
```

Run the notebook cells sequentially to reproduce the analysis.

## Technologies

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## References

Breiman, L. (2001). Random forests. *Machine Learning, 45*(1), 5–32.

https://doi.org/10.1023/A:1010933404324

Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825–2830.

https://jmlr.org/papers/v12/pedregosa11a.html

## Author

**Michele Giammarini**
