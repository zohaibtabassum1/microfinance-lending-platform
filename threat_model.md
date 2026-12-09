# Threat Model — Microfinance Lending Platform

## 1. Scope and Current Implementation

This threat model describes the security risks and protections needed for the planned microfinance lending platform, not only the features currently implemented in the application.

The current application has only one demo login. It does not support separate borrower accounts, and it does not have payment processing functionality.

The threat model will therefore assess borrower accounts and payment processing as planned platform features, even though they are not currently implemented.

## 2. Component Definitions

### 2.1 Authentication

Authentication is the part of the platform that checks whether a person trying to sign in is really the person they claim to be.

A user provides login details, such as an email address and password. The platform checks these details before allowing access to the account.

The current application has only one demo login and does not support separate borrower accounts. The planned platform will need individual borrower accounts so that each borrower can securely sign in to their own account.

### 2.2 Borrower Profile

The Borrower Profile stores information about each person who uses the lending platform to apply for a loan.

It may contain personal details such as the borrower's name, email address, phone number and home address. It may also contain financial and employment information, such as monthly income and occupation.

The platform must ensure that borrowers can only access their own profile. Only authorised staff should be able to access borrower information when their work requires it.

The current application contains sample borrower records, but it does not yet provide individual borrower accounts. This component describes the functionality required in the planned platform.


### 2.3 Loan Application

The Loan Application component allows borrowers to request loans through the platform.

A borrower provides information such as the requested loan amount, the purpose of the loan and other required details. The platform checks the submitted information and records the application.

Each application has a status, such as pending, approved or rejected. Authorised staff can review applications and make decisions according to their permissions.

The platform must ensure that borrowers can only submit and view their own applications. Borrowers must not be able to change application decisions or modify information without permission.

This component describes the functionality required in the planned lending platform.

### 2.4 Payment Processing

The Payment Processing component handles the recording and verification of loan repayments made by borrowers.

It keeps records of payment amounts, payment dates, payment methods and payment statuses. It also updates the outstanding loan balance when a payment is confirmed.

The platform must ensure that payment records are accurate and cannot be changed by unauthorised users.

The current application does not have payment processing functionality. This component describes the functionality and security requirements needed in the planned lending platform.

## 3. Threat Analysis

### 3.1 Authentication

#### Threat 1: Stolen Login Credentials (Credential Stuffing)

**STRIDE Category:** Spoofing

**Attacker:** A person who obtains stolen email addresses and passwords from another website and tries to use them to access borrower accounts on this platform.

**Impact:** The attacker may gain access to a borrower's account, view private information, or perform actions without the borrower's permission. The genuine borrower may lose access to their account or suffer financial harm.

**Mitigations:**
- Require multi-factor authentication (MFA), such as a password and a one-time verification code.
- Limit repeated login attempts to slow down automated attacks.
- Detect suspicious login attempts from unusual devices or locations.
- Check passwords against known compromised-password lists where appropriate.
- Notify borrowers about suspicious account activity.

#### Threat 2: Brute Force Password Attack

**STRIDE Category:** Spoofing

**Attacker:** A person who repeatedly tries different password combinations to gain access to a borrower's account.

**Impact:** If the attacker guesses the correct password, they may access the borrower's account, view private information, or perform actions without permission.

**Mitigations:**
- Limit repeated login attempts.
- Introduce increasing delays after unsuccessful login attempts.
- Require strong passwords.
- Offer multi-factor authentication (MFA).
- Monitor repeated failed login attempts and identify suspicious activity.

#### Threat 3: Weak Passwords

**STRIDE Category:** Spoofing

**Attacker:** A person who attempts to access borrower accounts by guessing weak or commonly used passwords.

**Impact:** An attacker may successfully access a borrower's account, view private information, or perform unauthorised actions.

**Mitigations:**
- Require borrowers to create sufficiently long passwords.
- Block commonly used and known-compromised passwords.
- Encourage borrowers to use unique passwords.
- Store passwords securely using an appropriate password-hashing method.
- Offer multi-factor authentication (MFA).

