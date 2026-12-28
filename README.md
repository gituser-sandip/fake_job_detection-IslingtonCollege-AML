# Fake Job Advertisement Detection

Milestone 1 prototype for classifying job advertisements as legitimate or potentially fraudulent. The notebook compares a TF-IDF and Logistic Regression baseline with an LSTM model and uses LIME to inspect individual Logistic Regression predictions.

## Files

- `fake_job_detection.ipynb` — executed prototype notebook with saved outputs.
- `data/fake_job_postings.csv` — EMSCAD dataset copy used by the notebook.
- `requirements.txt` — Python package dependencies.

## Run the notebook

Use Python 3.12 or a compatible Python environment. From this folder:

```powershell
python -m pip install -r requirements.txt
jupyter notebook fake_job_detection.ipynb
```

The notebook expects the CSV at `data/fake_job_postings.csv`. It uses a fixed random seed and a stratified 80/20 train/test split.

## Dataset

The dataset contains 17,880 labelled job advertisements. The target column is `fraudulent` (`0` = legitimate, `1` = fraudulent). Dataset source and original research are cited in the coursework report. Because the classes are imbalanced, review fraudulent-class precision, recall and F1 alongside accuracy.
