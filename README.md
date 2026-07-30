markdown
# DevOps Repo — Flask App with CI/CD to Cloud Run

Flask app containerized with Docker, deployed to Google Cloud Run, with automated CI/CD via Cloud Build.

## Stack
Python/Flask · Gunicorn · Docker · Google Artifact Registry · Cloud Run · Cloud Build

## Structure

devops-repo/
├── main.py # Flask app
├── requirements.txt
├── templates/
├── Dockerfile
└── cloudbuild.yaml # CI/CD pipeline


## How it works
1. **Build** — Docker image built from `Dockerfile`, tagged with commit SHA
2. **Push** — image uploaded to Artifact Registry
3. **Deploy** — Cloud Build automatically deploys the new image to Cloud Run on every push to `main`

## Run locally
```bash
pip install -r requirements.txt
python main.py
```

Or with Docker:
```bash
docker build -t devops-image .
docker run -p 8080:8080 devops-image
```