#### Threat 4: Session Hijacking

**STRIDE Category:** Spoofing

**Attacker:** A person who obtains a borrower's active session token or session cookie and uses it to access their account.

**Impact:** The attacker may access the borrower's account without knowing their password or completing the normal login process. They may view private information or perform unauthorised actions.

**Mitigations:**
- Generate strong, unpredictable session identifiers.
- Store session cookies using secure settings, including HttpOnly, Secure and appropriate SameSite attributes.
- Use HTTPS to protect communication between the browser and server.
- Regenerate session identifiers after successful login.
- Set appropriate session expiration times.
- Invalidate sessions when users log out or change their passwords.
- Allow borrowers to terminate suspicious active sessions.

#### Threat 5: Insecure Password Storage

**STRIDE Category:** Information Disclosure

**Attacker:** An attacker who gains unauthorised access to the platform's password database.

**Threat:** The platform stores passwords in plain text or uses a weak password-hashing method, making passwords easier to recover if the password database is exposed.

**Impact:** The attacker could read borrowers' passwords, access their accounts and potentially use the same passwords on other websites.

**Mitigations:**
 - Never store passwords in plain text.
 - Use a secure password-hashing algorithm such as Argon2id or bcrypt.
 - Use a unique salt for each password.
 - Restrict access to the password database.
 - Use multi-factor authentication (MFA) as an additional security layer.

#### Threat 6: Phishing and Social Engineering

**STRIDE Category:** Spoofing

**Attacker:** A person who pretends to represent the lending platform through fake emails, messages, phone calls or websites.

**Threat:** The attacker tricks borrowers into revealing their login credentials or one-time passwords.

**Impact:** The attacker may gain access to borrowers' accounts, view private information and perform unauthorised actions.

**Mitigations:**
 - Educate borrowers never to share their passwords or one-time passwords.
 - Use multi-factor authentication, preferably phishing-resistant methods such as passkeys.
 - Use an official and consistent website address.
 - Notify borrowers about suspicious account activity.
 - Provide a secure password-reset process.

#### Threat 7: Account Lockout Abuse

**STRIDE Category:** Denial of Service

**Attacker:** A person who deliberately submits incorrect passwords for another borrower's account.

**Threat:** The attacker repeatedly attempts to log in using incorrect passwords, causing the platform to temporarily lock the genuine borrower's account.

**Impact:** The legitimate borrower may be unable to access their account or use important lending services when needed.

**Mitigations:**
 - Apply carefully designed limits to repeated login attempts.
 - Avoid excessively long account lockout periods.
 - Monitor repeated failed login attempts.
 - Use CAPTCHA when suspicious login activity is detected.
 - Provide a secure account-recovery process.
 - Apply rate limits based on both account and source IP address.

#### Threat 8: Weak or Unprotected Password Reset

**STRIDE Category:** Spoofing

**Attacker:** A person who obtains a borrower's password-reset link.

**Threat:** The platform uses password-reset links that do not expire, can be reused or contain predictable security tokens.

**Impact:** The attacker may reset the borrower's password, take control of the account and access private information.

**Mitigations:**
 - Generate secure, unpredictable password-reset tokens.
 - Make reset links expire after a short period.
 - Allow each reset link to be used only once.
 - Invalidate the reset token immediately after a successful password change.
 - Invalidate older reset links when a new reset request is made.
 - Send reset links only to the borrower's registered email address.  

### Authentication Threat Summary

