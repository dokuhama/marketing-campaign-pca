# Customer Analytics: Marketing PCA and Campaign Response

Can a few dimensions summarize how customers shop, and can a model identify enough likely responders to make targeted outreach worthwhile? This Boston University DX699 project compares three public datasets, with the **Marketing Campaign** analysis as the focus. It separates what PCA can reveal about customer behavior from what a classifier can reliably predict.

Derek Okuhama · Boston University DX699

[Key findings](#key-findings) · [Methodology](#methodology) · [Dataset comparisons](#dataset-comparisons) · [Run the notebooks](#run-the-notebooks)

## Key findings

![PC1 explains 57.62% in Marketing Campaign, 17.57% in Digital Marketing, and 18.75% in Customer Churn.](pca-variance.svg)

- **A few dimensions captured most campaign variation.** PC1 explained **57.62%** of the variance across six standardized spending, purchase-channel, and income features. The first three components accounted for **over 80%**. The first two components showed a core group and a tail of outliers, not cleanly separated customer segments. PCA describes feature variation; these percentages do not measure response prediction.
- **High accuracy hid weak responder coverage.** The default Random Forest recorded **87.64% mean accuracy across five CV folds**. On a separate 444-customer test split, the tuned model scored **88% accuracy**, but responder precision was **0.67**, recall was **0.29**, and F1 was **0.40**. It caught about **18 of 62 responders** and missed about **44**. Predicting everyone as a non-responder would have scored **86%** accuracy on the same split.
- **The outreach decision changes when recall matters.** A 67% precision model can help build a small shortlist, but 29% recall is too low if the goal is to reach most likely responders. Before using the model, compare precision and recall at a fixed contact budget and test the chosen threshold on a later campaign.

## Methodology

| Stage | Approach |
| --- | --- |
| **Inspect and prepare** | Reviewed distributions and missing values; used complete cases for the selected PCA features. |
| **Explore customer structure** | Used StandardScaler and PCA to compare cumulative explained variance and visualize the first two components of each dataset. |
| **Model response** | Trained Random Forest classifiers separately on the original predictors, not on PCA scores. Used five-fold CV for the default model and a three-fold grid search on the training split. The campaign search chose 50 trees and a maximum depth of 10. |
| **Evaluate for outreach** | Read precision, recall, and F1 by class alongside accuracy and test-set class counts. |

## Dataset comparisons

| Dataset | PC1 variance | What the analysis showed |
| --- | ---: | --- |
| **Marketing Campaign** | **57.62%** | More variance concentrated in one component than in the other two datasets. The campaign classifier still missed most responders. |
| Digital Marketing | 17.57% | The PCA projection did not reveal clear groups. On the saved test run, the tuned model reached 89% accuracy but only 23% recall for non-converters; 88% of the test split was already in the conversion class. |
| Customer Churn | 18.75% | Variation was spread across multiple components, without clearly separated groups. The notebook's near-perfect random-split score was not a reliable headline result: its five-fold accuracy was about 80.5%. |

The original report also included illustrative heatmaps and bubble plots built from simulated values. Those cells are excluded here; their correlations are not evidence about real ad spend, income, or conversion. For a future campaign run, fit encoding inside each validation fold, exclude identifiers and any features not available before outreach, and use a time-based holdout if campaign dates are available.

## Run the notebooks

| File | Purpose |
| --- | --- |
| [01-customer-pca.ipynb](01-customer-pca.ipynb) | Standardize features, plot explained variance, and compare the first two principal components |
| [02-campaign-classification.ipynb](02-campaign-classification.ipynb) | Run the campaign classifier and optional conversion and churn comparisons |
| [requirements.txt](requirements.txt) | Python dependencies |

From the repository folder:

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
mkdir -p data
jupyter lab
```

Download the campaign workbook from [Marketing Campaign](https://www.kaggle.com/datasets/rodsaldanha/arketing-campaign) and place it at `data/marketing_campaign.xlsx`. For the optional comparisons, use `data/digital_marketing_campaign_dataset.csv` from [Prediction in Digital Marketing](https://www.kaggle.com/datasets/rabieelkharoua/predict-conversion-in-digital-marketing-dataset) and `data/customer_churn_dataset-testing-master.csv` from [Customer Churn Dataset](https://www.kaggle.com/datasets/muhammadshahidazeem/customer-churn-dataset). Then run each notebook from top to bottom. Inputs are not redistributed. The public notebooks retain the original analysis steps, with simpler loading and cleared outputs. The results here come from the saved project runs, not a new model run.
