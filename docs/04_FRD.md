# Functional Requirements Document (FRD)
## NovaBanc Digital Loan Origination Platform
### Version 1.0 | 15 May 2026

---

## Document Control

| Version | Date | Author | Reviewed By | Changes |
|---------|------|--------|-------------|---------|
| 0.1 | 15 May 2026 | Piumi Jayawardene | — | Initial draft |
| 0.2 | 18 May 2026 | Piumi Jayawardene | Tom Fielding | Technical review updates |
| 1.0 | 20 May 2026 | Piumi Jayawardene | Priya Nair | Final business review |

---

## System Overview

The NovaBanc Digital Loan Origination Platform is a web-based system enabling customers to apply for personal loans entirely online, from application through to fund disbursement, without requiring a branch visit.

The platform will replace the existing branch-based, paper-heavy process with a digital application journey, automated credit assessment, eKYC identity verification, Open Banking affordability checks, e-signature, and integration with Temenos T24 for loan activation.

---

## Actors

| Actor | Description |
|------|-------------|
| Customer | External personal loan applicant using the online portal |
| Loan Officer | NovaBanc staff member supporting customers and monitoring applications |
| Credit Underwriter | Credit Risk team member reviewing referred applications |
| Senior Underwriter | Senior decision-maker for complex or exception cases |
| Compliance Officer | Internal user responsible for audit, reporting, and regulatory review |
| System | Automated platform services including eKYC, credit bureau, Open Banking, and T24 integration |

---

# Module 1: Application Submission

## FR-001: Eligibility Pre-Check

Before showing the full application form, the system shall present a 2-question eligibility pre-check:

1. Are you a UK resident aged 18 or over?
2. Is your annual income above £10,000?

If either answer is No, the applicant shall see a polite ineligibility message and be offered alternative products where appropriate.

---

## FR-002: Multi-Step Application Form

The application shall be structured as a 5-step guided wizard.

| Step | Content | Validation |
|------|---------|-----------|
| 1 | Loan details: amount, term, purpose | Amount £1,000–£50,000; term 12–84 months |
| 2 | Personal details: name, DOB, address, NI number | Age ≥ 18; UK address format |
| 3 | Employment and income | Salary greater than £0; employment type selected |
| 4 | eKYC identity verification | Identity verification result received |
| 5 | Open Banking consent | Consent given or alternative document route selected |

A progress indicator showing the current step and total steps shall be displayed at all times.

---

## FR-003: Save and Resume Application

Customers shall be able to save a partially completed application and return to it within 14 days using their application reference number and date of birth.

---

## FR-004: Application Submission Confirmation

After successful submission, the system shall display a confirmation screen showing:

- Unique application reference number
- Submission date and time
- Current status
- Expected next step
- Customer support contact details

The system shall also send a confirmation email within 5 minutes.

---

## Acceptance Criteria — Module 1

```gherkin
Feature: Online Loan Application Submission

  Background:
    Given the customer is on the NovaBanc loan application portal
    And the customer is a UK resident aged 18 or over

  Scenario: Customer successfully submits a complete loan application
    Given the customer has completed all 5 steps of the application wizard
    And the customer's identity has been verified by eKYC
    And the customer has granted Open Banking consent
    When the customer clicks "Submit Application"
    Then the system shall display a confirmation screen with a unique application reference
    And the customer shall receive a confirmation email within 5 minutes
    And the application shall appear in the underwriter queue within 2 minutes
    And the application status shall show as "Received — Under Review"

  Scenario: Customer attempts to proceed with missing mandatory fields
    Given the customer is on Step 2 of the application form
    And the customer has not entered their date of birth
    When the customer clicks "Continue"
    Then the date of birth field shall be highlighted in red
    And an error message shall display: "Date of birth is required"
    And the form shall not advance to Step 3
    And all previously entered data shall be retained

  Scenario: Customer fails eligibility pre-check
    Given the customer is on the eligibility pre-check screen
    When the customer answers "No" to being a UK resident aged 18 or over
    Then the system shall display an ineligibility message
    And the customer shall not be shown the full application form
    And the customer shall be signposted to alternative support or products

  Scenario: Customer saves and resumes an application
    Given the customer has completed Step 2 of the application wizard
    When the customer clicks "Save and continue later"
    Then the system shall save all entered information
    And the customer shall receive a resume link by email
    And the application shall remain available for 14 days
```