| Threat | STRIDE Category | Attacker | Potential Impact | Main Mitigations |
|---|---|---|---|---|
| Stolen Login Credentials (Credential Stuffing) | Spoofing | Attacker using leaked login details | Gains access to a borrower's account and private information | MFA, login throttling, suspicious-login detection |
| Brute Force Password Attack | Spoofing | Attacker repeatedly guessing passwords | Takes control of an account | Login throttling, strong passwords, MFA |
| Weak Passwords | Spoofing | Attacker guessing easily predictable passwords | Unauthorised account access | Password strength rules, MFA, secure password storage |
| Session Hijacking | Spoofing | Attacker stealing a user's active session | Uses the account without needing the password | HTTPS, secure session cookies, session expiration |
| Insecure Password Storage | Information Disclosure | Attacker accessing the password database | Exposes stored passwords and may enable account takeovers | Password hashing with Argon2id or bcrypt, restricted database access |
| Phishing and Social Engineering | Spoofing | Attacker pretending to be a trusted person or organisation | Tricks users into revealing login details | User awareness, MFA, phishing-resistant authentication |
| Account Lockout Abuse | Denial of Service | Attacker deliberately triggering failed login attempts | Prevents legitimate users from accessing their accounts | Carefully designed lockout rules, login throttling, monitoring |
| Weak or Unprotected Password Reset | Spoofing | Attacker exploiting an insecure password-reset process | Takes control of another user's account | Single-use, unpredictable, expiring reset tokens |

### 3.2 Borrower Profile

#### Threat 1: Unauthorised Access to Another Borrower's Profile (IDOR)

**STRIDE Category:** Information Disclosure

**Attacker:** An authenticated borrower who attempts to access another borrower's profile.

**Threat:** The attacker changes a borrower ID in a URL or request. If the platform does not check ownership and permissions, it may display another borrower's private information.

**Impact:** Personal and financial information, such as names, phone numbers, addresses and income, could be exposed.

**Mitigations:**
- Check that the logged-in borrower owns the requested profile before displaying it.
- Apply server-side authorization checks to every profile request.
- Restrict staff access according to their assigned roles and responsibilities.
- Never rely only on hiding links or buttons in the user interface.
- Monitor and log suspicious attempts to access other borrowers' profiles.

#### Threat 2: Unauthorised Modification of Borrower Information

**STRIDE Category:** Tampering

**Attacker:** An authenticated user or an external attacker who gains access to a borrower's profile without permission to modify it.

**Threat:** The attacker changes a borrower's personal or financial information, such as monthly income, phone number or home address, without authorisation.

**Impact:** Incorrect borrower information may lead to wrong lending decisions, inaccurate records and financial losses for the lending company or borrower.

**Mitigations:**
- Allow borrowers to modify only the information they are permitted to change.
- Apply server-side authorization checks before accepting profile updates.
- Restrict sensitive information changes to authorised staff where appropriate.
- Validate submitted information on the server.
- Maintain audit logs recording who changed information and when.
- Notify borrowers about important changes to their profiles.

#### Threat 3: Excessive Staff Permissions

**STRIDE Category:** Information Disclosure

**Attacker:** An employee or another person who gains access to an employee's account.

**Threat:** The platform gives employees access to more borrower information than their jobs require. For example, a receptionist can view borrowers' financial information even though their work only requires basic contact details.

**Impact:** Employees may access confidential personal and financial information without a legitimate business need. If an employee's account is compromised, an attacker may also gain access to this information.

**Mitigations:**
- Give each employee only the permissions required for their job.
- Separate employee roles, such as receptionist, loan officer and administrator.
- Restrict access to sensitive borrower information.
- Review employee permissions regularly.
- Remove access when an employee changes roles or leaves the company.
- Record and monitor access to sensitive borrower information.

#### Threat 4: Unauthorised Access to the Borrower Database

**STRIDE Category:** Information Disclosure

**Attacker:** An external attacker who gains unauthorised access to the platform's database.

**Threat:** The attacker accesses and copies sensitive borrower information stored in the database without permission.

**Impact:** Private information, including borrowers' names, addresses, phone numbers, income and financial details, may be exposed. This could lead to identity theft, fraud and financial harm.

