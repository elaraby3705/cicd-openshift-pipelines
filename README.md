# CI/CD Final Project: GitHub Actions & OpenShift Pipelines

Automated CI/CD pipeline project demonstrating continuous integration with **GitHub Actions** and continuous delivery using **Tekton / OpenShift Pipelines**.

---

## 📋 Project Overview

This repository contains the configuration and workflows required to automate code linting, unit testing, container image building, and deployment to an OpenShift cluster.

### Key Components
- **GitHub Actions (`.github/workflows/workflow.yml`)**: Automatically runs `flake8` linting and `nose` unit tests on push and pull request events.
- **Tekton Tasks (`.tekton/tasks.yml`)**: Custom reusable Tekton tasks for workspace `cleanup` and running `nose` tests inside a `python:3.9-slim` container.
- **OpenShift Pipeline**: Orchestrates the end-to-end delivery flow using a PersistentVolumeClaim (`oc-lab-pvc`, `1GB`, `output` workspace) across the following stages:
  1. `cleanup`
  2. `git-clone`
  3. `flake8`
  4. `nosetests`
  5. `buildah` (Build & push container image)
  6. `oc deploy` (Deploy to OpenShift)

---

## 📂 Repository Structure

```text
ci-cd-final-project/
├── .github/
│   └── workflows/
│       └── workflow.yml    # GitHub Actions CI workflow (lint & unit tests)
├── .tekton/
│   └── tasks.yml           # Tekton custom tasks (cleanup & nose)
├── README.md               # Project documentation
└── ...                     # Application source files & tests
```

---

## 🚀 Getting Started

### 1. Local Verification
Run linting and unit tests locally before pushing:

```bash
# Install dependencies
pip install -r requirements.txt

# Run flake8 linting
flake8 service --count --select=E9,F63,F7,F82 --show-source --statistics
flake8 service --count --max-complexity=10 --max-line-length=127 --statistics

# Run nose unit tests
nosetests -v --with-spec --spec-color
```

### 2. GitHub Actions CI
Every push triggers `.github/workflows/workflow.yml`, which executes:
- **Linting step**: Validates code style and syntax errors with `flake8`.
- **Testing step**: Executes unit tests using `nose`.

### 3. OpenShift / Tekton CD
1. Ensure the PersistentVolumeClaim (`oc-lab-pvc`, `1GB`) is bound to the pipeline `output` workspace.
2. Apply the Tekton tasks:
   ```bash
   oc apply -f .tekton/tasks.yml
   ```
3. Trigger the OpenShift Pipeline run and verify that all tasks complete with status **`Succeeded`**.
4. Confirm the running application logs display the service listening on port `8000` (e.g., `SERVICERUNNING` on port `8000`).

---

## ✅ Final Project Deliverables Checklist

### GitHub URLs (Tasks 1–5)
- **Task 1 — Repository URL**: `<insert-github-repo-url>`
- **Task 2 — GitHub Actions Linting Step**: `<insert-workflow-yml-lint-line-url>`
- **Task 3 — GitHub Actions Test Step**: `<insert-workflow-yml-test-line-url>`
- **Task 4 — Tekton `cleanup` Task**: `<insert-tasks-yml-cleanup-line-url>`
- **Task 5 — Tekton `nose` Test Task**: `<insert-tasks-yml-nose-line-url>`

### OpenShift & Actions Screenshots (Tasks 6–10)
- **Task 6**: `oc-pipelines-console-pvc-details.png` — PVC details (`oc-lab-pvc`) showing `Bound` status and `1GB` capacity.
- **Task 7**: `cicd-github-validate.png` — Successful GitHub Actions workflow run (green checkmarks).
- **Task 8**: `oc-pipelines-oc-final.png` — OpenShift Pipeline details view.
- **Task 9**: `oc-pipelines-oc-green.png` — Successful OpenShift PipelineRun (all tasks green).
- **Task 10**: `oc-pipelines-app-logs.png` — Running application logs from OpenShift console.

---

## 🛠️ Tech Stack
- **CI**: GitHub Actions, `flake8`, `nose`
- **CD**: OpenShift Pipelines (Tekton), `buildah`, `oc` CLI
- **Runtime**: Python 3.9