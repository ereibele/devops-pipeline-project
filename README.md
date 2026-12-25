# Trinitech DevOps CI/CD Pipeline Project

## Project Overview
End-to-end CI/CD workflow using GitHub, Jenkins, Docker and CentOS Stream 9 (RHEL-compatible).
A push to GitHub triggers a Jenkins pipeline through a webhook. Jenkins validates the application,
builds a Docker image tagged with the build number, deploys it to a separate server over SSH and
checks the health endpoint. If the health check fails, the pipeline restores the previous image.

## Architecture
```mermaid
flowchart TD
  A[Developer on devws01] -->|git push| B[GitHub]
  B -->|webhook| C[smee.io relay]
  C --> D[smee-client on jenkins01]
  D --> E[Jenkins]
  E -->|Docker image over SSH| F[deploy01 port 8080]
  F --> G{Health check}
  G -->|pass| H[Deployment successful]
  G -->|fail| I[Roll back to previous image]
```

## Technologies
- CentOS Stream 9, systemd, firewalld
- Git and GitHub
- Python 3.12 and Flask 3.1.3
- Docker (python:3.12-slim)
- Jenkins 2.580.3 LTS (Java 21)
- SSH key authentication

## Repository Structure
- `app.py`, `requirements.txt`: application
- `Dockerfile`, `.dockerignore`: image build
- `Jenkinsfile`: pipeline
- `docs/`: notes
- `.gitignore`

## Pipeline Stages
1. Checkout
2. Environment Info
3. Install Dependencies
4. Application Validation (`python -m py_compile`)
5. Docker Build
6. Save Image
7. Transfer Image
8. Capture Previous Image
9. Deploy
10. Health Check (6 attempts, 5 seconds apart)

## Deployment Process
The image is saved to a tar file, copied to deploy01 with scp, loaded with docker load and run as
`trinitech-devops-app` on port 8080.

## Health Check
    curl -f http://deploy01:8080/health
    {"application":"trinitech-devops-app","status":"healthy","version":"1.6"}

## Troubleshooting
Start with the first failed stage in the Console Output. Reproduce the command as the jenkins user.
Use docker logs and journalctl. A green GitHub delivery does not prove Jenkins received the event.

## Security Considerations
Key-based SSH with host key checking, the relay URL treated as a secret, no secrets in this
repository, and Jenkins not exposed to the Internet.

## Future Improvements
Unit tests, a health test before deploy, a container registry, Jenkins Credentials, image scanning,
notifications, approval gates, a webhook secret and HTTPS.
