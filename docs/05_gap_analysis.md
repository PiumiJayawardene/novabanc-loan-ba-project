# Gap Analysis
## NovaBanc Loan Application — AS-IS vs TO-BE
### Version 1.0 | Prepared by: Piumi Jayawardene | Date: 15 May 2026

---

## Executive Summary

Analysis of NovaBanc's current loan application process against industry
benchmarks and FCA Consumer Duty requirements identified **10 critical
capability gaps** across 5 domains. The current process takes an average
of **12 days** to reach a decision — against a digital benchmark of
**48 hours** — representing a **96% time gap**.

Addressing all Must-Have gaps is projected to:
- Reduce decision time by **93%** (12 days → 20 hours)
- Reduce processing cost per application by **75%** (£340 → £85)
- Increase conversion rate from **23% → 55%**
- Eliminate FCA compliance gaps related to audit trail and affordability

---

## Gap Analysis Matrix

| ID | Capability Area | AS-IS (Current State) | TO-BE (Target State) | Gap Severity | MoSCoW | Effort | Business Impact |
|----|----------------|----------------------|---------------------|-------------|--------|--------|-----------------|
| G01 | Application Channel | Branch only. Paper form. Customer must visit in person. | Online application portal. Mobile-responsive. Available 24/7. | CRITICAL | MUST | Medium | Very High — blocking all digital customers |
| G02 | Identity Verification | Manual — loan officer visually checks physical ID | Automated digital ID verification via API using Onfido or Yoti | HIGH | MUST | Medium | High — branch dependency eliminated |
| G03 | Document Submission | Physical originals only. Customer must physically deliver documents. | Secure document upload portal with automated completeness check. | CRITICAL | MUST | Medium | Very High — removes 3–5 day wait |
| G04 | Data Entry | Manual re-keying by loan officer. 45 minutes per application. 8.3% error rate. | Digital form auto-populates core banking system via API. Zero re-keying. | CRITICAL | MUST | High | Very High — eliminates cost and errors |
| G05 | Credit Assessment | Manual credit assessment through email handoff. No SLA monitoring. | Automated credit bureau API pull and rules-based decisioning engine. | CRITICAL | MUST | High | Very High — reduces 2–7 days to minutes |
| G06 | Affordability Check | Manual and inconsistent affordability assessment. | Automated Open Banking affordability check via FCA-regulated API. | HIGH | MUST | High | Very High — supports responsible lending |
| G07 | SLA Monitoring | No visibility of SLA breaches until after delays occur. | Real-time SLA dashboard with automated escalation. | HIGH | MUST | Low | High — prevents delays proactively |
| G08 | Application Status | Customer must call the branch to ask for updates. | Real-time status tracking portal with SMS/email notifications. | HIGH | SHOULD | Low | High — reduces inbound calls and improves experience |
| G09 | Loan Agreement | Customer must return to branch to sign paper agreement. | Digital loan agreement with e-signature. | HIGH | MUST | Low | High — removes abandonment risk |
| G10 | Audit Trail | Decision records exist mainly in emails and paper files. | Immutable, timestamped audit trail for every action. | CRITICAL | MUST | Low | Very High — strengthens regulatory compliance |

---

## Process Efficiency Analysis

| Metric | AS-IS | TO-BE Target | Improvement |
|--------|-------|-------------|-------------|
| Average decision time | 12 days | 20 hours | **-93%** |
| Processing cost per application | £340 | £85 | **-75%** |
| Manual data entry steps | 3 re-entries per application | 0 | **-100%** |
| Branch visits required | Minimum 2 | 0 | **-100%** |
| Application conversion rate | 23% | 55% | **+139%** |
| Document collection time | 3–5 days | Minutes | **-96%** |
| Loan officer time per application | Around 4 hours | Around 20 minutes | **-92%** |
| FCA audit readiness | Days of manual work | 2 clicks | **-97%** |
| Customer satisfaction | 42% survey score | 75%+ target | **+79%** |

---

## Root Cause Analysis — 5 Whys

**Core problem: Why does it take 12 days to approve a loan?**

1. **Why does it take 12 days?**  
   Because the process requires multiple physical hand-offs between the customer,
   branch staff, and credit risk team.

2. **Why are there long waiting times at each hand-off?**  
   Because information moves through paper documents, emails, and manual queues
   rather than a single digital workflow.

3. **Why is there no digital workflow?**  
   Because the current loan process depends on physical forms, physical documents,
   manual data entry, and manual credit assessment.

4. **Why is credit assessment still manual?**  
   Because NovaBanc does not currently integrate with credit bureau APIs,
   Open Banking affordability tools, or an automated lending rules engine.

5. **Why was the process not updated earlier?**  
   Because the legacy branch-based process was never formally reviewed against
   digital banking benchmarks or customer experience expectations.

**Root cause:** NovaBanc lacks a digital loan origination system, automated
credit decisioning, Open Banking integration, and structured SLA monitoring.

---

## MoSCoW Summary

| Priority | Count | Gap IDs |
|----------|-------|---------|
| **MUST** | 9 | G01, G02, G03, G04, G05, G06, G07, G09, G10 |
| **SHOULD** | 1 | G08 |
| **COULD** | 0 | — |
| **WON'T** | 0 | — |

All gaps are classified as MUST or SHOULD, showing that this is a fundamental
capability improvement programme rather than a minor enhancement.