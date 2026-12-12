
# Security Review Checklist — Microfinance Lending Platform

## 1. Purpose

This checklist helps developers identify common security weaknesses when reviewing code before accepting changes into the project.

It should be used during every Pull Request (PR) review.

Each question must be answered with Yes or No. If the answer is No, the reviewer should investigate the issue and request an appropriate fix before approving the code.

## 2. Scope

This checklist is based on the five highest-priority risks identified in `threat_model.md` and the OWASP Top 10:2025.

It covers authentication, access control, payment security, input handling, and secrets management.

**Important:** The platform currently has limited demonstration functionality. Some checks cover planned features, including individual borrower accounts and payment processing. These checks should be applied when those features are implemented or modified.

## 3. Authentication Security

**OWASP Categories: A07 — Authentication Failures; A09 — Security Logging & Alerting Failures**

These checks help prevent attackers from accessing borrower accounts using stolen or guessed passwords.

### Checklist

- [ ] **1. Does the login system limit repeated unsuccessful login attempts?**

  Why it matters: This makes automated password guessing and credential stuffing harder.

- [ ] **2. If the application supports privileged accounts, does it require multi-factor authentication (MFA) before granting access to those accounts?**

  Why it matters: An additional verification step makes it harder for attackers to access sensitive accounts using stolen passwords alone.

- [ ] **3. Does the application log failed login attempts and generate alerts for suspicious login activity without recording passwords or authentication tokens?**

  Why it matters: This helps the team detect possible account attacks while preventing sensitive login information from being exposed in logs.

- [ ] **4. Are passwords stored using a secure password-hashing method rather than plain text?**

  Why it matters: If the password database is exposed, secure password hashing makes it harder for attackers to recover the original passwords.

- [ ] **5. Does the password-reset process use secure, unpredictable, single-use and expiring tokens?**

  Why it matters: This prevents attackers from using guessed, stolen or previously used reset links to take over accounts.

## 4. Access Control Security

**OWASP Category: A01 — Broken Access Control**

These checks help prevent users from accessing information or performing actions they are not authorised to use.

### Checklist

- [ ] **6. Does every route or API endpoint that retrieves borrower records check whether the logged-in user has permission to access them?**

  Why it matters: This prevents unauthorised users from accessing private borrower information through direct requests.

- [ ] **7. Does the loan approval or rejection functionality verify on the server that the logged-in user has the required role or permission?**

  Why it matters: This prevents borrowers or other unauthorised users from approving or rejecting loan applications.

- [ ] **8. Does the application verify that a user is authorised to access the specific borrower or loan record requested, rather than trusting an ID supplied in the URL or request?**

  Why it matters: This prevents users from changing an ID to access another borrower's information.

- [ ] **9. Are access permissions enforced on the server rather than relying only on hidden buttons or disabled options in the user interface?**

  Why it matters: Users can sometimes bypass the interface and send requests directly to the server.

- [ ] **10. Does the server reject requests to perform sensitive actions when the logged-in user does not have the required permission?**

  Why it matters: This prevents unauthorised users from changing borrower records or performing restricted loan-related actions.

## 5. Payment Security and Data Integrity

**OWASP Category: A08 — Software or Data Integrity Failures**

These checks help prevent fake payment confirmations and unauthorised changes to payment information.

### Checklist

- [ ] **11. Does the server verify payment confirmation with the trusted payment provider before marking a payment as successful?**

  Why it matters: This prevents users from pretending that a payment was successful by changing information in their browser.

- [ ] **12. Does the server calculate or verify the payment amount using trusted server-side loan records instead of blindly accepting an amount sent by the browser?**

  Why it matters: This prevents users from changing the amount they are supposed to pay.

- [ ] **13. Does the application verify that a payment belongs to the correct borrower and loan before updating its payment status?**

  Why it matters: This prevents a payment from being incorrectly applied to another borrower's loan.

- [ ] **14. Does the application verify the payment provider's notification signature or authenticate the notification through the provider's API before processing it?**

  Why it matters: This helps prevent attackers from sending fake payment notifications to the application.

- [ ] **15. Does the payment processing logic use a unique transaction ID or an idempotency check to prevent the same transaction from being processed more than once?**

  Why it matters: This prevents duplicate payment records or accidentally applying the same payment multiple times.

## 6. Input Handling Security

**OWASP Categories: A05 — Injection; A10 — Mishandling of Exceptional Conditions (particularly Question 20)**

These checks help prevent attackers from exploiting information entered by users or learning sensitive details from application errors.

### Checklist

- [ ] **16. Does the server validate user input for the expected type, format, length, and allowed range before processing it?**

  Why it matters: This prevents unexpected or invalid information from being accepted by the application.

- [ ] **17. Are database queries written using parameterised queries instead of directly joining user input into SQL commands?**

  Why it matters: This helps prevent SQL injection, where attackers try to manipulate database commands through input fields.

- [ ] **18. Does the application use appropriate output encoding when displaying user-supplied text on web pages?**

  Why it matters: This helps prevent Cross-Site Scripting (XSS), where attackers try to inject harmful scripts into pages viewed by other users.

- [ ] **19. If a code change introduces or modifies file uploads, does it restrict allowed file types and file sizes and validate the actual file content?**

  Why it matters: This helps prevent users from uploading dangerous or unexpected files by disguising them with misleading filenames.

- [ ] **20. Do error messages shown to users avoid exposing database details, internal file paths, stack traces, or sensitive information?**

  Why it matters: Detailed technical errors can reveal information that attackers could use to find weaknesses in the application.

## 7. Secrets Management

**OWASP Categories: A02 — Security Misconfiguration; A04 — Cryptographic Failures**

These checks help prevent sensitive credentials and private application keys from being exposed or misused.

### Checklist

- [ ] **21. Are passwords, API keys, database credentials, and application secret keys kept out of the source code?**

  Why it matters: Hardcoded secrets can become exposed when source code is shared or uploaded to GitHub.

- [ ] **22. Are sensitive configuration values stored outside the source code, using environment variables or an approved secrets manager?**

  Why it matters: This keeps private credentials separate from the application's source code.

- [ ] **23. Is the `.env` file excluded from Git using `.gitignore`?**

  Why it matters: This helps prevent local environment files containing secrets from being accidentally committed to the repository.

- [ ] **24. Are secrets kept out of application logs, error messages, and API responses?**

  Why it matters: Exposing credentials in logs or responses could allow unauthorised people to access protected services.

- [ ] **25. Does the production configuration reject missing, default, or known weak secret values instead of silently using them?**

  Why it matters: This prevents the application from running with predictable secrets that attackers could exploit.
