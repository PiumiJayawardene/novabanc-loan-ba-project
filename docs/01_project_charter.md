# Project Charter
## NovaBanc — Digital Loan Application Transformation

| Field | Detail |
|-------|--------|
| Project Title | Digital Transformation of Personal Loan Application Process |
| Project Sponsor | Chief Operating Officer — NovaBanc Plc |
| Business Analyst | Piumi Jayawardene |
| Project Manager | Piumi Jayawardene |
| Date Initiated | 10.05.2026 |
| Version | 1.0 — Approved |
| Classification | Internal — Confidential |

---

## 1. Executive Summary

NovaBanc currently processes all personal loan applications through a
paper-based, branch-dependent workflow. Customers must visit a branch,
complete paper forms, and wait up to 12 days for a lending decision.

The industry benchmark for digital loan decisioning is **48 hours**.
Competitors including Monzo, Starling, and Revolut offer instant-to-24-hour
decisions via mobile apps, resulting in NovaBanc losing an estimated
£4.2M in annual loan revenue to digital-first competitors.

This project will produce a complete business analysis and requirements
pack enabling NovaBanc to procure and implement a digital loan
origination platform.

---

## 2. Business Objectives

| # | Objective | Target | Measurement |
|---|-----------|--------|-------------|
| OBJ-01 | Reduce loan decision time | 12 days → 48 hours | System timestamp report |
| OBJ-02 | Enable fully digital application | 100% online capability | Feature delivery confirmation |
| OBJ-03 | Reduce processing cost per application | £340 → £85 | Finance cost report |
| OBJ-04 | Increase loan application conversion rate | 23% → 55% | CRM conversion report |
| OBJ-05 | Achieve FCA Open Banking compliance | Full compliance | Legal sign-off |
| OBJ-06 | Reduce manual data entry errors | 8.3% → <0.5% | QA audit report |

---

## 3. Scope

### In Scope
- Full AS-IS process documentation of current loan application workflow
- Stakeholder interviews and requirements workshops
- Gap analysis: current capability vs industry benchmark
- BPMN AS-IS and TO-BE process diagrams
- Business Requirements Document (BRD)
- Functional Requirements Document (FRD) with acceptance criteria
- UML use case and activity diagrams
- Full Jira product backlog (user stories with acceptance criteria)
- Risk register and mitigation plan
- Change management and training plan
- UAT sign-off criteria and test cases

### Out of Scope
- Software development (separate project)
- Infrastructure procurement
- Mortgage and business loan products (Phase 2)
- Branch network restructuring decisions
- HR decisions regarding branch staff

---

## 4. Success Criteria

The BA phase will be considered complete when:

1. All stakeholders have signed off the BRD (v1.0)
2. FRD has been reviewed and accepted by IT Architecture
3. Full Jira backlog (minimum 30 user stories) is groomed and prioritised
4. BPMN TO-BE diagram has been reviewed by the Process Owner
5. Risk register has been reviewed by the Risk & Compliance team
6. Change management plan has been approved by HR Director

---

## 5. Stakeholders

| ID | Name / Group | Role | Department | Influence | Interest | Attitude |
|----|-------------|------|------------|-----------|----------|----------|
| S01 | James Hartley | Project Sponsor / COO | Executive | Very High | High | Champion |
| S02 | Priya Nair | Head of Retail Lending | Business Owner | High | Very High | Supportive |
| S03 | Tom Fielding | IT Architecture Director | Technical Authority | High | High | Neutral |
| S04 | Loan Officers (22 staff) | Primary End Users | Retail Banking | Medium | Very High | Mixed |
| S05 | Credit Risk Team | Process Stakeholders | Risk | High | High | Cautious |
| S06 | Compliance Officer | Regulatory Sign-off | Legal & Compliance | High | Medium | Cautious |
| S07 | Finance Director | Budget Holder | Finance | Medium | Low | Neutral |
| S08 | Customers (External) | End Users | External | Low | Very High | Unknown |
| S09 | HR Director | Change Management | Human Resources | Medium | Medium | Neutral |

---

## 6. Assumptions

1. A SaaS loan origination platform will be procured (not custom-built)
2. Existing core banking system (Temenos T24) can support API integration
3. Credit bureau API (Experian / Equifax) is available for integration
4. Loan officers will be redeployed to relationship management, not made redundant
5. Legal review of GDPR and FCA requirements will run in parallel with BA phase
6. Customer identity verification will use Open Banking (FCA-regulated)

---

## 7. Constraints

| Constraint | Detail |
|------------|--------|
| Regulatory | All loan decisions must comply with FCA Consumer Duty regulations |
| Data | All customer data must be stored on UK-based servers |
| Timeline | BA phase must be completed within 6 weeks |
| Technology | Must integrate with existing Temenos T24 core banking system |
| Budget | Technology procurement budget capped at £280,000 |
| Operations | Cannot disrupt existing loan processing during transition |

---

## 8. High-Level Risk Summary

| Risk | Likelihood | Impact | Initial Response |
|------|------------|--------|-----------------|
| Staff resistance to digital workflow | High | High | Early engagement, champions programme |
| Integration complexity with Temenos T24 | Medium | Very High | IT architecture review in Week 1 |
| FCA regulatory approval delays | Low | Very High | Early compliance engagement |
| Scope creep into mortgage products | Medium | Medium | Strict change control process |

---

## 9. High-Level Timeline

| Phase | Weeks | Deliverable |
|-------|-------|-------------|
| Initiation | Week 1 | Project charter, stakeholder register |
| Discovery | Week 1–2 | AS-IS BPMN, stakeholder interviews |
| Analysis | Week 2–4 | Gap analysis, BRD, risk register |
| Design | Week 4–5 | TO-BE BPMN, FRD, user stories |
| Handoff | Week 6 | Complete BA pack, Jira backlog, sign-off |

---

## 10. Sign-Off

| Role | Name | Decision | Date |
|------|------|----------|------|
| COO / Sponsor | James Hartley | ☐ Approved | 20.05.2026 |
| Head of Retail Lending | Priya Nair | ☐ Approved | 20.05.2026 |
| IT Architecture Director | Tom Fielding | ☐ Approved | 20.05.2026 |
| Business Analyst | Piumi Jayawardene | ☐ Committed | 15.05.2026 |