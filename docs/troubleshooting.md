# Troubleshooting Guide

Common problems for the Flask → Cloud Build → Artifact Registry → Cloud Run pipeline, with symptom, likely cause, how to check and how to fix. Replace `SERVICE`, `REGION` and `PROJECT_ID` with your own values.

## 1. Cloud Build fails

**Symptom:** The build shows a red status in Cloud Build → History.

**Check:**
```
gcloud builds list --limit=5
gcloud builds log BUILD_ID
```

**Common causes:**
- Syntax error or wrong indentation in `cloudbuild.yaml`
- Error in a `Dockerfile` instruction (missing file, failed `pip install`)
- Typo in a substitution variable

**Fix:** Read the first error in the log (not the last one), correct the file, commit again to trigger a new build.

## 2. Permission denied when pushing to Artifact Registry

**Symptom:** The build fails at the push step with a "denied" or "permission" error.

**Likely cause:** The service account used by Cloud Build cannot write to Artifact Registry.

**Check:** IAM page → find the service account used by the build → verify its roles.

**Fix:** Grant the least-privilege role needed:
```
gcloud projects add-iam-policy-binding PROJECT_ID \
  --member="serviceAccount:BUILD_SERVICE_ACCOUNT" \
  --role="roles/artifactregistry.writer"
```

## 3. Deploy to Cloud Run fails with permission error

**Likely cause:** The build service account is missing deploy permissions.

**Fix:** It needs `roles/run.admin` (to deploy) and `roles/iam.serviceAccountUser` (to act as the service's runtime service account). Grant only these, not broad roles like Owner or Editor.

## 4. Cloud Run: container failed to start

**Symptom:** Deploy fails with a message that the container did not start and listen on the expected port.

**Likely causes:**
- The app does not listen on `0.0.0.0` and the port from the `PORT` environment variable (default 8080)
- Gunicorn command is wrong in the `Dockerfile`
- The app crashes at startup (missing dependency)

**Check:**
```
gcloud run services logs read SERVICE --region=REGION --limit=50
docker run -p 8080:8080 IMAGE_NAME
```
Running the image locally often shows the same error immediately.

**Fix:** Make sure the app binds to `0.0.0.0:$PORT`, then rebuild.

## 5. The new version works badly: rollback

**Symptom:** A deploy succeeded but the application has errors.

**Fix:** Send traffic back to the previous revision:
```
gcloud run revisions list --service=SERVICE --region=REGION
gcloud run services update-traffic SERVICE --region=REGION \
  --to-revisions=PREVIOUS_REVISION=100
```
Then investigate the bad revision calmly. Image tags use the Git commit SHA, so each revision can be traced to its exact code.

## 6. 403 Forbidden when opening the service URL

**Likely cause:** The service does not allow unauthenticated access.

**Fix (only if the service must be public):** grant `roles/run.invoker` to `allUsers`, or deploy with `--allow-unauthenticated`. Keep internal services private.

## 7. Reading logs quickly

```
gcloud logging read "resource.type=cloud_run_revision AND resource.labels.service_name=SERVICE" --limit=20
```
Filter by `severity>=ERROR` to see only errors.
