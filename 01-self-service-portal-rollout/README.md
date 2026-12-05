# 01 · Self-Service IT Portal Rollout

> ⚠️ **Fictional case study.** Larkfield Community Health, its people and all figures are invented for portfolio purposes.

## 📌 Summary

| | |
| --- | --- |
| **Organisation** | Larkfield Community Health (fictional community health provider, ~3,200 staff across 18 sites) |
| **Project** | Launch a ServiceNow self-service portal and request catalogue to move routine IT requests off the phone line |
| **Method** | PRINCE2® 7, three management stages, ITIL 4 for service transition |
| **Duration** | 6 months (January to June 2026) |
| **Budget** | £84,000 (tolerance ±10%) |
| **Project manager** | Ilhaan Siyad (author) |
| **Outcome** | ✅ Delivered within budget tolerance, 3 weeks late after an approved exception; benefits on track at the 3-month review |

## 🎯 The problem

78% of IT contacts at Larkfield arrived by phone, including password resets, access requests and new starter set-ups that followed the same steps every time. Average wait at peak was 11 minutes, analysts spent most of the day on repetitive calls, and requests arrived without the details needed to complete them.

## 🚀 What the project delivered

- A ServiceNow self-service portal with Larkfield branding and single sign-on
- 12 catalogue items covering the most common requests (from 6 months of ticket data)
- 40 knowledge articles written in plain English
- Self-service password reset, rolled out to all staff
- Training for the service desk and 60 "digital champions" across the 18 sites
- A handover pack so the service desk could run the portal as business as usual

## 🗓️ Timeline

```mermaid
gantt
    title Larkfield self-service portal (fictional)
    dateFormat  YYYY-MM-DD
    axisFormat  %b
    section Stage 1 Initiation
    Project brief and approval        :done, s1, 2026-01-05, 2w
    Business case, PID and plan       :done, s2, after s1, 2w
    section Stage 2 Build and test
    Catalogue design workshops        :done, b1, 2026-02-02, 3w
    Portal build (supplier)           :done, b2, after b1, 6w
    Supplier SSO delay (exception)    :crit, done, b3, after b2, 3w
    User acceptance testing           :done, b4, after b3, 2w
    section Stage 3 Rollout and close
    Pilot at 3 sites                  :done, r1, after b4, 2w
    Trust-wide go-live                :milestone, done, r2, after r1, 0d
    Hypercare and handover            :done, r3, after r1, 2w
    End project report                :done, r4, after r3, 1w
```

## 📂 Project documents

| Stage | Document | What it shows |
| --- | --- | --- |
| Starting up | [Project brief](./01-starting-up/project-brief.md) | Background, objectives, scope, outline business case, project board |
| Initiation | [Business case](./02-initiation/business-case.md) | Options appraisal, costs, benefits, investment appraisal |
| Initiation | [Project initiation documentation (PID)](./02-initiation/project-initiation-documentation.md) | Approach, structure, tolerances, quality, risk, change and communications |
| Initiation | [Project plan](./02-initiation/project-plan.md) | Product breakdown, stages, milestones, resources |
| Delivery | [RAID log](./03-delivery/raid-log.md) | Risks, assumptions, issues and dependencies with owners |
| Delivery | [Highlight report, Stage 2](./03-delivery/highlight-report-stage-2.md) | RAG status, progress, budget, next steps |
| Delivery | [Exception report](./03-delivery/exception-report.md) | Supplier delay, options and the board's decision |
| Delivery | [Change log](./03-delivery/change-log.md) | Requests for change and how they were handled |
| Closing | [End project report](./04-closing/end-project-report.md) | Performance against the business case and tolerances |
| Closing | [Lessons report](./04-closing/lessons-report.md) | What went well, what didn't, what to repeat |
| Closing | [Benefits review plan](./04-closing/benefits-review-plan.md) | How and when benefits are measured after closure |

## 📈 Results (3 months after go-live)

| Measure | Baseline | Target | Result |
| --- | --- | --- | --- |
| Contacts by phone | 78% | 50% | 54% (on track) |
| Requests via portal | 0% | 30% | 33% ✅ |
| Peak wait time | 11 min | 5 min | 6 min (on track) |
| Requests returned for missing info | 22% | 5% | 4% ✅ |

## 💡 Key skills shown

`Business case` `Stakeholder engagement` `Supplier management` `Risk and issue management` `Exception management` `Change control` `Quality and UAT` `Service transition` `Benefits realisation`
