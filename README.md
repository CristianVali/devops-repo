# DevOps Repo — Flask App with CI/CD to Cloud Run

This project demonstrates a complete CI/CD pipeline on Google Cloud. A simple Flask application is containerized with Docker, stored in Artifact Registry, and automatically deployed to Cloud Run using Cloud Build.

## Tech Stack

- Python / Flask
- Gunicorn
- Docker
- Google Cloud Build
- Google Artifact Registry
- Google Cloud Run

## Project Structure

```
devops-repo/
├── main.py              # Flask application
├── requirements.txt     # Python dependencies
├── templates/           # HTML templates
├── Dockerfile           # How the container image is built
├── cloudbuild.yaml     # Build and deploy steps for Cloud Build
└── docs/
    └── troubleshooting.md
```

## CI/CD Pipeline

```
GitHub (main)
      │
      ▼
Cloud Build
      │
      ▼
Docker Build
      │
      ▼
Artifact Registry
      │
      ▼
Cloud Run
```

On every push to the `main` branch, Cloud Build:

1. Builds the Docker image.
2. Tags it with the Git commit SHA.
3. Pushes it to Artifact Registry.
4. Deploys the latest version to Cloud Run.

## Run locally

```bash
pip install -r requirements.txt
python main.py
```

### Or with Docker

```bash
docker build -t devops-image .
docker run -p 8080:8080 devops-image
```
