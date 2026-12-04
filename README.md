# Customer Behavior and Product Returns

This project analyzes E-commerce delivery data from Algeria to understand order outcomes,
identify factors associated with failed deliveries, segment customer behavior,
and explore models for predicting whether an order is delivered or returned.

## Project structure

```text
.
|-- notebooks/
|   `-- customer_behavior_notebook.ipynb
|-- Data/                         # Local input data; intentionally not tracked
|-- .gitignore
|-- README.md
`-- requirements.txt
```

The report and source datasets are intentionally excluded from this repository.
The notebook expects these files locally in the `Data/` directory:

- `delivered_csv.csv`
- `returned_csv.csv`
- `communes_ids.csv`

Obtain the data from its authorized source and place the files in `Data/` before
running the notebook. Do not commit the data or the project report.

## Analysis workflow

The notebook walks through the following stages:

1. Inspect and clean the delivered, returned, and commune datasets, including
   missing values, duplicates, outliers, and inconsistent columns.
2. Estimate missing dispatch information and combine delivered and returned
   orders into a dataset with an order-outcome target.
3. Engineer features and explore order outcomes, numerical distributions, and
   feature correlations.
4. Train and evaluate classification models for order outcome prediction.
5. Explore customer/order segments with clustering and assess cluster quality
   and stability.

Classification evaluation includes a confusion matrix and test-set metrics.
Clustering analysis compares approaches using measures such as silhouette and
Davies-Bouldin scores, then profiles the resulting groups.

## Setup

From the project root, create and activate a virtual environment in PowerShell:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## Run the analysis

Start Jupyter from the project root so the notebook can find `Data/`:

```powershell
jupyter notebook notebooks\customer_behavior_notebook.ipynb
```

Run the notebook cells in order. The notebook covers preprocessing,
exploratory analysis, feature engineering, classification, and clustering.

The notebook is committed without saved cell outputs to avoid publishing
data-derived tables or plots. Running it with the authorized input data will
generate outputs in your local Jupyter session.

## Data handling

The input data was supplied for analysis and is not included here. Keep it
within the permitted access and sharing terms, and do not add raw or
data-derived files to commits. The `.gitignore` excludes the `Data/` folder,
CSV files, PDFs, and Jupyter checkpoint files.
