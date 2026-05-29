# Azure ARM Complete Environment Setup

repo overview

## Directory Structure
- `arm-templates/`: Root IaC folder containing main template, environments parameter files, shared services, deployment scripts, docs, and unit testing suites.
- `.github/workflows/`: CI/CD automation deployment workflows.
- `docs/`: In-depth runbooks, parameters, and architecture references.

## Getting Started
1. Run `./arm-templates/scripts/deploy.ps1` or `./arm-templates/scripts/deploy.sh` to trigger local validations and deployment.
2. Setup deployment credentials in GitHub repository secrets for CI/CD actions.
