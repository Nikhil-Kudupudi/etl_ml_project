# Student Exam Performance Predictor (ETL + ML pipeline)

An end-to-end machine learning project that predicts a student's **math score** from demographic and background features plus reading and writing scores. It has a modular training pipeline (ingestion, transformation, model selection) and a small Flask web app that serves predictions from the saved model.

## Features

- Data ingestion: reads `notebook/data/stud.csv` (1,000 rows), writes raw/train/test CSVs to `artifacts/` (80/20 split, `random_state=42`).
- Data transformation: `ColumnTransformer` with median imputation and scaling for numeric columns, most-frequent imputation, one-hot encoding and scaling for categorical columns.
- Model training: compares 7 regressors (Random Forest, Decision Tree, Gradient Boosting, Linear Regression, XGBoost, CatBoost, AdaBoost) with grid-search hyperparameter tuning, selects the best by R2 on the test split, and fails if the best R2 is below 0.6.
- Persists the best model and preprocessor to `artifacts/model.pkl` and `artifacts/preprocessor.pkl` (via `dill`).
- Flask UI: form at `/predictdata` that returns the predicted math score.
- Custom exception class and file logger in `src/`.
- Notebooks for EDA and model training experiments.

## Architecture

```mermaid
flowchart LR
    A[notebook/data/stud.csv] --> B[DataIngestion]
    B --> C[artifacts/train.csv, test.csv]
    C --> D[DataTransformation]
    D --> E[ModelTrainer]
    D --> F[artifacts/preprocessor.pkl]
    E --> G[artifacts/model.pkl]
    F --> H[Flask app.py]
    G --> H
```

## Tech stack

| Area | Tools |
|------|-------|
| Language | Python |
| Data / ML | pandas, numpy, scikit-learn, CatBoost, XGBoost |
| Serialization | dill |
| Web | Flask, HTML templates |
| Analysis | seaborn, matplotlib, Jupyter notebooks |

## Project structure

```
app.py                      Flask app (routes: /, /predictdata)
setup.py                    Package metadata (name: ml_etl)
requirements.txt
src/
  components/
    data_ingestion.py       Load CSV, split, run full training when executed as a script
    data_transformation.py  Preprocessing pipeline
    model_trainer.py        Model comparison and selection
  pipeline/
    predict_pipeline.py     CustomData + PredictPipeline (loads artifacts, predicts)
    train_pipeline.py       Empty placeholder
  utils.py                  save_object, load_object, evaluate_model
  exception.py, logger.py
templates/                  index.html, home.html
notebook/                   EDA and model-training notebooks, dataset
artifacts/                  Generated data splits and pickled model/preprocessor
```

## Setup and run

```bash
pip install -r requirements.txt

# Train (run from the repo root); writes artifacts/model.pkl and preprocessor.pkl
python src/components/data_ingestion.py
# If imports fail, run as a module instead: python -m src.components.data_ingestion

# Start the web app
python app.py
```

Then open `http://localhost:5000/` and go to the prediction form at `/predictdata`.

## Configuration

No environment variables are used. Paths are hard-coded in the `*Config` dataclasses in `src/components/`.

## Known limitations / next steps

- No tests, CI, Dockerfile or deployment config.
- `train_pipeline.py` is empty; training is triggered from the `__main__` block of `data_ingestion.py`.
- `app.py` currently maps the `writing_score` form field to `reading_score` and vice versa; verify the field mapping before relying on predictions.
- The preprocessor is re-fit on the test split (`fit_transform`) in `data_transformation.py`; it should use `transform` to avoid leakage.
- `predict_pipeline.py` uses Windows-style backslash paths (`artifacts\model.pkl`), which break on Linux/macOS.
- The app runs with `debug=True` on `0.0.0.0`; not suitable for production.
- Generated artifacts, `catboost_info/` and TensorBoard event files are committed to the repo.
