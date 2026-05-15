# Stakeholder Register
## NovaBanc Loan Digital Transformation — v1.0

---

## 1. Stakeholder Power / Interest Grid


```text
                HIGH INTEREST
                      │
KEEP SATISFIED        │      MANAGE CLOSELY
S07 (Finance)         │      S01 (COO)
                      │      S02 (Lending Head)
HIGH                  │      S03 (IT Director)
POWER   ──────────────┼──────────────────────
                      │      S05 (Credit Risk)
MONITOR               │      S06 (Compliance)
                      │
LOW                   │      KEEP INFORMED
POWER                 │      S04 (Loan Officers)
                      │      S08 (Customers)
                      │      S09 (HR)
                      │
                LOW INTEREST
```
---

## 2. Full Stakeholder Analysis

### S01 — James Hartley, COO

- **Role:** Project Sponsor. Ultimate accountability for project success.
- **What he needs:** Regular assurance project is on track and within budget. Early warning on risks. A compelling business case he can present to the Board.
- **Engagement:** Weekly 30-minute steering update. One-page RAG report every Friday.
- **Communication channel:** Email + monthly steering committee
- **Tone:** Executive — no jargon, focus on outcomes and financials

---

### S02 — Priya Nair, Head of Retail Lending

- **Role:** Business Process Owner. Closest to the current pain.
- **What she needs:** Confidence that the new process will work for her team. Involvement in TO-BE design. Clear articulation of what changes for her staff.
- **Engagement:** Bi-weekly working session. Review all BPMN diagrams before sign-off.
- **Communication channel:** Slack + formal review meetings
- **Tone:** Collaborative — she's the subject matter expert, treat her as co-designer

---

### S03 — Tom Fielding, IT Architecture Director

- **What he needs:** Technical requirements that are realistic for the existing technology landscape. API specifications. Non-functional requirements (security, performance, scalability).
- **Engagement:** Architecture review in Week 2 and Week 5.
- **Communication channel:** Confluence / technical documentation

---

### S04 — Loan Officers (22 staff)

- **Role:** Primary end users of the new system.
- **What they need:** To understand what's changing for them specifically. Reassurance about job security. Involvement in user testing.
- **Engagement:** 2 x group workshops. Anonymous survey on pain points. "Day in the life" walkthrough sessions.
- **Key concern to address:** "Will this system replace me?"
- **Answer:** No — you'll move from data entry to relationship management.

---

### S05 — Credit Risk Team

- **What they need:** Confidence that automated credit decisioning meets the bank's risk appetite. Ability to override automated decisions. Audit trail of every decision.
- **Engagement:** Risk review session in Week 3. Sign-off on credit decisioning rules before FRD is finalised.

---

### S06 — Compliance Officer (FCA)

- **What they needs:** Evidence that the new process meets FCA Consumer Duty regulations, GDPR, and Open Banking PSD2 requirements.
- **Engagement:** Monthly compliance review. All regulatory requirements flagged in BRD with compliance source reference.

---

## 3. RACI Matrix

| Activity | COO (S01) | Lending Head (S02) | IT Director (S03) | Loan Officers (S04) | Credit Risk (S05) | Compliance (S06) | BA ([You]) |
|----------|-----------|-------------------|-------------------|--------------------|------------------|------------------|-------------|
| Project charter sign-off | **A** | C | C | I | I | I | R |
| Stakeholder interviews | I | **A** | C | R | R | R | R |
| AS-IS BPMN review | C | **A** | I | C | C | I | R |
| BRD sign-off | **A** | C | C | I | C | C | R |
| FRD sign-off | C | C | **A** | I | C | C | R |
| Risk register review | C | I | I | I | **A** | C | R |
| Compliance review | I | I | I | I | C | **A** | R |
| Jira backlog grooming | I | C | C | I | I | I | **A**/R |
| TO-BE BPMN sign-off | C | **A** | C | C | C | C | R |
| UAT criteria | C | **A** | C | R | C | C | R |

**R** = Responsible · **A** = Accountable · **C** = Consulted · **I** = Informed