---

# Module 2: eKYC and Open Banking

## FR-010: eKYC Identity Verification

The system shall integrate with an eKYC provider such as Onfido or Yoti to verify the customer's identity using a government-issued ID document and selfie/liveness check.

The system shall allow up to 3 attempts before referring the application for manual review.

---

## FR-011: Open Banking Consent

The system shall allow customers to securely connect their bank account using an FCA-regulated Open Banking provider to support income and affordability assessment.

The customer must be shown:

- What data NovaBanc will access
- Why the data is needed
- How long the data will be retained
- How consent can be withdrawn

---

## FR-012: Alternative Document Upload

If a customer does not grant Open Banking consent, the system shall allow the customer to upload supporting documents manually, including payslips and bank statements.

Accepted file formats:

- PDF
- JPG
- PNG

Maximum file size:

- 10MB per file

---

## Acceptance Criteria — Module 2

```gherkin
Feature: Identity and Affordability Verification

  Scenario: Customer passes eKYC verification
    Given the customer is on Step 4 of the application wizard
    And the customer uploads a valid passport or driving licence
    And the customer completes selfie verification
    When the eKYC provider returns a "Verified" result
    Then the system shall allow the customer to continue to Step 5
    And the verification result shall be stored against the application
    And the event shall be logged in the audit trail

  Scenario: Customer fails eKYC identity verification
    Given the customer is on Step 4 of the application wizard
    And the customer's document image is of insufficient quality
    When the eKYC provider returns a "Verification Failed" result
    Then the system shall display: "We couldn't verify your identity. Please try again with a clearer photo."
    And the customer shall be given 2 further attempts
    And if all 3 attempts fail, the application shall be referred to a loan officer for manual verification
    And the customer shall be informed of the referral and expected response time

  Scenario: Customer grants Open Banking consent
    Given the customer is on Step 5 of the application wizard
    When the customer selects their bank and approves data sharing
    Then the system shall retrieve affordability data through the Open Banking provider
    And the customer shall be returned to the NovaBanc application portal
    And the consent record shall be stored with timestamp and provider reference

  Scenario: Customer refuses Open Banking consent
    Given the customer is on Step 5 of the application wizard
    When the customer chooses not to grant Open Banking consent
    Then the system shall offer a manual document upload option
    And the customer shall be informed that manual review may take longer
```

---

# Module 3: Automated Credit Decisioning

## FR-020: Credit Bureau Report Retrieval

The system shall automatically retrieve a credit bureau report from Experian and/or Equifax within 60 seconds of application submission.

---

## FR-021: Lending Policy Rules Engine

The system shall apply NovaBanc's lending policy rules automatically using:

- Credit score
- Income
- Debt-to-income ratio
- Employment status
- Affordability assessment
- Existing NovaBanc relationship data, where available

The output shall be one of:

- Approved
- Declined
- Referred for manual underwriter review

---

## FR-022: Referral Logic

Applications shall be referred to a human underwriter when:

- Credit score is borderline
- Affordability is unclear
- Loan amount exceeds standard threshold
- Customer has unusual credit history
- eKYC or Open Banking checks require manual review
- The automated rules engine cannot confidently approve or decline

---

## Acceptance Criteria — Module 3

```gherkin
Feature: Automated Credit Decisioning

  Scenario: Automated credit decision returned within SLA
    Given a customer has submitted a complete, verified application
    When 60 seconds have elapsed since submission
    Then a credit bureau report shall have been retrieved
    And an automated lending decision shall have been reached
    And the decision shall be one of: Approved, Declined, or Referred
    And the decision event shall be logged in the audit trail with timestamp

  Scenario: Application is approved automatically
    Given the customer meets NovaBanc lending policy rules
    And affordability checks pass
    And credit bureau data is acceptable
    When the rules engine completes assessment
    Then the application status shall change to "Approved"
    And a personalised loan offer shall be generated
    And the customer shall be notified by email and SMS

  Scenario: Application is declined automatically
    Given the customer does not meet NovaBanc lending policy rules
    When the rules engine completes assessment
    Then the application status shall change to "Declined"
    And the system shall generate a plain English decline explanation
    And the customer shall be notified digitally
    And the decline reason shall be recorded in the audit trail

  Scenario: Application is referred to human underwriter
    Given the application falls outside standard automated decisioning rules
    When the rules engine completes assessment
    Then the application status shall change to "Referred"
    And the application shall appear in the underwriter dashboard
    And the referral reason shall be visible to the underwriter
```

