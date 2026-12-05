# RAID Log

**Project:** Self-Service IT Portal Rollout · **Organisation:** Larkfield Community Health *(fictional)*
**Last updated:** 12 June 2026 (closure) · **Owner:** Ilhaan Siyad, Project Manager

Scoring: probability (P) × impact (I), each 1 to 5. A score of 15 or more is escalated to the Executive.

---

## 🔴 Risks

| ID | Risk (cause → event → effect) | P | I | Score | Response | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| R01 | Supplier has one SSO specialist → single sign-on configuration is delayed → go-live slips | 3 | 4 | 12 → **20** | **Reduce:** weekly supplier check-ins, SSO built first. Escalated when it materialised (see I02) | Tom Whitaker | ✅ Closed (became issue I02) |
| R02 | Smaller sites have weaker IT confidence → low portal adoption → benefits not achieved | 3 | 4 | 12 | **Reduce:** digital champions at every site, posters with QR codes, phone line kept open | Priya Raman | 🟡 Monitored through benefits review |
| R03 | Clinical pressures → staff not released for UAT → defects found after go-live | 3 | 3 | 9 | **Reduce:** UAT booked 6 weeks ahead, short 45-minute slots, testing at sites | Priya Raman | ✅ Closed |
| R04 | Catalogue forms ask for too much → staff abandon requests → phone calls continue | 2 | 4 | 8 | **Avoid:** forms limited to 6 questions, tested with real users | Ilhaan Siyad | ✅ Closed |
| R05 | Go-live clashes with a ServiceNow platform upgrade → instability at launch | 2 | 5 | 10 | **Avoid:** upgrade calendar checked with supplier, change freeze agreed | Tom Whitaker | ✅ Closed |
| R06 | Password reset enrolment is low → SSPR benefit not realised | 3 | 3 | 9 | **Reduce:** enrolment prompt at sign-in, champions help staff enrol | Ilhaan Siyad | 🟡 Monitored (71% enrolled at closure) |

## 🔵 Assumptions

| ID | Assumption | How validated | Result |
| --- | --- | --- | --- |
| A01 | Service Portal is included in the current ServiceNow licence | Written confirmation from supplier | ✅ Confirmed 22 Jan |
| A02 | Analysts can be backfilled one day a week | Agreed with Service Desk Manager | ✅ Confirmed |
| A03 | Pilot sites accept a 2-week pilot | Agreed at clinical managers' briefing | ✅ Confirmed |

## 🟠 Issues

| ID | Type | Issue | Impact | Action | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- |
| I01 | Request for change | Senior User asked for a "new starter" bundle item combining 3 requests | +£2,400, +3 days | Approved by Change Authority (CR02) | Ilhaan Siyad | ✅ Closed |
| I02 | Problem/concern | Supplier SSO specialist unavailable for 3 weeks | Forecast go-live 3 weeks late, beyond the ±2 week time tolerance | [Exception report](./exception-report.md) raised to board | Tom Whitaker | ✅ Closed (Option B approved) |
| I03 | Off-specification | 2 knowledge articles failed the plain English review | None if fixed before UAT | Rewritten and re-reviewed | Ilhaan Siyad | ✅ Closed |

## 🟢 Dependencies

| ID | Dependency | On | Needed by | Status |
| --- | --- | --- | --- | --- |
| D01 | Entra ID app registration for SSO | Identity team | Week 8 | ✅ Delivered week 7 |
| D02 | Digital CAB approval for go-live | Change Authority | Week 15 (re-planned week 18) | ✅ Approved 12 May |
| D03 | Intranet banner and launch comms | Communications team | Go-live minus 1 week | ✅ Delivered |
