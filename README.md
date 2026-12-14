GitHub Actions – CI/CD Automation Practice



Overview
A hands-on DevOps learning repository for exploring GitHub Actions and workflow automation using a simple Python application. The project provides a foundation for continuous integration (CI), automated validation and reusable CI/CD practices.
Repository structure
github-actions/
├── .github/
│   └── workflows/    # GitHub Actions workflow definitions
├── app.py            # Sample Python application
└── README.md         # Project documentation
Technologies
- GitHub Actions: Workflow orchestration and automation.
- Python 3: Sample application for execution and validation.
- YAML: Declarative workflow configuration.
- Git and GitHub: Version control and collaboration.
GitHub Actions concepts
Concept	Description
Workflow	Automated process defined in a YAML file under .github/workflows/.
Event	Trigger such as push, pull_request, schedule or workflow_dispatch.
Job	Group of steps executed on a runner.
Step	Individual command or action within a job.
Action	Reusable automation component referenced using uses.
Runner	Machine that executes a job; hosted or self-hosted.
Context	Workflow metadata such as github, env and secrets.
Artifact	File retained from a workflow run.
Cache	Reused files that can reduce repeated dependency downloads.
Matrix	Strategy for running jobs across multiple configurations.


CI workflow architecture
The following diagram illustrates a typical CI execution flow.
```mermaid
flowchart LR
    A[Developer] --> B[GitHub repository]
    B --> C[Workflow trigger]
    C --> D[GitHub Actions runner]
    D --> E[Checkout source]
    E --> F[Set up Python]
    F --> G[Execute and validate app]
    G --> H[Workflow status and logs]
```
Getting started
Prerequisites
- Git
- Python 3
- GitHub account for running workflows in a fork or repository you can access
Clone and run locally
git clone https://github.com/Nayakharikrishna/github-actions.git
cd github-actions
python3 app.py
Expected output:
Hello Harikrishna! Welcome to GitHub Actions.
Addition result: 30
Application executed successfully!
The application contains greet(name) and add(a, b) functions and requires no third-party Python dependencies.
Workflow definitions
Explore the [workflow directory](.github/workflows/) for the repository's YAML configurations. Each workflow defines its own triggers, jobs, runners and execution steps.
Example CI workflow
The following is an illustrative workflow that can be added as .github/workflows/python-ci.yml if an equivalent workflow does not already exist. It is not a claim about the existing workflow configuration.
name: Python CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - name: Run application
        run: python app.py
      - name: Validate functions
        run: |
          python -c "from app import add, greet; assert add(10, 20) == 30; assert greet('Harikrishna') == 'Hello Harikrishna! Welcome to GitHub Actions.'"
Execute and monitor workflows
1. Open the repository on GitHub and select the Actions tab.
2. Select a workflow to inspect its previous runs.
3. Trigger it using an event configured in its YAML file. For workflows supporting workflow_dispatch, select Run workflow if you have permission.
4. Open the run, select a job and expand its steps to inspect logs.
5. Confirm the final status and investigate any failed steps.
View GitHub Actions runs
Troubleshooting
Issue	Checks and resolution
Workflow not triggered	Check YAML location, event configuration, branch filters and Actions settings.
YAML syntax error	Validate indentation, keys and expressions.
Python command fails	Check Python setup, working directory and application logs.
Permission denied	Review token permissions, repository settings and required access.
Secret unavailable	Verify the secret name, scope and event restrictions without printing its value.
Job remains queued	Check runner availability, labels and usage limits.


Security and production best practices
- Store credentials in GitHub Actions secrets rather than source code.
- Apply least-privilege GITHUB_TOKEN permissions.
- Pin third-party actions to reviewed full commit SHAs for production use.
- Use OIDC for short-lived cloud credentials where supported.
- Configure branch protection and required CI checks.
- Use environment approvals for sensitive deployments.
- Avoid executing untrusted pull request code with privileged credentials.
- Configure timeouts and concurrency controls where appropriate.
Learning outcomes and roadmap
This repository is a foundation for practicing event-driven automation, YAML configuration, Python execution and CI troubleshooting. Further extensions could include automated unit tests, linting, matrix builds, artifacts, caching, reusable workflows, Docker image builds and cloud deployment. These are suggested enhancements, not confirmed existing features.
References
- GitHub Actions documentation
- Workflow syntax
- Python documentation
Author
Harikrishna
