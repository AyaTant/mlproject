# Student Exam Score Prediction: End-to-End Regression Project

Predicts a student's maths score from their reading and writing scores and background details. It covers the full process: exploring the data, comparing regression models, a training pipeline, and a Flask web app that can be deployed with Docker.

**Result:** linear regression did best of nine models, with a test R² of 0.88 and an average error of 4.2 marks out of 100.

## Data

`notebook/data/stud.csv` has 1,000 students, with gender, ethnic group, parents' education, lunch type, test preparation, and maths, reading and writing scores. The data is split 80/20 into training and test sets.

## Model comparison

Test-set R² for each model, from `notebook/2. MODEL TRAINING.ipynb`:

| Model | R² |
|---|---|
| Linear regression | 0.881 |
| Ridge | 0.881 |
| Random forest | 0.853 |
| AdaBoost | 0.853 |
| CatBoost | 0.852 |
| XGBoost | 0.828 |
| Lasso | 0.825 |
| K-nearest neighbours | 0.785 |
| Decision tree | 0.732 |

The simplest model won. Reading and writing scores have a mostly straight-line relationship with maths scores, and the more complex models overfitted: XGBoost scored 0.996 on training data but 0.828 on test data.

## How it works

| Stage | Code |
|---|---|
| Load and split the data | `src/components/data_ingestion.py` |
| Fill gaps, encode and scale features | `src/components/data_transformation.py` |
| Tune seven models with grid search and save the best | `src/components/model_trainer.py` |
| Load the saved model and predict | `src/pipeline/predict_pipeline.py` |
| Web app | `application.py` |
| Build and deploy to AWS | `Dockerfile`, `.github/workflows/main.yml` |

The training pipeline encodes the features slightly differently from the notebook. It also picks linear regression, with a test R² of 0.879, and saves it in `artifacts/`.

## Limitations and next steps

- Models are chosen by their test score. Cross-validation on the training data would be a fairer way to choose.
- The lint and unit-test steps in the workflow are placeholders.
- Using ethnicity, gender and lunch type to predict scores raises fairness questions, so this should not be used for real decisions about students.

## Running it

```bash
git clone https://github.com/AyaTant/mlproject.git
cd mlproject
pip install -r requirements.txt
python application.py          # then open http://localhost:8080/predictdata
```

To retrain the models:

```bash
pip install xgboost
python -m src.components.data_ingestion
```
