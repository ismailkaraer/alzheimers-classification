# Alzheimer’s Diagnosis Classification

This project uses a decision tree to predict missing Alzheimer’s diagnosis labels from tabular data. The notebook parses plain-text records, joins them with known labels, and exports a binary prediction for each masked record.

I built this project for the Data Science course (CMPE 301) in the Computer Engineering program at Istanbul Bilgi University.

## Workflow

1. Parse each 33-line patient record and join it to the target file by patient ID.
2. Train a scikit-learn decision tree on 1,612 labeled records using 32 features.
3. Export 537 binary predictions in the order of the masked rows in the target file.

The masked labels were unavailable for evaluation, so the notebook reports prediction counts and array dimensions.

## Data source and input format

The repository includes the two plain-text data files provided with the course assignment.

| Course file | Contents |
| --- | --- |
| [`data/all_info.txt`](data/all_info.txt) | Patient features, with 33 lines per record. |
| [`data/all_target.txt`](data/all_target.txt) | Diagnosis labels by patient ID, including 537 entries marked `MASKED`. |

## Run locally

Use Python 3.9 or newer. From the repository root:

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

Open `alzheimers_classification.ipynb` and run all cells. The notebook writes `predictions.npy` to the repository root.