**Mitigations:**
- Restrict database access to authorised users and services.
- Use strong authentication for database access.
- Encrypt sensitive information when stored and when transmitted.
- Keep database software and systems updated.
- Store database credentials securely.
- Monitor database access and investigate suspicious activity.
- Maintain secure backups to support recovery after an incident.

#### Threat 5: Missing Audit Logs for Borrower Profile Changes

**STRIDE Category:** Repudiation

**Attacker:** An employee or another person with unauthorised access who changes borrower information and later denies performing the action.

**Threat:** The platform does not maintain reliable records of who changed borrower information, what was changed and when the change occurred.

**Impact:** The company may be unable to identify who made unauthorised changes or investigate disputes. Incorrect borrower information may remain undetected and affect lending decisions.

**Mitigations:**
- Record important changes to borrower profiles.
- Store the identity of the person who made each change.
- Record what information was changed and when.
- Protect audit logs from unauthorised modification or deletion.
- Restrict access to audit logs to authorised personnel.
- Review suspicious changes and investigate unusual activity.

#### Threat 6: Unauthorised Deletion of Borrower Records

**STRIDE Category:** Tampering

**Attacker:** An external attacker or an employee who gains access to borrower records without proper permission to delete them.

**Threat:** The attacker deletes borrower records from the platform without authorisation, either intentionally or through unauthorised actions.

**Impact:** Important borrower information may be lost, affecting lending decisions, business operations and the company's ability to maintain accurate records.

**Mitigations:**
- Restrict record-deletion permissions to authorised roles.
- Require additional confirmation before deleting important records.
- Maintain secure and regularly updated backups.
- Keep audit logs of deletion activities.
- Provide a recovery process for accidentally or maliciously deleted records.
- Regularly test backups to ensure deleted information can be restored.

### Borrower Profile Threat Summary

| Threat | STRIDE Category | Attacker | Potential Impact | Main Mitigations |
|---|---|---|---|---|
| Unauthorised Access to Another Borrower's Profile (IDOR) | Information Disclosure | Authenticated borrower manipulating a profile ID | Views another borrower's private information | Check ownership on every request; enforce server-side authorization |
| Unauthorised Modification of Borrower Information | Tampering | Attacker changing another borrower's profile | Alters personal or financial information | Server-side authorization, input validation, audit logs |
| Excessive Staff Permissions | Information Disclosure | Staff member accessing information beyond their job requirements | Exposes confidential borrower information | Role-based access control, least privilege, regular permission reviews |
| Unauthorised Access to Borrower Database | Information Disclosure | Attacker gaining access to the database | Exposes many borrowers' personal and financial information | Database access restrictions, encryption, secure credentials |
| Missing Audit Logs for Borrower Profile Changes | Repudiation | Staff member or attacker making changes | Changes cannot reliably be traced or disputed | Record who changed what and when; protect audit logs |
| Unauthorised Deletion of Borrower Records | Tampering | Attacker or unauthorised staff member | Deletes important borrower records | Restrict deletion permissions, maintain backups, log deletion activity |

### 3.3 Loan Application

#### Threat 1: Unauthorised Modification of Loan Application Details

**STRIDE Category:** Tampering

**Attacker:** An external attacker or an authenticated user who attempts to modify a loan application without permission.

**Threat:** The attacker changes submitted loan information, such as the requested amount or loan purpose, without the borrower's permission.

**Impact:** The lending company may receive incorrect application information and make inappropriate lending decisions. This could cause financial losses for the company or the borrower.

**Mitigations:**
- Validate all submitted loan information on the server.
- Verify that borrowers can modify only their own applications.
- Restrict changes to sensitive application details after submission.
- Require authorised staff to approve important changes.
- Record application changes in audit logs.
- Notify borrowers when important application details are changed.

#### Threat 2: Unauthorised Access to Another Borrower's Application (IDOR)

**STRIDE Category:** Information Disclosure

**Attacker:** An authenticated borrower who attempts to access another borrower's loan application.

