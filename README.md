# Diabetes Classification | Logistic Regression

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)

A supervised binary classification exercise using numerical health measurements, feature scaling and logistic regression.

## Workflow

```mermaid
flowchart LR
 A[Diabetes CSV] --> B[80/20 split]
 B --> C[StandardScaler]
 C --> D[Logistic Regression]
 D --> E[Accuracy and confusion matrix]
```

The notebook splits the features and outcome, fits the scaler on training data, transforms the test data and trains a logistic regression classifier. The recorded test accuracy is **75.32%**.

## Reproduce the experiment

1. Clone this repository and open [`diabetes.ipynb`](diabetes.ipynb) in Jupyter or a hosted notebook environment.
2. Install the dependencies (prefer a fresh virtual environment):

   ```bash
   pip install numpy pandas scikit-learn jupyter
   ```
3. Attach the diabetes CSV used in the notebook (original path `/kaggle/input/diabetes/diabetes.csv`), or update the path to your local copy.
4. Run the notebook from top to bottom.

## Interpretation and limitations

The experiment does not establish clinical utility, diagnostic accuracy across populations or patient safety. It is educational, not a diagnostic tool.
