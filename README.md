# Alzheimer’s Diagnosis Classification

A binary classification notebook for CMPE 301 (Data Science). It parses patient records supplied as plain text, joins them with diagnosis labels, and uses a decision tree to predict masked labels.

## Workflow

1. Parse each 33-line patient record and join it to the target file by patient ID.
2. Train a scikit-learn decision tree on 1,612 labeled records using 32 features.
3. Export 537 binary predictions in the order of the masked rows in the target file.

The masked labels were unavailable for evaluation, so the notebook reports prediction counts and array dimensions.

## Data source and input format

The notebook uses the CMPE 301 course handout. Its record count and fields match the [Alzheimer’s Disease Dataset on Kaggle](https://www.kaggle.com/datasets/rabieelkharoua/alzheimers-disease-dataset), listed here as a reference.

| Course file | Contents |
| --- | --- |
| `data/all_info.txt` | Patient features, with 33 lines per record. |
| `data/all_target.txt` | Diagnosis labels by patient ID, including 537 entries marked `MASKED`. |

The Kaggle CSV has a different format. Reproducing the assignment predictions requires the course files and their original mask.

## Run locally

Use Python 3.9 or newer. From the repository root:

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

Place authorized copies of the course files at `data/all_info.txt` and `data/all_target.txt`. Open `alzheimers_classification.ipynb` and run all cells. The notebook writes `predictions.npy` to the repository root.