**Threat:** The attacker changes an application ID in a URL or request. If the platform does not verify ownership and permissions, it may display another borrower's private application information.

**Impact:** Personal and financial information, including loan amounts and application details, may be exposed to unauthorised users.

**Mitigations:**
- Verify that borrowers can access only their own applications.
- Apply server-side authorization checks to every application request.
- Restrict staff access according to their assigned roles.
- Never rely only on hiding links or buttons in the user interface.
- Monitor and log suspicious attempts to access other borrowers' applications.

#### Threat 3: Unauthorised Loan Approval (Elevation of Privilege)

**STRIDE Category:** Elevation of Privilege

**Attacker:** An authenticated borrower who exploits a weakness in the platform's permission controls to gain privileges normally reserved for authorised loan officers.

**Threat:** The attacker exploits a security weakness to gain loan approval permissions. They can then approve their own loan application or other applications without proper authority.

**Impact:** Borrowers may approve their own loan applications or bypass the company's review process, potentially causing unauthorised lending and financial losses.

**Mitigations:**
- Assign separate permissions to borrowers, loan officers and administrators.
- Allow only authorised loan officers to approve or reject applications.
- Verify user permissions on the server before performing sensitive actions.
- Never trust role or permission values submitted by the browser.
- Record all loan approval and rejection activities in audit logs.
- Require additional approval for high-value loans where appropriate.

#### Threat 4: Missing Audit Logs for Loan Decisions

**STRIDE Category:** Repudiation

**Attacker:** An employee who performs a loan approval or rejection and later denies performing the action.

**Threat:** The platform does not maintain reliable records of who approved or rejected loan applications, when the decision occurred or what changes were made.

**Impact:** The company may be unable to investigate disputed loan decisions or identify employees responsible for unauthorised actions. This could lead to financial losses and disputes.

**Mitigations:**
- Record every loan approval and rejection.
- Store the identity of the employee who made each decision.
- Record the date, time and application affected.
- Keep previous and updated application statuses.
- Protect audit logs against unauthorised changes or deletion.
- Restrict audit log access to authorised personnel.

#### Threat 5: Automated Fake Loan Applications (Denial of Service)

**STRIDE Category:** Denial of Service

**Attacker:** An external attacker who uses automated tools to submit large numbers of fake loan applications.

**Threat:** The attacker sends excessive application requests to the platform, consuming server resources and making the application service slow or unavailable.

**Impact:** Genuine borrowers may be unable to submit loan applications, and the lending company's normal operations may be disrupted.

**Mitigations:**
- Apply rate limits to loan application submissions.
- Require appropriate verification before accepting applications.
- Detect and block suspicious automated activity.
- Validate submitted information on the server.
- Monitor server resources and unusual traffic patterns.
- Use appropriate traffic filtering and DoS protection.

#### Threat 6: False Information in Loan Applications

**STRIDE Category:** Tampering

**Attacker:** A borrower who deliberately provides false personal, employment or financial information.

**Threat:** A borrower deliberately submits false personal, employment or financial information, causing inaccurate information to be stored in the loan application.

**Impact:** The lending company may make incorrect lending decisions, approve loans that borrowers cannot repay and suffer financial losses.

**Mitigations:**
- Validate submitted information on the server.
- Verify important financial and employment details where appropriate.
- Require supporting documents when necessary.
- Flag inconsistent or suspicious application information for manual review.
- Restrict loan approval decisions to authorised staff.
- Maintain records of submitted information and subsequent changes.

#### Threat 7: Missing Records of Loan Application Submissions

**STRIDE Category:** Repudiation

**Attacker:** A borrower who submits a loan application and later denies submitting it.

**Threat:** The platform does not maintain reliable records of loan application submissions, including the borrower's identity, submission date and time, and the information submitted.

**Impact:** The company may be unable to investigate disputed applications or establish whether a borrower submitted particular information. This may lead to disputes, incorrect records and financial losses.

