# AI Fairness in Hiring

A small machine learning case study exploring how bias can affect automated hiring decisions and how fairness techniques can help address it.

## What the notebook covers

- Generating a synthetic dataset of 10,000 job applicants
- Training a logistic regression model
- Measuring fairness across gender groups using AIF360
- Applying reweighing and equalized odds post-processing
- Using SHAP to understand feature importance and individual predictions

## Getting started

```bash
pip install -r requirements.txt
jupyter notebook hiring_fairness.ipynb
```

Run the notebook cells in order. The dataset is generated within the notebook, so no external dataset is required.

## Note

This is an educational case study using synthetic data, not a system intended for real hiring decisions.
