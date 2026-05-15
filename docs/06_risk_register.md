# Risk Register
## NovaBanc Digital Loan Origination — v1.0
### 15 May 2026 | Prepared by: Piumi Jayawardene

---

## Scoring Guide

| Score | Likelihood | Score | Impact |
|-------|------------|-------|--------|
| 1 | Rare, less than 10% chance | 1 | Negligible |
| 2 | Unlikely, 10–30% chance | 2 | Minor |
| 3 | Possible, 30–60% chance | 3 | Moderate |
| 4 | Likely, 60–80% chance | 4 | Major |
| 5 | Almost Certain, more than 80% chance | 5 | Critical |

**Risk Score = Likelihood × Impact**

| Rating | Score Range | Action |
|--------|-------------|--------|
| 🔴 RED | 15–25 | Escalate to sponsor immediately |
| 🟡 AMBER | 8–14 | Active management required |
| 🟢 GREEN | 1–7 | Monitor |

---

## Risk Register

| ID | Risk Description | Category | L | I | Score | Rating | Owner | Mitigation Strategy | Contingency Plan | Status |
|----|-----------------|----------|---|---|-------|--------|-------|--------------------|------------------|--------|
| R01 | Temenos T24 core banking system may lack the API capability required for real-time loan activation. | Technical | 3 | 5 | 15 | 🔴 RED | Tom Fielding, IT Architecture Director | Complete IT architecture review in Week 1. Engage Temenos support early. Include API capability in vendor assessment. | Use batch processing fallback for loan activation while custom integration is scoped. | OPEN |
| R02 | Loan officers may resist the new digital workflow due to fear of role reduction or job replacement. | People | 4 | 4 | 16 | 🔴 RED | HR Director + Priya Nair | Launch early staff engagement, champions programme, and clear communication that roles will shift to relationship management. | Extend parallel running period and provide additional coaching for low-adoption teams. | OPEN |
| R03 | FCA regulatory review for automated credit decisioning may delay go-live. | Regulatory | 2 | 5 | 10 | 🟡 AMBER | Sarah Mitchell, Compliance Officer | Engage Compliance early. Prepare Consumer Duty impact assessment and audit evidence during BA phase. | Launch digital application first with manual underwriting until approval is confirmed. | OPEN |
| R04 | Open Banking provider API availability or data quality may be insufficient for reliable affordability assessment. | Technical | 3 | 4 | 12 | 🟡 AMBER | Tom Fielding | Evaluate multiple providers such as TrueLayer, Plaid, or Yapily. Require strong uptime SLA and UAT testing. | Offer manual payslip upload as a fallback route. | OPEN |
| R05 | Scope creep may occur if stakeholders request mortgages or business loans in Phase 1. | Governance | 4 | 3 | 12 | 🟡 AMBER | Piumi Jayawardene, Business Analyst | Maintain signed project charter and change control process. Require sponsor approval for scope changes. | Move approved additional scope to Phase 2 or re-baseline timeline and budget. | OPEN |
| R06 | eKYC provider may fail liveness checks too often, causing customer frustration and abandonment. | Technical / Customer | 2 | 4 | 8 | 🟡 AMBER | Head of Retail Lending | Test eKYC journey during UAT using different devices, lighting conditions, and user groups. | Provide manual verification or video verification fallback. | OPEN |
| R07 | Existing in-flight paper applications may be difficult to reconcile during transition. | Operational | 2 | 4 | 8 | 🟡 AMBER | Tom Fielding | Run old and new processes in parallel for a defined period. Maintain a cutover tracker for active cases. | Keep paper process available temporarily for in-flight cases only. | OPEN |
| R08 | GDPR breach may occur due to misconfigured storage, weak access controls, or API vulnerability. | Legal / Security | 1 | 5 | 5 | 🟢 GREEN | Sarah Mitchell, Compliance Officer | Complete DPIA, penetration testing, encryption validation, and access control review before go-live. | Activate incident response plan and notify ICO within required timeframe if applicable. | OPEN |
| R09 | E-signature provider outage may prevent customers from signing loan agreements. | Technical | 1 | 4 | 4 | 🟢 GREEN | IT Director | Monitor provider service status and agree SLA with vendor. | Provide temporary branch-signature or alternative e-signature fallback. | OPEN |
| R10 | Some customers may struggle with a digital-only journey due to digital literacy or accessibility needs. | Customer | 3 | 2 | 6 | 🟢 GREEN | Head of Retail Lending | Maintain assisted digital support, accessibility standards, and customer help guidance. | Provide telephone-assisted application and branch support for complex cases. | OPEN |

---

## Risk Summary

| Rating | Count | Key Risks |
|--------|-------|-----------|
| 🔴 RED | 2 | R01: T24 API capability, R02: Staff resistance |
| 🟡 AMBER | 5 | R03, R04, R05, R06, R07 |
| 🟢 GREEN | 3 | R08, R09, R10 |

---

## Immediate Actions Required

1. **R02 — Staff resistance**  
   Start the Digital Champions programme in Week 2 and communicate the role-change message clearly.

2. **R01 — Temenos T24 API capability**  
   Complete IT architecture review before finalising the FRD and TO-BE design.

3. **R03 — Regulatory approval delay**  
   Schedule early compliance review and prepare Consumer Duty evidence pack.

---

## Risk Review Cadence

| Review Activity | Frequency | Owner |
|----------------|-----------|-------|
| Full risk register review | Weekly during BA phase | Business Analyst |
| RED risk escalation | Immediate | Project Sponsor |
| Compliance risk review | Bi-weekly | Compliance Officer |
| Technical risk review | Weekly | IT Architecture Director |
| Change adoption risk review | Weekly during training period | HR Director |

---

## Sign-Off

| Role | Name | Decision | Date |
|------|------|----------|------|
| Project Sponsor / COO | James Hartley | ☐ Reviewed | 20 May 2026 |
| IT Architecture Director | Tom Fielding | ☐ Reviewed | 20 May 2026 |
| Compliance Officer | Sarah Mitchell | ☐ Reviewed | 20 May 2026 |
| Head of Retail Lending | Priya Nair | ☐ Reviewed | 20 May 2026 |
| Business Analyst | Piumi Jayawardene | ☐ Submitted | 15 May 2026 |