**Mitigations:**
- Record every loan application submission.
- Store the identity of the borrower who submitted the application.
- Record the date and time of submission.
- Maintain a record of the submitted application details and subsequent changes.
- Protect these records against unauthorised modification or deletion.
- Provide borrowers with a submission confirmation or application reference number.

### Loan Application Threat Summary

| Threat | STRIDE Category | Attacker | Potential Impact | Main Mitigations |
|---|---|---|---|---|
| Unauthorised Modification of Loan Application Details | Tampering | Attacker changing application information | Alters loan amount or other important details | Server-side authorization, input validation, audit logs |
| Unauthorised Access to Another Borrower's Application (IDOR) | Information Disclosure | Borrower manipulating an application ID | Views another borrower's confidential application | Verify ownership on every request |
| Unauthorised Loan Approval | Elevation of Privilege | Borrower or unauthorised user gaining approval permissions | Approves loans without authority, potentially causing financial loss | Role-based access control, server-side permission checks, audit logs |
| Missing Audit Logs for Loan Decisions | Repudiation | Staff member making or denying a loan decision | Approval or rejection cannot be reliably traced | Record decision-maker, action, date and time; protect audit logs |
| Automated Fake Loan Applications | Denial of Service | Attacker submitting applications through automated scripts | Overloads the application service and disrupts legitimate users | Rate limiting, bot detection, CAPTCHA as an additional layer |
| False Information in Loan Applications | Tampering | Borrower deliberately providing false information | Leads to inaccurate assessments and potentially inappropriate loan decisions | Verify submitted information, validate data, conduct appropriate checks |
| Missing Records of Loan Application Submissions | Repudiation | Borrower or staff member disputing a submission | Platform cannot reliably prove whether an application was submitted | Record submissions with timestamps and unique application IDs |

### 3.4 Payment Processing

#### Threat 1: Unauthorised Modification of Payment Amounts

**STRIDE Category:** Tampering

**Attacker:** An external attacker or an unauthorised user who attempts to modify payment information.

**Threat:** The attacker changes a payment amount before it is processed or recorded. For example, a repayment of Rs. 10,000 is changed to Rs. 1,000.

**Impact:** The platform may record an incorrect repayment amount, resulting in inaccurate outstanding loan balances and financial losses.

**Mitigations:**
- Verify payment amounts on the server.
- Calculate expected repayment amounts using trusted loan records.
- Never rely on payment amounts supplied by the browser alone.
- Verify transaction details with the authorised payment provider.
- Record payment changes in audit logs.

#### Threat 2: Fake Payment Confirmation

**STRIDE Category:** Spoofing

**Attacker:** A person who pretends to be a legitimate payment provider or sends false payment confirmation information.

**Threat:** The attacker sends a fake payment confirmation to convince the platform that a borrower has successfully made a repayment when no genuine payment occurred.

**Impact:** The platform may incorrectly mark an unpaid loan instalment as paid, resulting in financial losses and inaccurate payment records.

**Mitigations:**
- Verify payment confirmations directly with the authorised payment provider.
- Accept payment status updates only from trusted and verified sources.
- Verify the authenticity of payment notifications.
- Match payment confirmations with the correct transaction and borrower.
- Record and monitor suspicious payment confirmations.

#### Threat 3: Unauthorised Changes to Payment Status

**STRIDE Category:** Elevation of Privilege

**Attacker:** A borrower or another unauthorised user who exploits a weakness in the platform's permission controls to gain privileges normally reserved for authorised payment staff or administrators.

**Threat:** The attacker gains payment verification privileges without authorisation and uses them to change a payment status from Pending to Completed or Verified.

**Impact:** Unpaid repayments may appear as successfully completed, causing incorrect loan balances and financial losses.

**Mitigations:**
- Restrict payment verification permissions to authorised personnel or trusted payment systems.
- Check user permissions on the server before accepting payment status changes.
- Never trust permission values submitted by the browser.
- Maintain audit logs of payment status changes.
- Review suspicious payment activity.

