[![AWS Security](https://img.shields.io/badge/AWS-Security%20Specialty-orange.svg)](https://aws.amazon.com/certification/certified-security-specialty/)
[![Terraform](https://img.shields.io/badge/IaC-Terraform-blue.svg)](https://www.terraform.io/)
[![Python](https://img.shields.io/badge/Serverless-Python%203.11-green.svg)](https://www.python.org/)

## Overview

This project packages a Python application on top of the slim Python 3.12 container image and validates every build automatically using GitHub Actions and Trivy before advancing toward deployment. Instead of treating container security and release readiness as an afterthought, the pipeline enforces vulnerability checks directly during image creation.

## Problem Solved

Containerized Python applications often inherit vulnerabilities from underlying operating system packages, even when application code and Python dependencies are clean. Left unchecked, unpatched system libraries can introduce several critical operational issues:

* **Silent runtime risk:** Known high and critical severity flaws inside base operating system packages, such as OpenSSL, libc, or compression libraries, can ship inside production images if base layers are not kept current.
* **Unpredictable builds and environment drift:** Inconsistently patched container builds can behave differently across local developer machines and automated build runners.
* **Late stage security bottlenecks:** Discovering severe image vulnerabilities after deployment, or relying on manual checks, slows down releases and creates unnecessary rework for engineering and security teams.

This architecture addresses those gaps by pairing a lean container build with automated Trivy scanning in GitHub Actions that blocks high and critical severity known issues early.

## Why This Solution Excels in Security, Governance, and Compliance

### Security
* **Smaller attack surface:** Starting from the slim Python 3.12 base image and removing package manager caches keeps unnecessary operating system utilities and packages out of the runtime environment.
* **Shift left vulnerability gating:** Running Trivy inside the GitHub Actions build pipeline catches known high and critical vulnerabilities before images can progress to deployment stages.
* **Controlled patching:** Upgrading operating system packages during the image build ensures fixed upstream security patches are applied systematically rather than patched manually on live hosts.

### Governance
* **Repeatable and auditable builds:** Building and scanning through version controlled GitHub Actions workflows gives teams a clear, reproducible record of what was built, scanned, and approved at every commit.
* **Explicit policy enforcement:** Rather than silently ignoring scan failures, security gates stay visible in code and workflow logs, ensuring that unresolved findings block progression unless explicitly reviewed.
* **Incremental continuous delivery readiness:** Separating build and security verification from downstream deployment steps establishes clean quality gates as new delivery stages are added.

### Compliance
* **Verifiable scan evidence:** Automated workflow runs produce consistent scan reports tied directly to specific commits, supporting auditability and release sign off requirements.
* **Standardized baseline hygiene:** Enforcing patched package baselines and minimizing extraneous software helps align container builds with internal security policies and industry compliance standards.

## Local Development and Workflow Notes

* **Building an image locally:** Run `docker build` with a tag flag, such as `docker build` followed by a repository name and version tag, so local builds are easy to run and reference.
* **Stopping local containers:** Bring down Compose stacks first with `docker compose down`, stop any remaining running containers next, and stop the local Docker engine last if needed.
* **Continuous integration and delivery:** GitHub Actions executes image builds and Trivy security checks on commits, establishing a verified baseline before adding automated deployment steps.