---

# Module 4: Underwriter Workflow

## FR-030: Underwriter Dashboard

The underwriter dashboard shall display all referred applications sorted by SLA urgency.

The dashboard shall show:

- Application reference
- Customer name
- Loan amount
- Date and time received
- Current status
- SLA remaining time
- Referral reason
- RAG status indicator

---

## FR-031: Manual Underwriter Decision

The underwriter shall be able to:

- View application details
- View eKYC results
- View Open Banking affordability summary
- View credit bureau report
- Approve, decline, or escalate the application
- Record a mandatory decision reason

---

## FR-032: Senior Underwriter Escalation

The system shall allow complex cases to be escalated to a Senior Underwriter.

The Senior Underwriter shall receive the full case history and previous underwriter notes.

---

## Acceptance Criteria — Module 4

```gherkin
Feature: Human Underwriter Review

  Scenario: Underwriter reviews referred application
    Given an application has been referred for manual review
    When the underwriter opens the application from the dashboard
    Then the underwriter shall see customer details, credit data, documents, affordability summary, and referral reason
    And the underwriter shall be able to approve, decline, or escalate the application
    And the underwriter shall be required to record a decision reason

  Scenario: Underwriter submits decision without reason
    Given the underwriter has selected a decision outcome
    And the decision reason field is blank
    When the underwriter clicks "Submit Decision"
    Then the system shall prevent submission
    And the message "Decision reason is required" shall be displayed

  Scenario: Application approaches SLA breach
    Given a referred application has less than 2 hours remaining before SLA breach
    When the dashboard refreshes
    Then the application shall display a red SLA indicator
    And an escalation alert shall be sent to the Credit Risk Manager
```

---

# Module 5: Decision, Offer, and E-Signature

## FR-040: Personalised Loan Offer

Approved customers shall receive a personalised digital loan offer containing:

- Approved loan amount
- Interest rate / APR
- Loan term
- Monthly repayment
- Total repayable amount
- Offer expiry date

---

## FR-041: Customer Offer Acceptance

Customers shall be able to accept or decline the offer in the portal.

If the customer declines the offer, the application shall be closed and the reason shall be recorded where provided.

---

## FR-042: Digital Loan Agreement and E-Signature

The system shall generate a digital loan agreement and allow the customer to sign it using DocuSign or equivalent e-signature solution.

---

## Acceptance Criteria — Module 5

```gherkin
Feature: Digital Loan Offer and E-Signature

  Scenario: Customer receives and accepts a digital loan offer
    Given a customer's application has been approved
    When the customer views their loan offer in the portal
    Then the offer shall display loan amount, interest rate, APR, term, monthly payment, and total repayable amount
    And the customer shall be able to accept or decline the offer
    And selecting "Accept and Sign" shall initiate the e-signature flow

  Scenario: Customer signs loan agreement successfully
    Given the customer has accepted the loan offer
    When the customer completes the DocuSign e-signature process
    Then the signed agreement shall be stored against the application
    And the customer shall receive a signed PDF copy by email within 5 minutes
    And the system shall trigger disbursement processing

  Scenario: Customer declines loan offer
    Given the customer is viewing the approved loan offer
    When the customer clicks "Decline Offer"
    Then the application status shall change to "Offer Declined"
    And the application shall be closed
    And the event shall be logged in the audit trail
```

---

# Module 6: Core Banking Integration

## FR-050: Temenos T24 Loan Activation

After the customer signs the loan agreement, the system shall call the Temenos T24 API to activate the loan.

---

## FR-051: Fund Disbursement

The system shall initiate fund disbursement to the customer's nominated account within 2 hours of successful e-signature and T24 activation.

---

## FR-052: Integration Failure Handling

If T24 activation fails, the system shall:

- Retry the API call automatically up to 3 times
- Alert IT support after failed retries
- Prevent duplicate loan activation
- Keep the application status as "Disbursement Pending"
- Log all failure events in the audit trail

---

## Acceptance Criteria — Module 6