#### Threat 4: Duplicate or Repeated Payment Processing

**STRIDE Category:** Tampering

**Attacker:** An external attacker or a user who deliberately resubmits payment requests.

**Threat:** An attacker resubmits a previously submitted payment request (a replay attack). If the platform does not detect the repeated request, it may process or record the same payment more than once.

**Impact:** A borrower may be charged multiple times for the same repayment, or the platform may record incorrect payment totals.

**Mitigations:**
- Assign a unique transaction reference to every payment.
- Check whether a transaction has already been processed before accepting it again.
- Use payment-processing safeguards that prevent duplicate transactions.
- Reconcile platform payment records with payment provider records.
- Notify borrowers when payments are successfully processed.

#### Threat 5: Exposure of Sensitive Payment Information

**STRIDE Category:** Information Disclosure

**Attacker:** An external attacker or an unauthorised employee who gains access to private payment records.

**Threat:** The attacker accesses sensitive payment information, such as transaction records, borrower details or financial history, without permission.

**Impact:** Borrowers' financial privacy may be violated, and exposed information could be used for fraud or identity theft.

**Mitigations:**
- Restrict access to payment records according to employee roles.
- Encrypt sensitive information when stored and transmitted.
- Use secure communication such as HTTPS.
- Avoid storing unnecessary payment details.
- Monitor access to sensitive payment records.
- Protect payment records against unauthorised access.

#### Threat 6: Missing Audit Records for Payment Transactions

**STRIDE Category:** Repudiation

**Attacker:** An employee or another person who performs an unauthorised payment-related action and later denies performing it.

**Threat:** The platform does not maintain reliable records of payment transactions, including who processed or verified them and when they occurred.

**Impact:** The company may be unable to investigate disputed payments, identify responsible individuals or resolve financial disagreements with borrowers.

**Mitigations:**
- Record every payment transaction and status change.
- Store the transaction reference and payment amount.
- Record who performed each authorised administrative action.
- Record the date and time of important payment activities.
- Protect audit logs against unauthorised changes or deletion.
- Regularly review suspicious payment activities.

#### Threat 7: Payment Service Unavailability

**STRIDE Category:** Denial of Service

**Attacker:** An external attacker who attempts to disrupt the platform's payment services.

**Threat:** The attacker sends excessive requests or disrupts communication with the payment service, preventing borrowers from making repayments.

**Impact:** Borrowers may be unable to make timely repayments, and the lending company's payment operations may be disrupted.

**Mitigations:**
- Apply rate limits to payment-related requests.
- Monitor unusual traffic and suspicious activity.
- Use appropriate DoS protection.
- Maintain reliable communication with payment providers.
- Provide a safe process for handling temporarily unavailable payment services.
- Reconcile payment records after service interruptions.

### Payment Processing Threat Summary

| Threat | STRIDE Category | Attacker | Potential Impact | Main Mitigations |
|---|---|---|---|---|
| Unauthorised Modification of Payment Amounts | Tampering | Attacker changing recorded payment amounts | Creates incorrect balances and potential financial loss | Server-side validation, authorization checks, audit logs |
| Fake Payment Confirmation | Spoofing | Attacker pretending a payment was successfully made | Records an unpaid loan instalment as paid | Verify payments directly with the payment provider; never trust screenshots alone |
| Unauthorised Changes to Payment Status | Elevation of Privilege | User gaining permission to change payment records | Marks unpaid instalments as paid or alters transaction status | Role-based access control, server-side permission checks, audit logs |
| Duplicate or Repeated Payment Processing | Tampering | Attacker resubmitting a transaction request | Processes or records the same payment more than once | Unique transaction IDs, idempotency checks, duplicate detection |
| Exposure of Sensitive Payment Information | Information Disclosure | Attacker accessing payment records | Exposes borrowers' confidential financial information | Encryption, restricted access, secure data handling |
| Missing Audit Records for Payment Transactions | Repudiation | User disputing a payment or transaction | Payment history cannot reliably prove what happened | Record transaction details, timestamps and responsible accounts; protect audit logs |
| Payment Service Unavailability | Denial of Service | Attacker disrupting the payment service | Prevents borrowers from making payments | Rate limiting, monitoring, backups and service availability protections |

