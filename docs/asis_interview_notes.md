# AS-IS Process Discovery Notes
## Based on stakeholder interviews — Week 1

---

## Interview: Priya Nair, Head of Retail Lending (60 min)

**Current loan application steps (as described by Priya):**

1. Customer visits a branch and asks to apply for a personal loan
2. Loan officer gives customer a paper application form (4 pages)
3. Customer fills in the form at the branch or takes it home
4. If taken home — customer returns another day with completed form
5. Loan officer manually checks the form for completeness
6. If incomplete — customer is asked to come back again (avg +3 days)
7. Loan officer manually enters all form data into Temenos T24 core banking system
   (approx 45 minutes per application)
8. Loan officer requests supporting documents:
   - 3 months payslips (must be originals or certified copies)
   - 3 months bank statements (printed, not screenshots)
   - Proof of address (utility bill < 3 months old)
   - Photo ID (passport or driving licence)
9. Physical documents are filed in a paper folder
10. Loan officer submits to Credit Risk team via internal email
11. Credit Risk team manually pulls credit bureau report (Experian portal)
12. Credit Risk manually assesses application against lending criteria
    (2–3 days average if workload is low; up to 7 days if busy)
13. If more information needed — Credit Risk emails loan officer who calls customer
14. Credit Risk team makes decision: Approve / Decline / Refer to Senior
15. If Refer — Senior Credit Manager reviews (adds 1–3 days)
16. Decision is emailed to branch loan officer
17. Loan officer calls or writes to customer with decision
18. If approved — customer must return to branch to sign paper loan agreement
19. Loan officer manually activates the loan in Temenos T24
20. Funds disbursed to customer account (next business day)

**Total average time: 12 days**
**Record worst case: 31 days**
**Best case: 5 days (simple application, low workload week)**

---

## Key Pain Points Identified

| # | Pain Point | Who Raised It | Impact |
|---|-----------|--------------|--------|
| P01 | No digital channel — branch visit mandatory | Customer feedback | Lost applications to digital banks |
| P02 | Paper forms create re-keying into Temenos (45 min/application) | Loan Officers | High cost, error-prone |
| P03 | No status visibility for customers — they must call to ask | Customers | Poor experience, staff time wasted on status calls |
| P04 | Physical document requirement causes delays | Loan Officers | Applications stall waiting for original payslips |
| P05 | Credit Risk team is a bottleneck — no SLA monitoring | Priya Nair | Nobody knows breach is happening until it's too late |
| P06 | Manager referral has no SLA — sits in inbox for days | Credit Risk Team | Unpredictable decision time |
| P07 | No audit trail — decisions recorded informally in email | Compliance Officer | FCA compliance risk |
| P08 | Duplicate data entry — form → T24 → credit bureau portal | Loan Officers | 3 separate manual entries per application |
| P09 | Customer must return to branch to sign — abandonment risk | Loan Officers | Approx 12% of approved customers don't return |
| P10 | No automated affordability check — fully manual | Credit Risk Team | Inconsistent decisions, regulatory risk |