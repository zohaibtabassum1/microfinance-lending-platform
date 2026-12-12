# Microfinance Lending Platform

A beginner-friendly, fictional microfinance lending platform built with Python and Flask. This project demonstrates basic borrower management, login functionality, loan applications, and application security testing.

**Note:** This is an educational demonstration project. It is not intended for real financial transactions or production use.

## Features

- Login page with password hashing.
- Borrower profile displaying sample borrower records.
- Loan application form with server-side validation.
- CSRF protection using Flask-WTF.
- Sample borrower data generated and stored in JSON.
- Security scanning using Semgrep and pip-audit.

## Technologies Used

- Python
- Flask
- HTML
- JSON
- Werkzeug
- Flask-WTF
- python-dotenv
- Semgrep
- pip-audit

## Project Setup

### 1. Clone the repository

```powershell
git clone https://github.com/zohaibtabassum1/microfinance-lending-platform.git
cd microfinance-lending-platform
```

### 2. Create a virtual environment

```powershell
python -m venv .venv
```

### 3. Activate the virtual environment

```powershell
.\.venv\Scripts\Activate.ps1
```

### 4. Install dependencies

```powershell
python -m pip install -r requirements.txt
```

### 5. Configure environment variables

**Important: This step is mandatory.** The application requires a `.env` file before it can run. It contains the demo login password and Flask secret key.

Create a file named `.env` in the project root directory.

Add the following:

```env
DEMO_PASSWORD=your_own_demo_password
SECRET_KEY=your_generated_secret_key
```

Generate a secure secret key by running this command in your activated `.venv` PowerShell terminal:

```powershell
python -c "import secrets; print(secrets.token_hex(32))"
```

Copy the generated key into the `SECRET_KEY` variable in your `.env` file.

Choose your own demo password and set it as `DEMO_PASSWORD`.

**What happens if you skip this step?**

The application will not start. It will display an error if `DEMO_PASSWORD` or `SECRET_KEY` is missing. The secret key is required for Flask-WTF CSRF protection to validate form submissions correctly.

**Security note:** The `.env` file contains private configuration values. Never upload it to GitHub or share its contents. It is excluded through `.gitignore`.

### 6. Generate sample borrower data

```powershell
python generate_data.py
```

This creates the sample borrower data file used by the application.

### 7. Run the application

```powershell
python app.py
```

Open your browser and visit:

http://127.0.0.1:5000/

## Demo Login

Use the following email address:

`test@example.com`

The demo password is the value you configured as `DEMO_PASSWORD` in your local `.env` file.

### Demo Authentication Limitations

This project uses a single demo account stored in application memory. Its password hash is generated at application startup using Werkzeug's password hashing functions and the `DEMO_PASSWORD` environment variable.

No user records or password hashes are stored permanently in a database or file. This is a simplified authentication implementation for educational demonstration purposes, not a production-ready user management system.


## Security Testing

The project includes automated security scanning through GitHub Actions.

### 1. GitHub Actions Security Pipeline

The workflow is located at:

`.github/workflows/security.yml`

It runs automatically on every push and can also be triggered manually through GitHub Actions.

The pipeline includes two security checks:

**Semgrep - Static Application Security Testing (SAST)**

- Scans Python source code for security issues.
- Uses the `p/python` ruleset.
- Fails the workflow when ERROR-severity findings are detected.

**Gitleaks - Secret Scanning**

- Checks Git history for exposed secrets and hardcoded credentials.
- Uses the project's custom configuration in `.gitleaks.toml`.
- Fails the workflow when secrets are detected.

### 2. Dependency Vulnerability Scanning

The project also uses pip-audit to check installed dependencies for known vulnerabilities.

Run:

```powershell
pip-audit -r requirements.txt
```

### 3. Security Scan Results

Refer to `ci_results.md` for documented examples of:

- A successful security scan on the clean main branch.
- A failed security scan after deliberately introducing fake credentials.
- Gitleaks findings and custom detection rules.

Refer to `baseline_scan.md` for the earlier security scan results and manual security verification.

### 4. Threat Modelling (STRIDE)

The project includes a threat model documented in `threat_model.md`.

The threat model uses the STRIDE security framework to identify potential threats across four platform components:

- **Authentication:** Protecting user identities and preventing unauthorised account access.
- **Borrower Profile:** Protecting borrowers' personal and financial information.
- **Loan Application:** Preventing unauthorised access, changes, and loan approvals.
- **Payment Processing:** Protecting payment records, transaction amounts, and payment status.

For each component, the document identifies potential threats, explains their impact, and recommends appropriate security mitigations.

It also prioritises the five most significant risks based on their potential impact on borrowers and the lending organisation.

**Scope note:** The threat model considers the platform's planned functionality as well as its current implementation. Individual borrower accounts and payment processing are planned features and are not currently implemented.

### 5. Security Review Checklist

The project includes a developer security review checklist documented in `security_checklist.md`.

The checklist contains 25 yes/no questions based on the five highest-priority risks identified in `threat_model.md` and the OWASP Top 10:2025.

It covers the following areas:

- **Authentication Security:** Protecting accounts against password attacks and unauthorised access.
- **Access Control Security:** Preventing users from accessing borrower records or performing actions without permission.
- **Payment Security and Data Integrity:** Preventing fake payment confirmations and unauthorised payment changes.
- **Input Handling Security:** Preventing injection attacks and unsafe user input.
- **Secrets Management:** Protecting passwords, API keys, and application credentials.

Developers should use this checklist when reviewing Pull Requests (PRs). Each check should be evaluated against the changed code and relevant configuration. Any missing protection should be investigated and addressed before approval.

**Scope note:** Some checklist items cover planned functionality, including individual borrower accounts and payment processing. These checks should be applied when those features are introduced or modified.

## Security Notes

- Passwords are hashed using Werkzeug.
- CSRF protection is implemented using Flask-WTF.
- Environment variables are loaded using python-dotenv.
- `.env` and virtual environment folders are excluded through `.gitignore`.
- Sample borrower records are fictional.
- This application is intended for educational purposes and is not production-ready.

## Project Purpose

This project was developed as part of a cybersecurity internship task to practise Flask development, basic application security, dependency auditing, and security documentation.