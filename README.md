# Hari Rama Chandran A

**Cybersecurity Portfolio · Security Operations · AWS IAM · DevSecOps**

Karur, Tamil Nadu, India · Open to relocation

[LinkedIn](https://www.linkedin.com/in/hari-rama-chandran-a-b3b1b3240/) · [GitHub](https://github.com/lonewolf273)

## About Me

I’m a 2025 B.Tech Computer Science and Business Systems graduate from K.S. Rangasamy College of Technology. My projects focus on three practical areas: investigating security alerts, troubleshooting AWS permissions, and adding security checks and monitoring to an application.

I use Python for log analysis and automation, AWS IAM and CloudTrail for access investigations, and GitHub Actions for testing and security checks. I’m looking for entry-level roles in cybersecurity, security operations, cloud operations, or IT infrastructure.

## Featured Projects

### 1. AI SOC Assistant

**Problem.** During alert triage, it takes time to piece together related events from raw logs and decide what to investigate first.

**What I built.** An offline-first Python lab that parses sample SSH and web logs, detects activity with rules, correlates events, assigns severity, and maps findings to MITRE ATT&CK. It offers a CLI and a Streamlit dashboard. Ollama can generate a local summary, and AbuseIPDB provides optional online IP reputation enrichment.

**What the demo shows.** The SSH scenario groups repeated failed logins by source IP and flags a subsequent successful login for analyst review.

**Tools.** Python, Streamlit, MITRE ATT&CK, Ollama, AbuseIPDB

[View the repository](https://github.com/lonewolf273/ai-soc-assistant)

### 2. AWS IAM Security Lab

**Problem.** An AWS IAM role received `AccessDenied` when listing its own inline policies. The role needed that permission scoped to itself.

**What I investigated.** I used CloudTrail to trace the denied request, added `iam:ListRolePolicies` for the specific role, and verified through the AWS CLI that the command succeeded. A separate check confirmed that the role was still denied permission to list IAM users.

**What the demo shows.** A Python scanner flagged **3 of 4 synthetic CloudTrail events**: access key creation, attachment of the `AdministratorAccess` policy, and a role trust policy update. The repository also documents the separate investigation using real AWS events.

**Tools.** AWS IAM, AWS CloudTrail, AWS CLI, Python, pytest

[View the repository](https://github.com/lonewolf273/aws-iam-security-lab) · [Read the IAM investigation](https://github.com/lonewolf273/aws-iam-security-lab/blob/master/docs/iam-access-denied-investigation.md)

### 3. SecureOps Release Lab

**Problem.** Application teams need a way to catch security findings during CI and record incidents surfaced by application monitoring.

**What I built.** A FastAPI lab with GitHub Actions running `pytest` and Bandit. I also added a monitoring runner and incident handling to record findings from the lab.

**What the demo shows.** A deliberately insecure subprocess example triggered Bandit and failed the CI gate. After I fixed the example, CI passed. The repository also includes tests for monitoring, incident handling, and security report parsing.

**Tools.** FastAPI, Python, pytest, Bandit, GitHub Actions

[View the repository](https://github.com/lonewolf273/secureops-release-lab) · [View a passing CI run](https://github.com/lonewolf273/secureops-release-lab/actions/runs/48602199254)

## Additional Work

- [Cybersecurity Practical Labs](https://github.com/lonewolf273/cybersecurity-practical-labs) — A collection of security exercises and investigation notes.
- [Security Analysis Tool – Web](https://github.com/lonewolf273/security-analysis-tool-web) — A Flask project that combines Nmap scan results, AbuseIPDB reputation lookups, and report generation.

## Education & Credentials

- **B.Tech in Computer Science and Business Systems** — K.S. Rangasamy College of Technology, 2025
- **Google Cybersecurity Professional Certificate** — 2024
- **Research publication** — Co-author of [Predictive Health Analysis Using ML for Proactive Risk Detection](https://ieeexplore.ieee.org/document/10893905), ICMSCI 2025

## Contact

I’m open to entry-level opportunities and willing to relocate. The best way to reach me is on [LinkedIn](https://www.linkedin.com/in/hari-rama-chandran-a-b3b1b3240/).
