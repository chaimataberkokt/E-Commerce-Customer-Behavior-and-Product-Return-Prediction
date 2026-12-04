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
