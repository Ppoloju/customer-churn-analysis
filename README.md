# Customer Churn Analysis and Exploration

CodeNova AI/ML Internship, Batch 02 | Task 1

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ppoloju/customer-churn-analysis/blob/main/Task1_Customer_Churn_Analysis.ipynb)

## Overview
Exploratory data analysis of the Telco Customer Churn dataset (7,043 customers, 21 columns) to find out why customers leave and what the company can do to keep them. Every code cell in the notebook is followed by a short "Learnings" section that explains what the code does and what was understood from the output.

## Dataset
| Source | Link |
|---|---|
| Kaggle (original) | https://www.kaggle.com/datasets/blastchar/telco-customer-churn |
| Hugging Face mirror | https://huggingface.co/datasets/scikit-learn/churn-prediction |
| IBM Community (source and data dictionary) | https://community.ibm.com/community/user/businessanalytics/blogs/steven-macko/2019/07/11/telco-customer-churn-1113 |

The notebook downloads the data automatically and asks for a file upload only if the download fails.

## What the notebook covers
- Dataset ingestion and statistical profiling: shape, data types, distributions, duplicates and missing values (including blank strings)
- Data cleaning with documented assumptions
- Churn distribution, churn by contract type, churn by tenure and monthly charges
- Correlation heatmap for tenure, monthly charges, total charges, contract length and churn
- Other churn drivers: internet service, payment method, online security and tech support
- Conclusions and retention recommendations

## Tech Stack
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter / Google Colab

## Setup
```bash
git clone https://github.com/Ppoloju/customer-churn-analysis.git
cd customer-churn-analysis
pip install -r requirements.txt
jupyter notebook Task1_Customer_Churn_Analysis.ipynb
```
Alternatively, open the notebook in Google Colab and choose Runtime, Run all.

## Repository Structure
```
Task1_Customer_Churn_Analysis.ipynb   Executed notebook with outputs
figures/                     High-resolution chart images (300 dpi)
requirements.txt             Python dependencies
README.md
LICENSE
```

## Key Findings
- Roughly one in four customers churns, and the classes are imbalanced.
- Contract type is the strongest driver. Month-to-month customers churn far more often than one-year or two-year customers.
- Churn is concentrated among new customers and falls steadily as tenure grows.
- Customers who leave pay more per month on average than customers who stay.
- Fibre optic internet, electronic check payment, and missing online security or tech support are linked to higher churn.

| Metric | Value |
|---|---|
| Overall churn rate | 26.5% |
| Month-to-month churn rate | 42.7% |
| One-year churn rate | 11.3% |
| Two-year churn rate | 2.8% |
| Median tenure, churned vs retained customers | 10 vs 38 months |
| Correlation of tenure with churn | -0.35 |

## Visualisations
| | |
|---|---|
| ![Churn distribution](figures/01_churn_distribution.png) | ![Contract churn](figures/02_contract_wise_churn.png) |
| ![Tenure and charges](figures/03_tenure_monthly_charges_by_churn.png) | ![Correlation heatmap](figures/05_correlation_heatmap.png) |

## Recommendations
- Offer incentives that move month-to-month customers onto longer contracts.
- Run an onboarding programme for the first 6 to 12 months.
- Bundle online security and tech support into standard plans.
- Review pricing and service quality for fibre optic customers, and reduce friction for electronic check payers.

## Limitations
The analysis is observational, so the relationships found are associations and do not prove causes. The dataset is an IBM sample dataset and does not include customer satisfaction or competitor data.

## Credits
Dataset: IBM sample data sets, distributed through Kaggle.

## License
MIT
