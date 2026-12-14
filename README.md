# 🚀 GitHub Actions – CI/CD Automation Practice

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![YAML](https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![CI/CD](https://img.shields.io/badge/CI%2FCD-Automation-success?style=for-the-badge)

---

## 📌 Project Overview

This repository demonstrates hands-on practice with GitHub Actions, workflow automation, and Continuous Integration (CI) using a simple Python application.

The primary objective of this project is to understand event-driven automation, workflow configuration, automated application validation, and industry-standard CI/CD practices.

---

## 🎯 Project Objectives

- Understand GitHub Actions architecture.
- Configure automated workflows using YAML.
- Execute Python applications through GitHub Actions.
- Understand workflow triggers, jobs, steps, and runners.
- Automate application validation.
- Monitor workflow execution and troubleshoot failures.
- Explore CI/CD security and production best practices.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| GitHub Actions | CI/CD and workflow automation |
| Python 3 | Application development and validation |
| YAML | Workflow configuration |
| Git | Version control |
| GitHub | Source code management |
| Linux | Workflow execution environment |

---

## 📂 Repository Structure

```text
github-actions/
│
├── .github/
│   └── workflows/
│       └── Workflow YAML files
│
├── app.py
│
└── README.md
```

| File / Directory | Description |
|------------------|-------------|
| `.github/workflows/` | GitHub Actions workflow definitions |
| `app.py` | Sample Python application |
| `README.md` | Project documentation |

---

## 🏗️ CI/CD Architecture

The following diagram illustrates a typical Continuous Integration workflow.

```mermaid
flowchart TD
    A[Developer] --> B[Git Push / Pull Request]
    B --> C[GitHub Repository]
    C --> D[GitHub Actions Trigger]
    D --> E[GitHub Actions Runner]
    E --> F[Checkout Source Code]
    F --> G[Setup Python Environment]
    G --> H[Execute Application]
    H --> I[Validate Application]
    I --> J{Validation Successful?}
    J -->|Yes| K[Workflow Passed]
    J -->|No| L[Workflow Failed]
    L --> M[Review Logs and Troubleshoot]
    M --> A
```

---

## ⚙️ GitHub Actions Concepts

| Component | Description |
|-----------|-------------|
| Workflow | Automated process defined using a YAML file |
| Event | Activity that triggers a workflow |
| Job | Collection of steps executed on a runner |
| Step | Individual command or reusable action |
| Action | Reusable automation component |
| Runner | Machine responsible for executing jobs |
| Context | Metadata available during workflow execution |
| Secrets | Secure storage for sensitive information |
| Artifact | File retained after workflow execution |
| Cache | Reusable files that improve workflow performance |
| Matrix | Strategy for executing jobs across multiple configurations |

---

## 🔄 Workflow Triggers

GitHub Actions supports multiple event-based triggers.

| Trigger | Description |
|---------|-------------|
| `push` | Executes when code is pushed |
| `pull_request` | Executes on pull request events |
| `workflow_dispatch` | Allows manual workflow execution |
| `schedule` | Executes workflows using cron schedules |
| `workflow_call` | Allows reusable workflow execution |
| `release` | Executes on configured release events |

Example:

```yaml
on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

  workflow_dispatch:
```

---

## 🚀 Getting Started

### Prerequisites

Ensure the following tools are available:

- Git
- Python 3
- GitHub account
- Basic Linux knowledge
- Basic YAML knowledge

### Step 1: Clone the Repository

```bash
git clone https://github.com/Nayakharikrishna/github-actions.git
```

### Step 2: Navigate to the Project Directory

```bash
cd github-actions
```

### Step 3: Verify Python Installation

```bash
python3 --version
```

### Step 4: Execute the Application

```bash
python3 app.py
```

### Expected Output

```text
Hello Harikrishna! Welcome to GitHub Actions.
Addition result: 30
Application executed successfully!
```

The application contains `greet(name)` and `add(a, b)` functions and does not require third-party Python dependencies.

---

## 📜 GitHub Actions Workflow

GitHub Actions workflows are stored inside:

```text
.github/workflows/
```

Explore the existing workflow configurations:

[View GitHub Actions Workflows](https://github.com/Nayakharikrishna/github-actions/tree/main/.github/workflows)

Each workflow defines its own triggers, jobs, runners, and execution steps.

---

## 🧪 Example Python CI Workflow

The following is a reference implementation of a Python Continuous Integration workflow.

It can be added as:

```text
.github/workflows/python-ci.yml
```

This example is illustrative and may differ from the existing repository workflows.

```yaml
name: Python CI

on:
  push:
    branches:
      - main

  pull_request:
    branches:
      - main

  workflow_dispatch:

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest

    timeout-minutes: 10

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Setup Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'

      - name: Verify Python Version
        run: python --version

      - name: Execute Python Application
        run: python app.py

      - name: Validate Addition Function
        run: |
          python -c "from app import add; assert add(10, 20) == 30"

      - name: Workflow Completion
        run: echo "Python CI completed successfully!"
```

---

## 🔍 Workflow Execution Explained

| Step | Description |
|------|-------------|
| Checkout Repository | Downloads repository source code into the runner |
| Setup Python | Configures the required Python version |
| Verify Python Version | Validates the Python environment |
| Execute Application | Runs the Python application |
| Validate Function | Verifies application functionality |
| Workflow Completion | Displays successful execution message |

---

## 🖥️ GitHub Actions Runners

A runner is a machine responsible for executing GitHub Actions jobs.

### GitHub-Hosted Runners

GitHub manages the runner infrastructure.

```yaml
runs-on: ubuntu-latest
```

Common runner environments:

- Ubuntu
- Windows
- macOS

### Self-Hosted Runners

Self-hosted runners are managed by the organization or developer.

```yaml
runs-on: self-hosted
```

Self-hosted runners provide greater control over infrastructure, networking, installed software, and execution environments.

---

## 🔐 GitHub Actions Secrets

Secrets are used to securely manage sensitive information such as:

- API tokens
- Cloud credentials
- Docker registry credentials
- SSH private keys
- Application credentials

### Configure Repository Secrets

Navigate to:

```text
GitHub Repository
    → Settings
    → Secrets and variables
    → Actions
    → New repository secret
```

### Access Secrets in a Workflow

```yaml
env:
  API_TOKEN: ${{ secrets.API_TOKEN }}
```

Never hardcode credentials or print secret values in workflow logs.

---

## 📊 Execute and Monitor Workflows

1. Open the GitHub repository.
2. Navigate to the **Actions** tab.
3. Select the required workflow.
4. Trigger the workflow using a configured event.
5. Open the workflow execution.
6. Select the required job.
7. Expand individual steps to inspect logs.
8. Verify the final execution status.

For workflows supporting `workflow_dispatch`, use the **Run workflow** button.

[View GitHub Actions Runs](https://github.com/Nayakharikrishna/github-actions/actions)

---

## 🔧 Troubleshooting Guide

| Issue | Possible Cause | Resolution |
|-------|----------------|------------|
| Workflow not triggered | Incorrect event or branch filter | Verify workflow triggers and branch configuration |
| YAML syntax error | Incorrect indentation | Validate YAML syntax and indentation |
| Python command failed | Incorrect Python environment | Verify Python setup and application logs |
| File not found | Incorrect working directory | Verify checkout step and file paths |
| Permission denied | Insufficient token permissions | Review workflow and repository permissions |
| Secret unavailable | Incorrect secret name or scope | Verify repository secrets and event restrictions |
| Job remains queued | Runner unavailable | Check runner availability and usage limits |
| Validation failed | Application logic error | Review assertions and application output |
| Workflow timeout | Long-running or blocked process | Review execution logs and timeout configuration |

---

## 🛡️ Security and Production Best Practices

- Store sensitive credentials in GitHub Actions secrets.
- Follow the principle of least privilege.
- Configure explicit `GITHUB_TOKEN` permissions.
- Pin third-party actions to reviewed full commit SHAs in production.
- Use OpenID Connect (OIDC) for cloud authentication.
- Avoid storing long-lived cloud access keys.
- Configure branch protection rules.
- Enable mandatory CI checks before merging.
- Configure environment approvals for production deployments.
- Use workflow timeouts and concurrency controls.
- Avoid executing untrusted code with privileged credentials.
- Regularly review workflow dependencies and security updates.

---

## 📈 CI/CD Production Workflow

The following architecture represents a potential production CI/CD pipeline and is not a claim that all stages are implemented in this repository.

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[GitHub Actions]
    C --> D[Code Checkout]
    D --> E[Build and Unit Tests]
    E --> F[Code Quality Analysis]
    F --> G[Security Scanning]
    G --> H[Docker Image Build]
    H --> I[Container Registry]
    I --> J[Staging Deployment]
    J --> K[Approval]
    K --> L[Production Deployment]
    L --> M[Monitoring and Logging]
```

---

## 📚 Learning Outcomes

This project provides a foundation for understanding:

- GitHub Actions workflow architecture.
- Event-driven automation.
- YAML-based pipeline configuration.
- Continuous Integration fundamentals.
- Python application automation.
- Workflow execution and monitoring.
- GitHub-hosted and self-hosted runners.
- Secrets management.
- CI/CD troubleshooting.
- Production security practices.

## 👨‍💻 Author

**Harikrishna**

