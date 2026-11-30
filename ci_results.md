# CI Security Scan Results

## 1. Overview

This document records the results of the automated security scanning pipeline implemented for the Microfinance Lending Platform.

The pipeline uses:
- **GitHub Actions:** Automates security checks on every push and supports manual execution.
- **Semgrep:** Performs Static Application Security Testing (SAST) on Python code.
- **Gitleaks:** Detects exposed secrets and hardcoded credentials in Git history.
- **Custom Gitleaks Configuration:** Adds a rule to detect hardcoded password assignments.

## 2. Successful Scan – Clean Repository

**Workflow:** Security Scan  
**Branch:** `main`  
**Run:** Successful workflow execution
**Commit:** `b1faaad`  
**Result:** Passed

Both security scanning jobs completed successfully:
- Semgrep SAST – Passed
- Gitleaks Secret Scan – Passed

This confirmed that the final main branch passed the configured security checks.

## 3. Failed Scan – Deliberately Introduced Test Secrets

**Workflow:** Security Scan  
**Branch:** `task2-secret-test`  
**Run:** Failed workflow execution
**Result:** Failed as expected

For testing purposes, deliberately fake credentials were introduced in `secret_test.py`.

Gitleaks detected three findings:

| Finding | Detection Rule |
|---|---|
| Hardcoded database password | `generic-hardcoded-password` |
| Fake GitHub token | `generic-api-key` |
| Fake GitHub token | `github-pat` |

The scan examined 15 commits and reported:

```text

event type: workflow_dispatch
gitleaks version: 8.24.3
DBG using gitleaks config from GITLEAKS_CONFIG env var: .gitleaks.toml
DBG executing: /usr/bin/git -C . log -p -U0 --full-history --all

Finding: [redacted database password finding]
RuleID: generic-hardcoded-password
File: secret_test.py
Line: 1

Finding: GITHUB_TOKEN = "REDACTED"
RuleID: generic-api-key
File: secret_test.py
Line: 1

Finding: GITHUB_TOKEN = "REDACTED1234"
RuleID: github-pat
File: secret_test.py
Line: 1

15 commits scanned.
leaks found: 3
Warning: 🛑 Leaks detected, see job summary for details.

```

The Gitleaks job failed in GitHub Actions after detecting the three findings. This confirms that the configured secret-scanning check reports failure when exposed secrets are detected.

## 4. Custom Detection Rule

A custom Gitleaks configuration was added in `.gitleaks.toml`.

The custom rule detects hardcoded password assignments, including variables containing `password`, `passwd`, or `pwd`.

The GitHub Actions workflow loads this configuration using the `GITLEAKS_CONFIG` environment variable.

## 5. Conclusion

The security pipeline was tested with both clean and deliberately vulnerable code.

- The clean `main` branch passed the security checks.
- The test branch produced a failed scan when fake credentials were detected.
- Semgrep and Gitleaks were integrated into GitHub Actions.
- A custom Gitleaks rule was added for hardcoded password detection.

These results demonstrate that the automated security pipeline can identify configured security issues and prevent detected secrets from passing the security check.