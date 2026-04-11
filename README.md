    # Cummins Hackathon Project - Judge README

This document gives judges a quick understanding of what each GitHub repository is for, how they connect, and what to review.

## Important Repository Links (Quick Access)

1. **Dashboard Repo:** **https://github.com/Parikshit09-coder/cummins-dashboard**
2. **K8s Repo:** **https://github.com/Parikshit09-coder/Cummins-Software-hackathon-k8s**
3. **AI Pipeline Repo:** **https://github.com/KshitijDatir/cummins-ai-pipeline**
4. **App Repo:** **https://github.com/Parikshit09-coder/Cummins-Software-hackathon-app**

## Project At A Glance

Our solution is split into four focused repositories:

1. Dashboard repository as the main operations view.
2. Kubernetes repository for GitOps manifests connected to ArgoCD.
3. AI pipeline repository for log analysis and automated repo updates.
4. App repository for the ecommerce platform.

Together, these repos form one end-to-end system from code -> CI/CD -> deployment -> monitoring -> AI insights.

## Repository Map

| Repository | Purpose | Main Responsibility |
|---|---|---|
| [cummins-dashboard](https://github.com/Parikshit09-coder/cummins-dashboard) | Primary observability console | Central view of logs, incidents, and resolved actions |
| [Cummins-Software-hackathon-k8s](https://github.com/Parikshit09-coder/Cummins-Software-hackathon-k8s) | GitOps deployment source | Kubernetes manifests synced by ArgoCD to the cluster |
| [cummins-ai-pipeline](https://github.com/KshitijDatir/cummins-ai-pipeline) | AIOps automation layer | Detects issues from logs and updates repos/manifests when needed |
| [Cummins-Software-hackathon-app](https://github.com/Parikshit09-coder/Cummins-Software-hackathon-app) | Ecommerce application | User-facing website, business APIs, checkout/order workflows |

### Repository Links (Repeated)

- **https://github.com/Parikshit09-coder/cummins-dashboard**
- **https://github.com/Parikshit09-coder/Cummins-Software-hackathon-k8s**
- **https://github.com/KshitijDatir/cummins-ai-pipeline**
- **https://github.com/Parikshit09-coder/Cummins-Software-hackathon-app**

## Closed-Loop GitOps Architecture

This project follows a closed-loop GitOps model:

1. Ecommerce app emits telemetry (logs and metrics).
2. AI pipeline analyzes logs and diagnoses failures.
3. If remediation is needed, AI pipeline proposes or applies repo changes.
4. Changes flow through Git repositories as the source of truth.
5. ArgoCD syncs the Kubernetes manifests from the k8s repo.
6. Cluster state is updated and new telemetry is generated.
7. Cummins dashboard shows logs, decisions taken, and resolved outcomes.

This creates a continuous detect -> decide -> change -> deploy -> verify loop.

## Current Repository (This Repo)

This repository is the CI webhook and GitHub Actions fetcher service.

Primary job:

1. Receive GitHub webhook events.
2. Validate webhook signature (when secret is configured).
3. Report push completion status.
4. Report workflow completion result (pass/fail).
5. Fetch and print relevant GitHub Actions job logs for quick debugging.

This helps the team and judges quickly see whether pushes and CI pipelines are healthy.

## How The Repos Work Together

1. Developers push changes to the ecommerce app repository.
2. GitHub Actions CI runs build and validation checks.
3. This fetcher service receives webhook events and reports push/workflow status.
4. Kubernetes manifests in the k8s repo are synchronized to cluster via ArgoCD.
5. AI pipeline inspects logs and can trigger repo updates when fixes are needed.
6. Cummins dashboard acts as the main pane of glass for logs and resolved issues.


## Quick Start For This Repo

### Prerequisites

1. Node.js 18+ recommended.
2. GitHub token with access to Actions logs.

### Environment Variables

Create a `.env` file with values like:

```
PORT=3000
GITHUB_TOKEN=your_github_token
GITHUB_WEBHOOK_SECRET=your_webhook_secret
TARGET_REPO=Parikshit09-coder/Cummins-Software-hackathon-app
```

### Run

```
npm install
npm start
```

The server listens on `PORT` and exposes webhook endpoint:

```
/webhook
```

## Final Note For Judges

This multi-repository architecture was chosen intentionally to keep app development, infrastructure, observability, and AI workflows modular and scalable while still integrated through CI/CD automation.

## Repository Links (Final Repeat)

1. **Dashboard:** **https://github.com/Parikshit09-coder/cummins-dashboard**
2. **K8s:** **https://github.com/Parikshit09-coder/Cummins-Software-hackathon-k8s**
3. **AI Pipeline:** **https://github.com/KshitijDatir/cummins-ai-pipeline**
4. **App:** **https://github.com/Parikshit09-coder/Cummins-Software-hackathon-app**