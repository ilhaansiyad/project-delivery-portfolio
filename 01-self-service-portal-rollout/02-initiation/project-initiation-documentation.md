# Project Initiation Documentation (PID)

**Project:** Self-Service IT Portal Rollout · **Organisation:** Larkfield Community Health *(fictional)*
**Version:** 1.0 (baselined) · **Date:** 30 January 2026 · **Author:** Ilhaan Siyad, Project Manager

---

## 1. Project definition

Background, objectives and scope are as in the [project brief](../01-starting-up/project-brief.md), with one refinement: the catalogue is fixed at **12 items**, chosen from 6 months of ticket data.

## 2. Project approach

- **Platform:** configure the existing ServiceNow instance (no new licences)
- **Delivery:** supplier builds against a fixed-price work package; Larkfield's service desk designs catalogue items and writes knowledge articles
- **Rollout:** pilot at 3 sites (one large, one medium, one small), then Trust-wide
- **Service transition:** ITIL 4 practices, with a formal handover to the service desk before closure

## 3. Business case

See the [business case](./business-case.md). Approved option: full self-service portal (£84,000).

## 4. Project management team structure

```mermaid
flowchart TB
    subgraph PB["Project board"]
        EX["Executive<br/>Dr Amara Okafor"]
        SU["Senior User<br/>Priya Raman"]
        SS["Senior Supplier<br/>Tom Whitaker"]
    end
    PA["Project Assurance<br/>Grace Mensah, PMO"] -.-> PB
    PB --> PM["Project Manager<br/>Ilhaan Siyad"]
    CA["Change Authority<br/>Digital CAB"] -.-> PM
    PM --> TM1["Team Manager (supplier)<br/>Daniel Brooks"]
    PM --> TM2["Service desk design team<br/>4 analysts"]
    PM --> CH["Digital champions<br/>60 across 18 sites"]
    style PB fill:#fff0f6,stroke:#ff69b4
    style PM fill:#ffc8e3,stroke:#ff69b4
```

## 5. Tolerances

| Area | Project tolerance | Stage tolerance | Escalate to |
| --- | --- | --- | --- |
| Time | ±2 weeks | ±1 week | Board (project) / Executive (stage) |
| Cost | ±10% (£8,400) | ±5% of stage budget | Board / Executive |
| Scope | Must-have catalogue items cannot be dropped | Could-have items may move to a later phase | Change Authority |
| Quality | Zero priority 1 defects at go-live | Same | Board |
| Benefits | Phone share must fall to at least 60% by month 3 | n/a | Executive |

## 6. Quality management approach

- **Acceptance criteria:** portal available 99.5% in business hours; each catalogue item completes end to end in UAT; knowledge articles reviewed by a clinical user for plain English
- **Quality methods:** design workshops, peer review of catalogue forms, user acceptance testing with 15 staff from 5 staff groups, accessibility check against WCAG 2.2 AA
- **Quality register:** kept in the project SharePoint site; every product signed off by its named reviewer

## 7. Risk management approach

- Risks scored on a 5×5 matrix (probability × impact); anything scoring 15 or more goes straight to the Executive
- Each risk has an owner and a response: avoid, reduce, transfer, accept or share
- Risks are reviewed weekly with the team and reported in each highlight report

## 8. Issue and change control approach

- Issues logged in the [RAID log](../03-delivery/raid-log.md) and classed as request for change, off-specification, or problem/concern
- Requests for change assessed for impact on time, cost, quality and benefits, then decided by the Change Authority (within £3,000) or the board (above £3,000). See the [change log](../03-delivery/change-log.md).

## 9. Communication management approach

| Audience | What they need | Channel | How often | Owner |
| --- | --- | --- | --- | --- |
| Project board | Progress, RAG, decisions needed | Highlight report | Fortnightly | Project Manager |
| Service desk | Design, training, go-live readiness | Team huddle + Teams channel | Weekly | Project Manager |
| Clinical managers | What's changing and when, staff time needed | Email + managers' briefing | Monthly | Senior User |
| All staff | How to use the portal | Intranet, screensavers, posters | Launch + 2 reminders | Comms team |
| Digital champions | Training, FAQs, feedback route | Teams community | Weekly during rollout | Project Manager |

## 10. Project controls

- Three management stages: **Initiation**, **Build and test**, **Rollout and close**
- Stage boundary reviews with updated business case, plan and RAID log
- Fortnightly highlight reports; exception reports if a tolerance is forecast to be exceeded

## 11. Tailoring

PRINCE2 is tailored to a medium-sized internal project: the project brief and PID are kept short, the quality register and RAID log live in SharePoint lists, and work packages with the supplier mirror the contract schedule.

> ✅ **Board decision, 30 January 2026:** PID baselined. Stage 2 (Build and test) authorised.
