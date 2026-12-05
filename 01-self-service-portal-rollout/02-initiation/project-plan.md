# Project Plan

**Project:** Self-Service IT Portal Rollout · **Organisation:** Larkfield Community Health *(fictional)*
**Version:** 1.0 (baselined 30 January 2026) · **Author:** Ilhaan Siyad, Project Manager

---

## 1. Product breakdown structure

```mermaid
flowchart TB
    P["Self-service IT portal<br/>(final product)"]
    P --> A["Portal platform"]
    P --> B["Request catalogue"]
    P --> C["Knowledge content"]
    P --> D["People readiness"]
    P --> E["Service transition"]
    A --> A1["Branded portal"]
    A --> A2["Single sign-on"]
    A --> A3["Self-service password reset"]
    B --> B1["12 catalogue items"]
    B --> B2["Approval workflows"]
    C --> C1["40 knowledge articles"]
    C --> C2["Plain English review"]
    D --> D1["Service desk training"]
    D --> D2["60 digital champions"]
    D --> D3["Launch communications"]
    E --> E1["Support model and SLAs"]
    E --> E2["Handover pack"]
    E --> E3["Benefits review plan"]
    style P fill:#ffc8e3,stroke:#ff69b4,stroke-width:2px
```

## 2. Stages and milestones (baseline)

| Stage | Dates (baseline) | Key products | End-of-stage milestone |
| --- | --- | --- | --- |
| 1 · Initiation | 5 to 30 Jan | Project brief, business case, PID, this plan | PID baselined |
| 2 · Build and test | 2 Feb to 17 Apr | Catalogue designs, configured portal, SSO, SSPR, knowledge articles, UAT sign-off | UAT signed off |
| 3 · Rollout and close | 20 Apr to 22 May | Pilot, Trust-wide go-live, training, handover, end project report | Project closed |

## 3. Key dependencies

| Dependency | Type | Needed by |
| --- | --- | --- |
| Entra ID app registration for SSO (Identity team) | Internal | Week 8 |
| Supplier confirms Service Portal is in the licence | External | Initiation |
| Clinical staff released for UAT | Internal | Week 13 |
| Digital CAB approval for go-live | Internal | Week 15 |

## 4. Resources

| Resource | Effort |
| --- | --- |
| Project Manager | 0.5 FTE for 6 months |
| Service desk design team | 4 analysts × 1 day a week (backfilled) |
| Supplier (NowWorks Consulting, fictional) | Fixed-price work package, 2 consultants |
| Identity team | 5 days for SSO and SSPR |
| Digital champions | 2 hours training each, plus floor-walking at go-live |

## 5. Budget by stage

| Stage | Budget |
| --- | --- |
| 1 · Initiation | £4,000 |
| 2 · Build and test | £62,000 |
| 3 · Rollout and close | £18,000 |
| **Total** | **£84,000** (tolerance ±10%) |

## 6. Planning assumptions

- Service desk analysts can be backfilled for one day a week each
- No ServiceNow platform upgrade falls inside the project window
- Pilot sites accept a 2-week pilot before Trust-wide go-live

> 🔄 **Re-baselined 31 March 2026** after the approved [exception report](../03-delivery/exception-report.md): go-live moved from 1 May to 22 May; closure from 22 May to 12 June.
