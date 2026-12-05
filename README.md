<div align="center">

# 📋 Project Delivery Portfolio

**End-to-end digital project case studies, managed with PRINCE2® 7**

![PRINCE2 7](https://img.shields.io/badge/Method-PRINCE2%207-ff69b4?style=for-the-badge)
![ITIL 4](https://img.shields.io/badge/Service-ITIL%204-ff8fc7?style=for-the-badge)
![NHS Digital](https://img.shields.io/badge/Sector-Health%20%26%20care%20digital-ffa3d1?style=for-the-badge)

</div>

---

## 👋 About this portfolio

Each case study takes a digital project from the first idea to closure, with the full set of management products a project board would expect: business case, PID, plans, RAID log, highlight and exception reports, change control, an end project report, lessons and a benefits review plan.

The scenarios are built around the kind of change I deliver alongside in my day job as a Senior Service Desk Analyst in the NHS: ServiceNow, Microsoft 365, identity and access, and service transition into business as usual.

> ⚠️ **All case studies are fictional.** Organisations, people, figures and dates are invented for portfolio purposes. No real organisation's data is used.

## 🗂️ Case studies

| # | Project | Organisation (fictional) | Highlights | Status |
| --- | --- | --- | --- | --- |
| 01 | [Self-Service IT Portal Rollout](./01-self-service-portal-rollout) | Larkfield Community Health | 3 stages · 18 sites · supplier delay managed through an exception report · benefits tracked after closure | ✅ Closed |
| 02 | Shared Mailbox & Records Clean-up | *coming soon* | Information governance, retention, stakeholder sign-off | ⏳ Planned |

## 🧭 How each case study is organised

```
NN-project-name/
├── README.md                     Project summary, timeline and outcome
├── 01-starting-up/               Project brief
├── 02-initiation/                Business case, PID, project plan
├── 03-delivery/                  RAID log, highlight report, exception report, change log
└── 04-closing/                   End project report, lessons report, benefits review plan
```

## 🧩 PRINCE2 at a glance

```mermaid
flowchart LR
    SU[Starting up<br/>Project brief] --> IP[Initiating<br/>Business case · PID · Plan]
    IP --> CS[Controlling stages<br/>RAID · Highlight reports]
    CS --> MP[Managing delivery<br/>Work packages]
    MP --> CS
    CS --> SB[Stage boundaries<br/>Exception & stage plans]
    SB --> CS
    CS --> CP[Closing<br/>End project report · Lessons]
    DP{{Directing a project<br/>Project board decisions}} -.-> IP
    DP -.-> SB
    DP -.-> CP
    style SU fill:#ffe4f1,stroke:#ff69b4
    style IP fill:#ffe4f1,stroke:#ff69b4
    style CS fill:#ffc8e3,stroke:#ff69b4
    style MP fill:#ffe4f1,stroke:#ff69b4
    style SB fill:#ffe4f1,stroke:#ff69b4
    style CP fill:#ffc8e3,stroke:#ff69b4
    style DP fill:#fff0f6,stroke:#ff69b4
```

---

<div align="center">

Built by **Ilhaan Siyad** · [GitHub](https://github.com/ilhaansiyad) · [LinkedIn](https://www.linkedin.com/in/ilhaansiyad) · 🩷

</div>
