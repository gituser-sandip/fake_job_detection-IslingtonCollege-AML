# Fake Job Advertisement Detection

## Project title

Fake Job Advertisement Detection Using Classical and Deep Learning Text Classification Models

## Problem statement

Online recruitment platforms contain legitimate and fraudulent job advertisements. The project will develop a text-classification prototype that predicts whether a job advertisement is legitimate or fraudulent and explains which words influence the prediction.

## Dataset

The project uses the Employment Scam Aegean Dataset (EMSCAD), downloaded as `data/fake_job_postings.csv`.

- Total advertisements: 17,880
- Legitimate advertisements: 17,014
- Fraudulent advertisements: 866
- Target column: `fraudulent` (`0` = legitimate, `1` = fraudulent)
- Main text fields: `title`, `company_profile`, `description`, `requirements`, and `benefits`
- The five text fields will be combined into one text input for the NLP models.

The dataset is strongly imbalanced, so the project will report precision, recall, and F1-score for the fraudulent class, alongside accuracy and a confusion matrix. Accuracy will not be treated as the only measure of success.

## Models

### Classical model

TF-IDF features with Logistic Regression. The pipeline will use a stratified train/test split and class weighting to reduce the effect of class imbalance.

### Deep-learning model

An LSTM network implemented with PyTorch. The combined text will be tokenised, converted to integer sequences, padded to a fixed length, and passed through an embedding layer, LSTM layer, dropout, and binary output layer.

### Explainability

LIME will be applied to the Logistic Regression text pipeline. It will show which words in an individual job advertisement increase or decrease the predicted probability of fraud. The explanation will be interpreted cautiously because word importance indicates model behaviour, not proof that a posting is fraudulent.

## Planned evaluation

- Accuracy
- Precision for the fraudulent class
- Recall for the fraudulent class
- F1-score for the fraudulent class
- Confusion matrix
- ROC-AUC and/or precision-recall curve
- Comparison of the Logistic Regression and LSTM models

## Ethical considerations

- False negatives may expose job seekers to financial loss, identity theft, or privacy risks.
- False positives may incorrectly damage the reputation of legitimate employers or prevent genuine vacancies from being shown.
- The labels reflect the dataset's annotation process and may not represent all types of recruitment fraud.
- The data is historical, so scam language and recruitment practices may change over time.
- The model must be treated as a moderation-support tool, not an automatic final decision-maker.
- Bias may arise if the model learns correlations with location, employment type, industry, or writing style instead of genuine fraud indicators.
