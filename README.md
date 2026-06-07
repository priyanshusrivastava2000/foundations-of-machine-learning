# Foundations of Machine Learning — Lab Notebooks

A curated collection of hands-on Jupyter notebooks covering the core theory and practice of machine learning, from linear algebra fundamentals to advanced ensemble methods and unsupervised learning.

---

## Notebooks

| # | Notebook | Topics |
|---|---|---|
| 1 | [Linear Algebra & Probability](01_linear_algebra_and_probability.ipynb) | Vectors, matrices, eigendecomposition, Gaussian distributions, CLT, Cholesky, PCA preview |
| 2 | [Ridge & Lasso Regression](02_ridge_and_lasso_regression.ipynb) | Regularized regression, closed-form & gradient descent solutions, coefficient paths, CV tuning |
| 3 | [Logistic Regression & Naive Bayes](03_logistic_regression_and_naive_bayes.ipynb) | Binary cross-entropy, sigmoid, L2 regularization, Multinomial NB, text classification |
| 4 | [Ensemble Methods](04_ensemble_methods_random_forest_boosting.ipynb) | Curse of dimensionality, Random Forest, OOB error, AdaBoost, XGBoost |
| 5 | [Perceptron & Activation Functions](05_perceptron_and_activation_functions.ipynb) | Perceptron algorithm, convergence, XOR limitation, sigmoid/tanh/ReLU comparison |
| 6 | [Multilayer Perceptron Neural Networks](06_multilayer_perceptron_neural_networks.ipynb) | MLP depth/width study, label noise, weight decay, MLP regression, hyperparameter tuning |
| 7 | [Support Vector Machines](07_support_vector_machines.ipynb) | Maximum-margin classifier, kernel trick, face recognition (LFW), kernel comparison |
| 8 | [K-Means & Gaussian Mixture Models](08_kmeans_and_gaussian_mixture_models.ipynb) | K-Means from scratch, silhouette score, sensitivity analysis, GMM with EM |

---

## Getting Started

### Prerequisites

- Python 3.9+
- Jupyter Lab or Jupyter Notebook

### Installation

```bash
# Clone the repository
git clone <your-repo-url>
cd foundations-of-machine-learning

# Create a virtual environment (recommended)
python -m venv venv
source venv/bin/activate        # Linux/macOS
venv\Scripts\activate           # Windows

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter lab
```

### Running in Google Colab

Each notebook can be opened directly in Google Colab by clicking the badge below or uploading the `.ipynb` file via **File → Upload notebook**.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

> **Note for Notebook 2**: The Hitters dataset (`Hitters.csv`) must be present in the working directory. Download it from [ISLR datasets](https://www.statlearning.com/resources-second-edition) or replace the `pd.read_csv` path accordingly.

---

## Topics at a Glance

```
01 Linear Algebra & Probability
   ├── Dot products, norms, orthogonality
   ├── Matrix operations and eigendecomposition
   ├── Bivariate Gaussian distributions
   ├── Cholesky decomposition and correlated sampling
   └── Variance of projections (PCA preview)

02 Ridge & Lasso Regression
   ├── Closed-form and gradient descent solutions
   ├── Coefficient shrinkage paths
   └── Cross-validated regularization on real data

03 Logistic Regression & Naive Bayes
   ├── Sigmoid, NLL loss, gradient derivation
   ├── L2-regularized training
   ├── ROC curve and AUC evaluation
   └── Multinomial NB for text classification

04 Ensemble Methods
   ├── Curse of dimensionality (kNN)
   ├── Random Forest OOB error and feature importance
   ├── AdaBoost sample re-weighting visualization
   └── XGBoost on breast cancer dataset

05 Perceptron & Activation Functions
   ├── Perceptron convergence theorem (AND gate)
   ├── XOR — why single layers fail
   └── Sigmoid, Tanh, ReLU comparison

06 Multilayer Perceptron Neural Networks
   ├── Architecture study: width vs. depth
   ├── Regularization under label noise
   ├── MLP regression (California Housing)
   └── RandomizedSearchCV hyperparameter tuning

07 Support Vector Machines
   ├── Soft-margin SVM with grid search over C
   ├── Linear, Polynomial, RBF, Sigmoid kernels
   └── Learning curves on face recognition

08 K-Means & Gaussian Mixture Models
   ├── K-Means from scratch + sklearn comparison
   ├── Silhouette score and sensitivity analysis
   ├── Wholesale customer segmentation
   └── GMM with EM — soft assignments and covariance estimation
```

---

## Dependencies

See [`requirements.txt`](requirements.txt) for the full list. Key packages:

| Package | Version | Used in |
|---|---|---|
| numpy | ≥1.24 | All notebooks |
| matplotlib | ≥3.7 | All notebooks |
| scikit-learn | ≥1.3 | Notebooks 2–8 |
| pandas | ≥2.0 | Notebooks 2, 8 |
| scipy | ≥1.11 | Notebooks 6, 8 |
| seaborn | ≥0.12 | Notebooks 7, 8 |
| xgboost | ≥2.0 | Notebook 4 |

---

## Repository Structure

```
foundations-of-machine-learning/
├── 01_linear_algebra_and_probability.ipynb
├── 02_ridge_and_lasso_regression.ipynb
├── 03_logistic_regression_and_naive_bayes.ipynb
├── 04_ensemble_methods_random_forest_boosting.ipynb
├── 05_perceptron_and_activation_functions.ipynb
├── 06_multilayer_perceptron_neural_networks.ipynb
├── 07_support_vector_machines.ipynb
├── 08_kmeans_and_gaussian_mixture_models.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

---

## License

This repository is for educational purposes.
