# Customer Analytics: Marketing PCA and Campaign Response

<p align="center">
  <img src="https://img.shields.io/badge/Python-Analytics-306998?logo=python&amp;logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Jupyter-Notebooks-f37726?logo=jupyter&amp;logoColor=white" alt="Jupyter notebooks">
  <img src="https://img.shields.io/badge/scikit--learn-PCA%20%26%20Random%20Forest-147c91" alt="scikit-learn: PCA and Random Forest">
  <img src="https://img.shields.io/badge/Boston%20University-DX699-9e1b32" alt="Boston University DX699">
</p>

<p align="center"><strong>An end-to-end analysis of customer behavior and campaign response</strong><br>Three datasets, with a closer look at how marketing PCA and classification answer different questions.</p>

---

## Table of contents

- [About this project](#about-this-project)
- [Data sources](#data-sources)
- [Project structure](#project-structure)
- [Methodology](#methodology)
- [Key findings](#key-findings)
- [How to run](#how-to-run)
- [Notebook guide](#notebook-guide)
- [Limitations and next steps](#limitations-and-next-steps)

---

## About this project

**Can customer data help a marketing team decide whom to contact?** This DX699 project uses principal component analysis (PCA) to summarize spending and purchase behavior, then tests whether a Random Forest can identify likely campaign responders. The two methods answer different questions: PCA describes how customers vary; the classifier measures how well that information supports an outreach decision.

## Data sources

| Dataset | Role in the analysis |
| --- | --- |
| **Marketing Campaign** | Main case study: **2,240 customer records** and **334 responses (~15%)** before filtering. Fields cover spending, purchase channels, demographics, and campaign history. |
| Digital Marketing | Comparison dataset for online conversion and user engagement. |
| Customer Churn | Comparison dataset for subscription retention and attrition. |

These are three separate public datasets. The records were not joined or used to track the same customers across stages.

## Project structure

```text
marketing-campaign-pca/
├── 01-customer-pca.ipynb             # Scaling, variance, and PCA projections
├── 02-campaign-classification.ipynb # Model comparison and response metrics
├── pca-variance.svg                  # PCA comparison chart
├── requirements.txt                  # Python dependencies
└── README.md                         # Methods, results, and run instructions
```

---

## Methodology

1. **Explore the campaign data.** The earlier milestone reviewed missingness, skew, and relationships with response. It documented 24 missing income values and a heavily imbalanced response class.
2. **Compare customer structure with PCA.** After dropping incomplete records for the selected fields, standardized six campaign inputs: wine, meat, and gold spending; web and catalog purchases; and income. Compared cumulative explained variance and plotted the first two components.
3. **Test campaign response separately.** Trained a Random Forest on original predictors, not PCA scores. Used five-fold CV for the default classifier, then a three-fold grid search on the training split. The selected forest used 50 trees and a maximum depth of 10.
4. **Evaluate the decision, not just the score.** Compared test accuracy with a majority-class baseline and checked precision, recall, and F1 for responders on a **444-customer** test split.

---

## Key findings

![PC1 explains 57.62% in Marketing Campaign, 17.57% in Digital Marketing, and 18.75% in Customer Churn.](pca-variance.svg)

### Customer patterns from PCA

 PC1 explained **57.62%** of the variation across the six standardized inputs, and the first three components explained **over 80%**. The two-component plot showed a dense core and a tail rather than clearly separated segments. For outreach, the earlier exploratory analysis identified a more specific lead: responders tended to have purchased more recently, while income alone did not show a strong direct relationship with response. These are associations, not evidence that recency causes response.

### Campaign response and class imbalance

 The default forest averaged **87.64% accuracy across five CV folds**. The table below reports the separate test results; the CV score is not a tuned-model test score.

| Model | Test accuracy | Responder precision | Responder recall | Responder F1 |
| --- | ---: | ---: | ---: | ---: |
| Always predict no response | 86% | — | 0.00 | 0.00 |
| Default Random Forest | **89%** | 0.67 | **0.35** | **0.46** |
| Tuned Random Forest | 88% | 0.67 | 0.29 | 0.40 |

The tuned forest identified **18 of 62 responders** and missed **44**. Tuning did not improve the metrics that mattered for this decision: precision stayed flat and recall fell. Before choosing a model for outreach, I would compare how many responders each model finds at the same contact budget and validate the chosen cutoff on a later campaign.

### What the comparison datasets added

- **Digital Marketing:** PC1 explained **17.57%** of variance, with no clear groups in the PCA plot. The earlier exploratory analysis found a positive association between email clicks and conversion. On the modeling test split, the tuned forest reached **89% accuracy** but identified only **23% of non-converters**. The accuracy number mainly reflected the dominant class.
- **Customer Churn:** PC1 explained **18.75%**. The earlier analysis found that monthly contracts had nearly twice the observed churn rate of longer contracts. The modeling notebook's near-perfect random-split result contrasts with **80.5% five-fold accuracy**; it calls for an audit, not a claim of near-perfect performance.

---

## How to run

From the repository folder:


```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
mkdir -p data
jupyter lab
```


Download the campaign workbook from [Marketing Campaign](https://www.kaggle.com/datasets/rodsaldanha/arketing-campaign) and place it at `data/marketing_campaign.xlsx`. For the optional comparisons, use `data/digital_marketing_campaign_dataset.csv` from [Prediction in Digital Marketing](https://www.kaggle.com/datasets/rabieelkharoua/predict-conversion-in-digital-marketing-dataset) and `data/customer_churn_dataset-testing-master.csv` from [Customer Churn Dataset](https://www.kaggle.com/datasets/muhammadshahidazeem/customer-churn-dataset). Then run each notebook from top to bottom. Inputs are not redistributed. The public notebooks retain the original analysis steps, with simpler loading and cleared outputs. The results here come from the saved project runs, not a new model run.

## Notebook guide

| File | Purpose |
| --- | --- |
| [01-customer-pca.ipynb](01-customer-pca.ipynb) | Standardize features, plot explained variance, and compare the first two principal components |
| [02-campaign-classification.ipynb](02-campaign-classification.ipynb) | Run the campaign classifier and optional conversion and churn comparisons |
| [requirements.txt](requirements.txt) | Python dependencies |

---

## Limitations and next steps

The PCA notebooks use selected features, not every field; the plots alone do not establish whether stable customer segments exist. The original classification workflow encoded categories before splitting. For a stronger evaluation, I would fit preprocessing inside each fold, remove identifiers and any information unavailable at outreach time, and compare precision-recall and lift against simple baselines. A later-campaign holdout would test whether the ranking travels beyond this sample.

The original report included heatmaps and bubble plots built from simulated values. Those exercises are excluded here, and their correlations are not presented as findings about real customers. The earlier exploratory observations above come from the separate Milestone 3 analysis.

## Author

Derek Okuhama · Boston University DX699
