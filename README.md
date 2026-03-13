# NYC Yellow Taxi Trip Analysis

Machine learning pipeline to predict taxi tip amounts using the NYC Yellow Taxi Trip dataset (January 2024).

## Setup

```bash
pip install -r requirements.txt
```

## Running the Notebooks

1. **Assignment 1** (`assignment1.ipynb`): Data ingestion, cleaning, feature engineering, SQL analysis, visualisations.
   - Downloads raw data automatically on first run
   - Run all cells, then run the final save cell to produce `data/cleaned_taxi_jan2024.parquet`

2. **Assignment 2** (`assignment2.ipynb`): Feature engineering, model training, evaluation, interpretation.
   - Requires `data/cleaned_taxi_jan2024.parquet` from Assignment 1
   - No GPU required; all models train on CPU

## Repository Structure

```
├── assignment1.ipynb
├── assignment2.ipynb
├── requirements.txt
├── README.md
├── .gitignore
└── data/               # excluded from git
    └── raw/
        ├── yellow_tripdata_2024-01.parquet
        └── taxi_zone_lookup.csv
```

## .gitignore

The `data/` directory and model artifacts are excluded from version control (see `.gitignore`).
