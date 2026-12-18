# Customer Analytics: Marketing PCA and Campaign Response

<p align="center">
  <img src="https://img.shields.io/badge/Python-Analytics-306998?logo=python&amp;logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Jupyter-Notebooks-f37726?logo=jupyter&amp;logoColor=white" alt="Jupyter notebooks">
  <img src="https://img.shields.io/badge/scikit--learn-PCA%20%26%20Random%20Forest-147c91" alt="scikit-learn: PCA and Random Forest">
  <img src="https://img.shields.io/badge/Boston%20University-DX699-9e1b32" alt="Boston University DX699">
</p>

<p align="center">
  <strong>Customer Behavior and Campaign Response</strong><br>
  Using PCA to explore customer behavior and Random Forests to predict campaign response.
</p>

---

## Table of Contents

- [About](#about)
- [Data Sources](#data-sources)
- [Project Structure](#project-structure)
- [Methodology](#methodology)
- [Key Findings](#key-findings)
- [Runbook](#runbook)
- [Notebook Guide](#notebook-guide)
- [Feedback](#feedback)

---

## About

Can customer data help a marketing team decide whom to contact? This DX699 project uses principal component analysis (PCA) to describe how customers differ and Random Forests to test how well the original features predict outcomes. Campaign response is the main case study; online conversion and subscription churn are separate comparisons. PCA measures variation in the inputs, not prediction accuracy.

## Data Sources

| Dataset | Role in the analysis |
| --- | --- |
| [Marketing Campaign](https://www.kaggle.com/datasets/rodsaldanha/arketing-campaign) | Main case: 2,240 customer records and 334 responders (~15%) before filtering. Includes spending, purchase channels, demographics, and campaign history. |
| [Prediction in Digital Marketing](https://www.kaggle.com/datasets/rabieelkharoua/predict-conversion-in-digital-marketing-dataset) | Online engagement and conversion. In the exploratory analysis, 7,012 of 8,000 records (~88%) were converters. |
| [Customer Churn Dataset](https://www.kaggle.com/datasets/muhammadshahidazeem/customer-churn-dataset) | Subscription retention and attrition, including contract length, tenure, payment delays, and customer activity. |

The datasets were analyzed separately; they do not follow the same customers across stages.

## Project Structure

```text
marketing-campaign-pca/
├── 01-customer-pca.ipynb              # Scaling, explained variance, and PCA projections
├── 02-campaign-classification.ipynb  # Random Forest tuning and classification metrics
├── pca-variance.svg                  # First-component variance across datasets
├── requirements.txt                  # Python dependencies
└── README.md                         # Methods, results, and run instructions
```

---

## Methodology

| Stage | Performance |
| --- | --- |
| **Explore and clean** | Reviewed missingness, class balance, and bivariate patterns. The campaign data had 24 missing income values. The published notebooks drop incomplete rows for the inputs used. |
| **Analyze customer patterns** | Standardized selected numerical inputs before PCA and compared cumulative explained variance and the first two component scores. For the campaign, the six inputs were wine, meat, and gold spending; web and catalog purchases; and income. The response label was excluded. |
| **Train and tune** | Trained Random Forests on the original predictors, not the PCA scores. Reported the default models’ five-fold cross-validation accuracy separately from the 20% test split. Tuned depth with three-fold grid search on the training split, using 50 trees. |
| **Evaluate** | Compared default and tuned models on the same test split. For campaign response, also compared with an always-predict-no-response baseline and checked responder precision, recall, and F1. |

---

## Key Findings

![Variance explained by PC1: Marketing Campaign 57.62%, Digital Marketing 17.57%, Customer Churn 18.75%.](pca-variance.svg)

| Marketing Campaign model | Test accuracy | Responder precision | Responder recall | Responder F1 |
| --- | ---: | ---: | ---: | ---: |
| Always predict no response | 86% | — | 0.00 | 0.00 |
| Default Random Forest | 89% | 0.67 | 0.35 | 0.46 |
| Tuned Random Forest | 88% | 0.67 | 0.29 | 0.40 |

- **PCA summarized campaign spending patterns without finding clear segments.** PC1 explained **57.62%** of variance in the six standardized inputs; the first three components explained **over 80%**. The projection showed a dense core and a right tail, not clearly separated customer groups. In the earlier exploratory analysis, responders tended to have purchased more recently, while income alone was not strongly associated with response.
- **Campaign accuracy hid missed responders.** The default forest averaged **87.64% accuracy in five-fold cross-validation** (Figure 15). On the separate 444-customer test split, the tuned forest found **18 of 62 responders** and missed 44. Tuning left responder precision unchanged and lowered recall from **35% to 29%**.
- **Digital conversion showed a similar class-imbalance problem.** PC1 explained **17.57%** of variance, and the first two components showed no clear clusters. The earlier exploratory analysis found positive associations between conversion and email clicks, time on site, and pages per visit, while ad spend showed no clear linear relationship with the separate conversion-rate field. Figure 13 reports **73.65% CV accuracy for the default forest**. The tuned forest reached **89% test accuracy** but identified only **23% of non-converters**.
- **Churn patterns were useful, but the test score needs an audit.** PC1 explained **18.75%** of variance, with no clear clusters in the first two components. Monthly contracts had higher observed churn than longer contracts; payment delays, last interaction, and tenure were also worth investigating. Figure 14 reports **80.49% CV accuracy for the default forest** alongside random-split metrics rounded to **1.00**. That discrepancy is a reason to check the split and features, not a basis for claiming near-perfect performance on new customers.

---

<a id="how-to-run"></a>

## Runbook

From the repository root, install the Python dependencies and launch JupyterLab:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
mkdir -p data
jupyter lab
```

Download the datasets from **Data Sources** and place them under `data/` using these filenames:

| Dataset | Filename |
| --- | --- |
| Marketing Campaign | `marketing_campaign.xlsx` |
| Prediction in Digital Marketing (optional) | `digital_marketing_campaign_dataset.csv` |
| Customer Churn (optional) | `customer_churn_dataset-testing-master.csv` |

Open either notebook from the repository folder and choose **Restart Kernel and Run All Cells**. The notebooks run independently; missing datasets are skipped. Raw data and saved outputs are not included. The scores above are from the original project runs, not a new run of the public notebooks.

## Notebook guide

| Files | Content |
| --- | --- |
| [01-customer-pca.ipynb](01-customer-pca.ipynb) | Standardizes inputs and plots cumulative explained variance and the first two component scores. |
| [02-campaign-classification.ipynb](02-campaign-classification.ipynb) | Compares default and tuned Random Forests for campaign response and the optional datasets. |
| [requirements.txt](requirements.txt) | Python dependencies. |

---

## Feedback

**What the results show.** For outreach, finding more actual responders matters more than improving overall accuracy by a few points. The classification workflow encoded categories before splitting, and the original report also included heatmaps and bubble plots made with simulated values. The classification metrics above use the saved outputs in the DX699 appendix; the behavioral associations come from the separate exploratory milestone. Neither the simulations nor the observed associations establish causal effects.

**What I would improve.**

1. **Rebuild the model evaluation.** Split first, fit encoding within each training fold, and exclude identifiers and features that would not be available when deciding whom to contact.
2. **Compare models at the same contact budget.** Measure precision, recall, and lift among the top-ranked customers, compare against a simple recency baseline, and confirm the selected threshold on a later campaign.
3. **Audit the churn result.** Check for duplicate customers and features recorded after churn, then test on separate customers or a later period. Timestamped purchases, campaign exposures, and customer interactions would make these tests more informative.

## Author

Derek Okuhama · Boston University DX699