```gherkin
Feature: Core Banking Integration and Disbursement

  Scenario: Loan is activated successfully in T24
    Given the customer has signed the loan agreement
    When the system sends the activation request to Temenos T24
    Then the loan account shall be created successfully
    And the T24 loan reference shall be stored against the application
    And the application status shall change to "Loan Activated"

  Scenario: Funds are disbursed successfully
    Given the loan has been activated in T24
    When the disbursement process completes
    Then the funds shall be sent to the customer's account
    And the application status shall change to "Funds Sent"
    And the customer shall receive a confirmation notification

  Scenario: T24 activation fails
    Given the customer has signed the loan agreement
    When the T24 API returns an error
    Then the system shall retry the activation request up to 3 times
    And if all retries fail, an alert shall be sent to IT support
    And the application shall remain in "Disbursement Pending"
```

---

# Module 7: Compliance and Audit

## FR-060: Immutable Audit Log

Every system event shall generate an audit log entry containing:

- Timestamp in UTC
- Event type
- User ID or SYSTEM
- Application reference
- Previous state
- New state
- IP address for user actions
- Outcome
- Decision reason where applicable

The audit log shall be immutable and retained for a minimum of 7 years.

---

## FR-061: FCA Consumer Duty Explainability

For every automated decline decision, the system shall generate a plain English explanation covering:

- Primary reason for decline
- Whether the customer can appeal
- How to contact NovaBanc
- Signposting to independent financial guidance

---

## FR-062: Audit Export

Compliance Officers shall be able to export audit logs by:

- Application reference
- Date range
- Decision outcome
- Actor type

Export formats:

- CSV
- PDF

---

## Acceptance Criteria — Module 7

```gherkin
Feature: Compliance and Audit Trail

  Scenario: Audit event is recorded
    Given any customer, system, or staff action occurs on an application
    When the action is completed
    Then an audit log entry shall be created immediately
    And the audit log shall include timestamp, actor, application reference, event type, and outcome
    And the audit log shall not be editable or deletable

  Scenario: Compliance officer exports audit trail
    Given the compliance officer searches for an application reference
    When the compliance officer clicks "Export Audit Trail"
    Then the system shall generate a CSV file within 30 seconds
    And the file shall include all recorded events for that application
    And the export action shall also be logged

  Scenario: Declined customer receives explainable decision
    Given a customer has been declined automatically
    When the decline notification is generated
    Then the explanation shall be written in plain English
    And the explanation shall include the primary decline reason
    And the notification shall include appeal/contact information
```

---

# Module 8: Notifications and Status Tracking

## FR-070: Customer Status Portal

Customers shall be able to check application status using:

- Application reference number
- Date of birth
- One-time verification code sent by email or SMS

---

## FR-071: Automated Notifications

The system shall send email and/or SMS notifications at these milestones:

- Application submitted
- eKYC completed
- Application referred
- Decision made
- Offer available
- Agreement signed
- Funds sent
- Application declined

---

## Acceptance Criteria — Module 8

```gherkin
Feature: Application Status and Notifications

  Scenario: Customer checks application status
    Given the customer has an application reference number
    When the customer enters the reference number, date of birth, and verification code
    Then the system shall display the current application status
    And the system shall display the date and time of the latest status update

  Scenario: Customer receives milestone notification
    Given an application status has changed
    When the status update is saved
    Then the customer shall receive an email notification within 5 minutes
    And if SMS preference is enabled, the customer shall receive an SMS notification
    And the notification shall not reveal sensitive financial data
```

---

# Traceability Summary

| BRD Requirement | FRD Module |
|----------------|------------|
| BR-001 to BR-006 | Module 1: Application Submission |
| BR-010 to BR-014 | Module 2: eKYC and Open Banking |
| BR-020 to BR-025 | Module 3: Automated Credit Decisioning |
| BR-030 to BR-033 | Module 5: Decision, Offer, and E-Signature |
| BR-040 to BR-042 | Module 8: Notifications and Status Tracking |
| BR-050 to BR-053 | Module 7: Compliance and Audit |
| NFR-010 | Module 6: Core Banking Integration |

---

# FRD Sign-Off

| Role | Name | Decision | Date |
|------|------|----------|------|
| IT Architecture Director | Tom Fielding | ☐ Approved | 20 May 2026 |
| Head of Retail Lending | Priya Nair | ☐ Approved | 20 May 2026 |
| Credit Risk Representative | Michael Reeves | ☐ Approved | 20 May 2026 |
| Compliance Officer | Sarah Mitchell | ☐ Approved | 20 May 2026 |
| Business Analyst | Piumi Jayawardene | ☐ Submitted | 15 May 2026 |