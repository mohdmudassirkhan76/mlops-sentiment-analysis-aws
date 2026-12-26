# End-to-End MLOps Sentiment Analysis

A production-style machine learning system that takes a sentiment classification model from training to a monitored, containerised API deployed on AWS — built to practise the full MLOps lifecycle, not just model accuracy.

## Results

| Metric | Score |
|---|---|
| Accuracy | **78%** |
| F1 score | **0.77** |

Model: **TF-IDF + Logistic Regression** — a deliberately simple, fast, interpretable baseline, chosen so the engineering around it could be the focus.

## Pipeline

Data → Preprocessing → TF-IDF features → Logistic Regression → FastAPI service → Docker image → GitHub Actions CI/CD → AWS ECR → AWS EKS (Kubernetes), with MLflow experiment tracking, DVC data versioning, and Prometheus + Grafana monitoring.

## What's inside

- **Training** — text cleaning, TF-IDF vectorisation, Logistic Regression with evaluation (accuracy, F1, confusion analysis).
- **Experiment tracking** — MLflow logs parameters, metrics and model artefacts for every run, so results are reproducible.
- **Data versioning** — DVC tracks datasets and model files alongside Git, keeping code and data in sync.
- **API** — FastAPI service exposing a prediction endpoint with request validation and health checks.
- **Containerisation** — Docker image for consistent local and cloud runs.
- **CI/CD** — GitHub Actions pipeline builds and pushes the image to AWS ECR on every merge.
- **Deployment** — Kubernetes on AWS EKS runs the service; EC2/S3/IAM used across the setup.
- **Monitoring** — Prometheus scrapes service metrics; Grafana dashboards track request rates, latency and errors.

## API example

Request: POST /predict with JSON {"text": "This movie was absolutely wonderful!"}
Response: {"sentiment": "positive", "confidence": 0.91}

## Run locally

docker build -t sentiment-api .
docker run -p 8000:8000 sentiment-api
API docs at http://localhost:8000/docs

## Tech stack

Python · scikit-learn · TF-IDF · FastAPI · Docker · Kubernetes · MLflow · DVC · AWS (EC2, ECR, EKS, S3, IAM) · GitHub Actions · Prometheus · Grafana

## What I'd improve next

- Compare transformer embeddings against the TF-IDF baseline and track the trade-off in latency and cost.
- Add automated retraining triggers when monitored drift crosses a threshold.
- Load testing and autoscaling rules for the EKS deployment.

## About me

**Mohd Mudassir Khan** — Machine Learning / AI Engineer, Hyderabad, India. B.Tech in Artificial Intelligence & Data Science (2025); Post Graduate Certification in Data Science, IIT Guwahati.

[LinkedIn](https://www.linkedin.com/in/mohd-mudassir-khan-14522a37b) · [GitHub](https://github.com/mohdmudassirkhan76)