## 4. Top Five Prioritised Security Risks

The following five risks have been prioritised because they could cause serious financial losses, expose sensitive borrower information or allow attackers to perform actions without permission.

### Priority 1: Stolen Login Credentials (Credential Stuffing)

**Component:** Authentication

**STRIDE Category:** Spoofing

**Why this is a high priority:** An attacker could use stolen login credentials to take control of borrower accounts. This could allow them to access confidential information, misuse account features or attempt financial fraud. Because people sometimes reuse passwords across websites, this is a realistic risk for a platform with individual borrower accounts.

**Mitigations:**
- Require multi-factor authentication (MFA).
- Limit repeated login attempts.
- Detect suspicious login activity.
- Block known compromised passwords.
- Notify borrowers about suspicious account access.

**Attacker's potential gain:**
Access to compromised borrower accounts and the ability to misuse their information or account privileges.

### Priority 2: Unauthorised Loan Approval

**Component:** Loan Application

**STRIDE Category:** Elevation of Privilege

**Why this is a high priority:** An attacker who gains loan approval permissions could approve applications without proper authority. This could allow them or others to obtain loans that should not have been approved, potentially causing significant financial losses for the company.

**Mitigations:**
- Allow only authorised loan officers to approve or reject applications.
- Enforce permissions on the server.
- Maintain audit logs of loan decisions.
- Require additional approval for high-value loans where appropriate.

**Attacker's potential gain:**
Unauthorised approval of loans and potential access to funds.

### Priority 3: Fake Payment Confirmation

**Component:** Payment Processing

**STRIDE Category:** Spoofing

**Why this is a high priority:** An attacker could trick the platform into accepting a payment that never actually occurred. This could make unpaid instalments appear settled, reduce outstanding loan balances incorrectly and allow borrowers or attackers to benefit financially.

**Mitigations:**
- Verify payment confirmations directly with the authorised payment provider.
- Accept payment updates only from trusted sources.
- Match each confirmation with the correct transaction.
- Monitor suspicious payment activity.

**Attacker's potential gain:**
Avoiding repayment by making an unpaid instalment appear settled.

### Priority 4: Unauthorised Access to the Borrower Database

**Component:** Borrower Profile

**STRIDE Category:** Information Disclosure

**Why this is a high priority:** An attacker could steal personal and financial information belonging to many borrowers in one incident. This information could be used for identity theft, fraud, further targeted attacks or sold to other criminals.

**Mitigations:**
- Restrict database access to authorised users and services.
- Use strong authentication for database access.
- Encrypt sensitive information.
- Store database credentials securely.
- Monitor database access and maintain secure backups.

**Attacker's potential gain:**
Valuable personal and financial information that could be exploited or sold.

### Priority 5: Unauthorised Modification of Payment Amounts

**Component:** Payment Processing

**STRIDE Category:** Tampering

**Why this is a high priority:** An attacker could manipulate the amount recorded or processed for a repayment. If the platform accepts an altered amount without verifying it against trusted payment records, the company could receive less money than it is owed or maintain incorrect borrower balances.

**Mitigations:**
- Verify payment amounts on the server.
- Calculate expected repayments using trusted loan records.
- Verify transaction details with the authorised payment provider.
- Prevent unauthorised changes to payment information.
- Maintain audit logs of payment activities.

**Attacker's potential gain:**
Reducing the amount recorded or paid against a genuine repayment.


*The priorities are based on the potential benefit to an attacker, the impact on borrowers and the lending company, and the sensitivity of the affected information. These are qualitative assessments rather than results from measured attack likelihood.*