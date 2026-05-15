# Business Requirements Document (BRD)
## NovaBanc Digital Loan Origination Platform
### Version 1.0 | CONFIDENTIAL | 15 May 2026

---

## Document Control

| Version | Date | Author | Reviewed By | Changes |
|---------|------|--------|-------------|---------|
| 0.1 | 15 May 2026 | Piumi Jayawardene | — | Initial draft |
| 0.2 | 18 May 2026 | Piumi Jayawardene | Priya Nair | Stakeholder review updates |
| 1.0 | 20 May 2026 | Piumi Jayawardene | James Hartley | Approved for delivery handoff |

---

## 1. Purpose

This document defines what the digital loan origination platform must
achieve from a business perspective, independent of any technical
implementation choice. It is the authoritative reference for the
procurement, configuration, and acceptance of the new system.

---

## 2. Business Requirements

### Domain 1: Customer Application

| ID | Requirement | Priority | Source Stakeholder |
|----|-------------|----------|-------------------|
| BR-001 | The system shall provide a web-based loan application form accessible without requiring a branch visit or prior account registration. | MUST | COO, Customers |
| BR-002 | The application form shall be mobile-responsive and fully functional on iOS and Android devices. | MUST | Head of Retail Lending |
| BR-003 | Customers shall receive an automated acknowledgement within 5 minutes of submitting an application. | MUST | Customer Experience |
| BR-004 | Each application shall be assigned a unique reference number visible to the customer immediately upon submission. | MUST | Compliance |
| BR-005 | The application portal shall be available 24 hours a day, 7 days a week, with a minimum 99.5% uptime during business hours. | MUST | COO |
| BR-006 | Customers shall be able to save a partially completed application and return to it within 14 days. | SHOULD | Customer Research |

---

### Domain 2: Identity and Document Verification

| ID | Requirement | Priority | Source Stakeholder |
|----|-------------|----------|-------------------|
| BR-010 | The system shall verify customer identity digitally using a regulated eKYC provider such as Onfido, Yoti, or equivalent without requiring physical document submission. | MUST | Compliance, IT |
| BR-011 | The system shall support Open Banking-based income verification via an FCA-regulated API, reducing the need for physical payslip submission. | MUST | Credit Risk, Compliance |
| BR-012 | Where physical documents are required, the system shall accept uploads in PDF, JPG, and PNG format up to 10MB per file. | MUST | Head of Retail Lending |
| BR-013 | The system shall perform automated completeness checking and notify the customer of missing documents immediately upon submission. | MUST | Head of Retail Lending |
| BR-014 | All uploaded documents shall be encrypted at rest using AES-256 and stored on UK-based servers for a minimum of 7 years. | MUST | Compliance |

---

### Domain 3: Credit Assessment and Decisioning

| ID | Requirement | Priority | Source Stakeholder |
|----|-------------|----------|-------------------|
| BR-020 | The system shall automatically retrieve a credit report from Experian and/or Equifax within 60 seconds of application submission. | MUST | Credit Risk |
| BR-021 | The system shall apply NovaBanc's lending policy rules automatically to produce an instant decision for standard applications. | MUST | Credit Risk, COO |
| BR-022 | Applications that fall outside automated decisioning rules shall be automatically routed to a human underwriter with full context. | MUST | Credit Risk |
| BR-023 | The credit decisioning engine shall perform an Open Banking affordability assessment in compliance with FCA Consumer Duty requirements. | MUST | Compliance |
| BR-024 | The Credit Risk team shall be able to override any automated decision with a mandatory reason recorded in the audit log. | MUST | Credit Risk |
| BR-025 | All automated lending decisions shall be fully explainable and auditable to meet FCA Consumer Duty transparency obligations. | MUST | Compliance |

---

### Domain 4: Decision and Offer

| ID | Requirement | Priority | Source Stakeholder |
|----|-------------|----------|-------------------|
| BR-030 | Approved customers shall receive a personalised loan offer including amount, rate, term, and monthly payment digitally within the application portal. | MUST | Head of Retail Lending |
| BR-031 | Customers shall be able to accept a loan offer and sign the loan agreement digitally using an e-signature solution such as DocuSign or Adobe Sign. | MUST | Head of Retail Lending |
| BR-032 | Declined customers shall receive a clear explanation of the reason for decline, in plain English, compliant with FCA Consumer Duty. | MUST | Compliance |
| BR-033 | Approved and signed loans shall be disbursed to the customer's account within 2 hours of e-signature. | MUST | COO |

---

### Domain 5: Tracking and Communications

