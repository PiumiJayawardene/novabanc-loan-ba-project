# NovaBanc Digital Loan Origination Platform

A complete business analysis and digital transformation portfolio project focused on redesigning a manual, branch-based loan application process into a modern digital loan origination platform.

---

## Project Overview

NovaBanc is a fictional retail bank with a highly manual loan application process. Customers currently visit branches, complete paper forms, submit physical documents, wait for manual credit assessment, and return to branch to sign agreements.

The current AS-IS process takes an average of **12 days** from application to disbursement.

This project analyses the current process and designs a TO-BE digital loan origination solution that reduces decision time to **under 24 hours** using online application submission, eKYC, Open Banking affordability assessment, automated credit decisioning, digital approval workflows, e-signature, and Temenos T24 integration.

---

## Business Problem

NovaBanc’s current loan origination process creates major operational and customer experience challenges:

- Customers must visit a branch to apply.
- Applications are completed on paper.
- Loan Officers manually re-key data into Temenos T24.
- Supporting documents are physically collected.
- Credit checks and affordability reviews are manual.
- Credit decisions are communicated through email handoffs.
- Customers must call the branch for updates.
- Loan agreements require in-person signature.
- There is no real-time SLA monitoring or complete audit trail.

This causes slow decision times, high processing cost, customer frustration, application abandonment, and regulatory reporting challenges.

---

## Project Objectives

The project aims to:

- Reduce average loan processing time from **12 days to under 24 hours**
- Eliminate unnecessary branch visits for standard applications
- Reduce manual data entry and operational errors
- Improve customer visibility through status tracking and automated notifications
- Automate eKYC, credit bureau, and affordability checks
- Provide digital loan offers and e-signature
- Integrate approved loans with Temenos T24
- Strengthen compliance through audit trails and FCA-ready reporting

---

## Project Scope

### In Scope

- Personal loan application process
- AS-IS process analysis
- TO-BE digital process design
- BPMN process modelling
- UML use case modelling
- Gap analysis
- Business requirements
- Functional requirements
- User stories and acceptance criteria
- Risk register
- Change management plan
- Jira backlog setup

### Out of Scope

- Mortgage lending
- Business loans
- Full software development
- Production deployment
- Real customer data processing
- Vendor procurement execution

---

## Key Deliverables

| Deliverable | Description |
|------------|-------------|
| Project Charter | Defines business case, scope, objectives, assumptions, constraints, and success measures |
| Stakeholder Register | Identifies stakeholders, influence, interest, communication needs, and responsibilities |
| AS-IS BPMN Diagram | Shows the current manual branch-based loan process |
| TO-BE BPMN Diagram | Shows the future digital loan origination process |
| Gap Analysis | Compares current capabilities against target digital capabilities |
| BRD | Defines business requirements and non-functional requirements |
| FRD | Defines functional requirements with Gherkin acceptance criteria |
| Jira Backlog | Contains epics and user stories for delivery planning |
| Risk Register | Identifies technical, regulatory, operational, people, and governance risks |
| Change Management Plan | Defines how affected teams will transition to the new digital process |
| UML Use Case Diagram | Shows system actors, use cases, and key relationships |

---

## Repository Structure

```text
novabanc-digital-loan-origination/
│
├── README.md
│
├── docs/
│   ├── 01_project_charter.md
│   ├── 02_stakeholder_register.md
│   ├── 03_BRD.md
│   ├── 04_FRD.md
│   ├── 05_gap_analysis.md
│   ├── 06_risk_register.md
│   └── 07_change_management_plan.md
│
├── diagrams/
│   ├── bpmn/
│   │   ├── loan_asis.bpmn
│   │   └── loan_tobe.bpmn
│   │
│   ├── uml/
│   │   └── use_case_diagram.puml
│   │
│   └── exports/
│       ├── loan_asis.png
│       ├── loan_tobe.png
│       └── use_case_diagram.png
│
├── jira/
│   ├── jira_epics.png
│   ├── jira_user_stories.png
│   └── backlog_screenshot.png
│
└── presentations/
    ├── asis-bpmn-final.png
    ├── tobe-bpmn-final.png
    └── portfolio-cover.png
```

---

## AS-IS Process Summary

The current AS-IS process is manual and branch dependent.

