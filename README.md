# Fake News Detection — Backend

A Flask API for classifying submitted news text as **FAKE** or **REAL**. The service loads a trained Logistic Regression model and TF-IDF vectorizer, returns class probabilities and confidence, and adds basic text analysis such as word count, sentiment, and readability.

This repository is the backend for the companion [FND-FRONTEND](https://github.com/manasvvy/FND-FRONTEND) project. Model predictions are estimates from the project dataset and should not be treated as definitive fact-checking.

## API

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `GET` | `/api/` | Check that the API is running |
| `GET` | `/api/health` | Health check |
| `POST` | `/api/analyze` | Analyze news text |

Example request:

```bash
curl -X POST http://localhost:5000/api/analyze \
  -H "Content-Type: application/json" \
  -d '{"text":"Paste the news article text here."}'
```

The response includes the prediction, confidence, real/fake probabilities, timestamp, and text-analysis fields. Empty text is rejected.

## Requirements and local setup

Use Python 3 and install the pinned dependencies:

```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
python api.py
```

The API listens on port `5000` by default. The API module loads `logreg_model.pkl` and `tfidf_vectorizer.pkl` from the working directory. Ensure these compatible model artifacts are present before starting the service; the repository also contains artifacts for other evaluated models.

## Model artifacts

The repository includes trained model/vectorizer files, including Logistic Regression, Naive Bayes, SVM, KNN, neural-network, and LSTM artifacts. Pickle/joblib and Keras artifacts should only be loaded from trusted sources and may depend on compatible package versions.

The project reports **89.89% accuracy** for its LSTM evaluation. Evaluation results depend on the dataset and methodology and are not a guarantee of real-world performance.

## Notes

The Flask app enables permissive CORS for development. Restrict allowed origins and disable debug mode before deploying to a public or production environment. Do not send sensitive information to a demo deployment.

## License

No license has been specified. Contact the repository owner before reuse or redistribution.