| ID | Requirement | Priority | Source Stakeholder |
|----|-------------|----------|-------------------|
| BR-040 | Customers shall be able to track the real-time status of their application via a self-service online portal. | SHOULD | Customer Research |
| BR-041 | The system shall send automated notifications by email and SMS at each key milestone. | SHOULD | Customer Experience |
| BR-042 | The system shall monitor SLA compliance and automatically escalate applications approaching their SLA deadline. | MUST | COO, Head of Lending |

---

### Domain 6: Reporting and Compliance

| ID | Requirement | Priority | Source Stakeholder |
|----|-------------|----------|-------------------|
| BR-050 | The system shall maintain an immutable, timestamped audit log of every action taken on every application. | MUST | Compliance |
| BR-051 | Management shall have access to a live dashboard showing application volumes, approval rates, decision times, and SLA breaches. | MUST | COO, Head of Lending |
| BR-052 | The system shall produce monthly FCA regulatory reports in the required format, exportable as CSV and PDF. | MUST | Compliance |
| BR-053 | All personal data processing shall be fully compliant with UK GDPR, with right-to-erasure functionality implemented where legally applicable. | MUST | Compliance, Legal |

---

## 3. Non-Functional Requirements

| ID | Category | Requirement | Target |
|----|----------|-------------|--------|
| NFR-001 | Performance | Loan decision returned for standard applications | ≤ 60 seconds |
| NFR-002 | Performance | Portal page load time | ≤ 2.5 seconds on 4G |
| NFR-003 | Availability | System uptime | 99.5% during business hours |
| NFR-004 | Security | Data encryption at rest | AES-256 |
| NFR-005 | Security | Data encryption in transit | TLS 1.3 minimum |
| NFR-006 | Compliance | FCA PSD2 / Open Banking compliance | Full compliance |
| NFR-007 | Compliance | UK GDPR compliance | Full compliance |
| NFR-008 | Accessibility | WCAG standard | 2.1 AA minimum |
| NFR-009 | Compatibility | Browser support | Chrome, Firefox, Edge, Safari latest 2 versions |
| NFR-010 | Integration | Core banking integration | Temenos T24 API |
| NFR-011 | Scalability | Concurrent users | 500 simultaneous users without performance degradation |

---

## 4. Assumptions and Dependencies

### Assumptions

1. The selected platform will be a SaaS loan origination system rather than a custom-built solution.
2. Temenos T24 supports REST API integration, subject to IT architecture validation.
3. NovaBanc holds active contracts with Experian and Equifax.
4. eKYC vendor selection will run through procurement in parallel with the BA phase.
5. Customer-facing digital channels will be supported by existing NovaBanc web infrastructure.
6. Branch-based assisted support will remain available for customers unable to use digital channels.

### Dependencies

| Dependency | Owner | Required By |
|------------|-------|-------------|
| IT architecture review of T24 API capability | Tom Fielding, IT Architecture Director | Week 2 |
| Legal sign-off on GDPR data handling approach | Legal and Compliance Team | Week 4 |
| Experian API access confirmation | Credit Risk Team | Week 3 |
| FCA Consumer Duty gap review | Compliance Officer | Week 3 |
| eKYC vendor shortlist | Procurement Team | Week 4 |
| Open Banking provider assessment | IT Architecture + Credit Risk | Week 4 |

---

## 5. Acceptance Criteria — Solution Level

The solution will be formally accepted when all of the following are true:

1. All MUST requirements are delivered and pass UAT testing.
2. Average loan decision time in pilot is ≤ 24 hours over a 4-week pilot period.
3. Zero physical documents are required for standard personal loan applications.
4. FCA compliance sign-off is received in writing from the Compliance Officer.
5. eKYC and Open Banking integrations pass 100% of defined test cases.
6. Zero P1 or P2 defects remain open at go-live.
7. All affected staff complete training and achieve competency sign-off.
8. Audit trail export is successfully tested by the Compliance Officer.
9. T24 loan activation integration is successfully tested in the UAT environment.
10. Customer notification journeys are tested across email and SMS.

---

## 6. Sign-Off

| Role | Name | Decision | Date |
|------|------|----------|------|
| Project Sponsor / COO | James Hartley | ☐ Approved | 20 May 2026 |
| Head of Retail Lending | Priya Nair | ☐ Approved | 20 May 2026 |
| IT Architecture Director | Tom Fielding | ☐ Approved | 20 May 2026 |
| Compliance Officer | Sarah Mitchell | ☐ Approved | 20 May 2026 |
| Business Analyst | Piumi Jayawardene | ☐ Submitted | 15 May 2026 |