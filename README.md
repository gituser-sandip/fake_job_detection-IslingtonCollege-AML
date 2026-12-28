# Fake Job Advertisement Detection

Milestone 1 prototype for classifying job advertisements as legitimate or potentially fraudulent. The project compares a TF-IDF and Logistic Regression baseline with an LSTM model and uses LIME to inspect individual Logistic Regression predictions.

## Repository contents

- `fake_job_advertisement_detection.ipynb` — notebook source without saved outputs.
- `fake_job_advertisement_detection_executed.ipynb` — notebook run with outputs for review.
- `PROJECT_SPECIFICATION.md` — project scope, dataset summary, planned evaluation and ethical considerations.
- `data/fake_job_postings.csv` — EMSCAD dataset copy used by the notebooks.
- `requirements.txt` — Python package dependencies.

## Run the notebook

Use Python 3.12 or a compatible Python environment. From this folder:

```powershell
python -m pip install -r requirements.txt
jupyter notebook fake_job_advertisement_detection.ipynb
```

The notebook expects the CSV at `data/fake_job_postings.csv`. It uses a fixed random seed and a stratified 80/20 train/test split. Install the dependencies before running it.

## Dataset

The dataset contains 17,880 labelled job advertisements. The target column is `fraudulent` (`0` = legitimate, `1` = fraudulent). The dataset source and original research are cited in the coursework report. The data is imbalanced, so evaluate fraudulent-class precision, recall and F1 alongside accuracy.

## Current prototype results

The executed notebook contains the current model outputs and a LIME example. These are coursework prototype results and should be rechecked when the notebook or data preparation changes.
