# Exception Report

**Project:** Self-Service IT Portal Rollout · **Organisation:** Larkfield Community Health *(fictional)*
**Date:** 27 March 2026 · **To:** Project board · **From:** Ilhaan Siyad, Project Manager

---

## 1. Exception

The project is forecast to exceed its **time tolerance of ±2 weeks**. Go-live is now forecast **3 weeks late** (22 May instead of 1 May).

## 2. Cause

The supplier's only single sign-on specialist is on unplanned leave for up to 3 weeks from 30 March. The supplier could not provide a replacement by the 26 March deadline (risk R01, now issue I02). Single sign-on must be working before user acceptance testing can start.

## 3. Consequences

| If nothing is done | Effect |
| --- | --- |
| Time | Go-live 3 weeks late |
| Cost | Backfill for UAT testers must be re-booked: about +£1,800 |
| Benefits | Benefits start 3 weeks later (≈ £3,500 of first-year benefit deferred) |
| Constraint | Go-live still falls well before the November winter freeze ✅ |

## 4. Options

| Option | Description | Time | Cost | Risk | Benefits |
| --- | --- | --- | --- | --- | --- |
| **A. Bring in a contractor** | Supplier hires an external SSO contractor | Go-live 1 week late (within tolerance) | +£7,500 (with changes already approved, this would breach the £8,400 cost tolerance) | 🟠 New person on our Entra tenant, needs security vetting (2 weeks), so a saving is not guaranteed | Earliest |
| **B. Re-plan around the delay** | Use the 3 weeks to finish catalogue items, knowledge and champion training; start UAT when the specialist returns | Go-live 3 weeks late | +£1,800 | 🟢 Low; work stays with people who know our setup | Deferred 3 weeks |
| **C. Go live without SSO** | Launch with separate portal passwords, add SSO later | On time | +£4,000 (rework) | 🔴 High; poor first impression, more password calls, against the business case | Reduced |

## 5. Recommendation

**Option B.** It keeps the risk low and the cost small, and the extra 3 weeks are used productively, with champion training brought forward so rollout can start faster once testing is complete. Option A's saving is uncertain because of vetting, and Option C would undermine adoption, which is the main driver of the business case.

## 6. Lessons

Single points of failure in a supplier team should be identified at initiation. See the [lessons report](../04-closing/lessons-report.md).

> ✅ **Board decision, 31 March 2026:** **Option B approved.** Project time tolerance reset to +3 weeks / −1 week. The Project Manager is to produce an updated stage plan by 3 April, and the supplier is to confirm a named backup SSO specialist for the rest of the contract.