1. Customer visits branch.
2. Customer completes paper application form.
3. Loan Officer checks form completeness.
4. Loan Officer manually re-keys data into Temenos T24.
5. Customer provides physical supporting documents.
6. Loan Officer emails application to Credit Risk team.
7. Credit Risk team manually pulls credit report.
8. Credit Risk team manually assesses application.
9. Referred cases go to Senior Credit Manager.
10. Approved customers return to branch to sign paper agreement.
11. Loan is manually activated in Temenos T24.
12. Funds are disbursed the next business day.

**Average total time:** 12 days

---

## TO-BE Process Summary

The proposed TO-BE process is digital, automated, and customer-centred.

1. Customer visits NovaBanc website.
2. Customer completes online eligibility pre-check.
3. Customer completes 5-step application wizard.
4. Customer completes eKYC identity verification.
5. Customer grants Open Banking consent.
6. System validates completeness.
7. System retrieves credit bureau data via API.
8. System performs affordability assessment.
9. System applies lending policy rules.
10. Standard applications receive automated decision.
11. Referred applications go to Human Underwriter dashboard.
12. Customer views personalised offer.
13. Customer signs agreement digitally.
14. System activates loan in Temenos T24.
15. Funds are disbursed to customer account.

**Target total time:** under 24 hours

---

## Key Improvements

| Area | AS-IS | TO-BE |
|------|------|-------|
| Application channel | Branch only | Online portal |
| Form type | Paper | Digital wizard |
| Identity verification | Manual ID check | eKYC |
| Affordability | Manual review | Open Banking API |
| Credit bureau check | Manual pull | API retrieval |
| Decisioning | Manual | Automated rules engine |
| Customer updates | Phone calls | Real-time status tracking |
| Agreement signing | Branch paper signature | E-signature |
| Core banking update | Manual T24 entry | T24 API integration |
| Audit trail | Paper/email based | Immutable digital audit log |
| Average processing time | 12 days | Under 24 hours |

---

## Requirements Summary

### Business Requirements

The BRD defines business needs across:

- Customer application
- Identity and document verification
- Credit assessment and decisioning
- Decision and offer
- Tracking and communications
- Reporting and compliance

### Functional Requirements

The FRD defines functional behaviour across:

- Application submission
- eKYC and Open Banking
- Automated credit decisioning
- Underwriter workflow
- Digital offer and e-signature
- Core banking integration
- Compliance and audit
- Notifications and status tracking

Each module includes Gherkin-style acceptance criteria.

---

## Jira Backlog Summary

The Jira backlog includes 5 epics:

1. Loan Application Portal
2. Document Management
3. Credit Assessment Workflow
4. Approval and Offer
5. Compliance and Audit

And 8 initial user stories covering:

- Online loan application
- Digital identity verification
- Open Banking income verification
- Instant loan decision
- E-signature
- Application status tracking
- SLA monitoring
- Audit trail export

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Jira | Epics, user stories, backlog planning |
| Camunda Modeler | BPMN AS-IS and TO-BE process diagrams |
| PlantUML / draw.io | UML use case diagram |
| VS Code | Markdown documentation |
| GitHub | Portfolio repository and version control |

---

## Skills Demonstrated

- Business Analysis
- Requirements Engineering
- BRD and FRD Documentation
- BPMN Process Modelling
- UML Use Case Modelling
- Gap Analysis
- Stakeholder Analysis
- Jira Backlog Management
- User Stories and Acceptance Criteria
- Risk Analysis
- Change Management
- Digital Transformation
- Process Improvement
- Agile Documentation
- Compliance-Aware Solution Design
- Banking Domain Understanding

---

## Business Value

This transformation enables NovaBanc to:

- Compete with digital lenders
- Improve customer experience
- Reduce operational cost
- Reduce manual errors
- Improve regulatory auditability
- Increase application conversion
- Improve SLA visibility
- Support scalable loan processing

Projected improvements:

| Metric | Current | Target |
|--------|---------|--------|
| Average processing time | 12 days | Under 24 hours |
| Processing cost per application | £340 | £85 |
| Application conversion rate | 23% | 55% |
| Manual data entry steps | 3 | 0 |
| Branch visits required | 2 | 0 |
| Audit readiness | Manual | Digital export |

---

## Portfolio Note

This is a fictional business analysis portfolio project created to demonstrate practical skills in business process analysis, requirements documentation, stakeholder thinking, Agile backlog creation, BPMN, UML, risk management, and change management.

No real customer, banking, or confidential data is used.