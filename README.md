# Unsupervised Learning: Clustering Countries for HELP International

This project uses unsupervised learning to group 167 countries by socio-economic and health indicators. The goal is to work out which countries most need aid.

## The scenario

HELP International is an NGO that has raised money for aid and has to decide where to spend it. The data has no labels saying which countries are "in need", so clustering is used to find natural groups of countries. Those groups are then turned into a ranked shortlist for aid.

## Project structure

```
Unsupervised learning/
├── HELP international/
│   ├── data/
│   │   └── Country-data.csv                     # 167 countries × 10 columns
│   └── notebooks/
│       ├── Country_Data_Clustering (1).ipynb    # Full walkthrough: K-Means, Hierarchical, DBSCAN, PCA
│       ├── Country_Data_Clustering.ipynb        # Earlier version: K-Means, Hierarchical, PCA (no DBSCAN)
│       ├── country_data_morning.ipynb           # Class notes (morning session)
│       └── country_data_evening.ipynb           # Class notes (evening session)
└── Notes/
    └── Cross-Validation_and_Hyperparameter_Tuning.pdf
```

## Dataset

`Country-data.csv` has 167 rows, one per country. It has no missing values and no duplicates.

| Column | Meaning | Unit |
|---|---|---|
| `country` | Country name (identifier, not used as a feature) | text |
| `child_mort` | Deaths of children under 5 per 1,000 live births | rate |
| `exports` | Exports of goods and services | % of GDP per capita |
| `health` | Total health spending | % of GDP per capita |
| `imports` | Imports of goods and services | % of GDP per capita |
| `income` | Net income per person | US$ |
| `inflation` | Annual growth rate of total GDP | % |
| `life_expec` | Average life expectancy at birth | years |
| `total_fer` | Children born per woman | count |
| `gdpp` | GDP per capita | US$ |

## What the main notebook covers

`Country_Data_Clustering (1).ipynb` goes through the full workflow step by step:

1. **Load and understand the data:** data dictionary, summary statistics, quality checks.
2. **Exploratory data analysis:** distributions, outliers (kept on purpose), correlations, pair plots.
3. **Feature scaling:** `StandardScaler`, and why distance-based methods need it.
4. **K-Means:** choosing `k` with the elbow method and silhouette scores, fitting with `k = 3`, and profiling the clusters.
5. **Hierarchical clustering:** comparing linkage methods (single, complete, average, Ward), cophenetic correlation, and reading and cutting the dendrogram.
6. **DBSCAN:** choosing `eps` from a k-distance plot, and using DBSCAN to detect outliers.
7. **Comparing algorithms:** crosstabs, silhouette scores on a like-for-like basis, Adjusted Rand Index, and the countries where the methods disagree.
8. **PCA:** explained variance, loadings (PC1 works out as a "development axis"), 2D visualisation of the clusters, and re-clustering on reduced dimensions.
9. **Answering the business question:** the countries flagged as least developed by both K-Means and hierarchical clustering, ranked by GDP per capita and child mortality.
10. **Recap and practice exercises.**

### Key findings

- Three tiers of countries come out clearly: **Least Developed (needs aid)**, **Developing** and **Developed**.
- K-Means and hierarchical clustering mostly agree. Where they disagree, it is almost always about borderline countries.
- DBSCAN treats the countries as one continuous blob rather than separate groups. It is most useful here for flagging unusual countries, such as oil states, small trade hubs and countries with extreme inflation.
- K-Means on the first 5 principal components (about 90% of the variance) gives exactly the same grouping as K-Means on all 9 features.

## Setup

Requirements: Python 3.10+ and Jupyter.

```bash
python3 -m venv .env
source .env/bin/activate
pip install pandas numpy matplotlib seaborn scikit-learn scipy jupyter
jupyter notebook
```

> **Data path:** the notebooks load the data with `pd.read_csv('Country-data.csv')`, but the file is in `HELP international/data/`. Before running a notebook, either change that line to `pd.read_csv('../data/Country-data.csv')` or copy the CSV into `notebooks/`.

## Outputs

Running the main notebook to the end writes two CSV files to the working directory:

- `country_clustering_results.csv`: every country with its K-Means, hierarchical and DBSCAN cluster labels.
- `priority_countries_for_aid.csv`: the ranked shortlist of countries recommended for aid.

## Additional notes

`Notes/Cross-Validation_and_Hyperparameter_Tuning.pdf` contains reference notes on cross-validation and hyperparameter tuning.
