# AZ-104 — Microsoft Azure Administrator (Azure Administrator Associate)

**Credential:** Microsoft Certified: Azure Administrator Associate
**Status in the Expert path:** **Required prerequisite** — the Azure Solutions Architect Expert badge requires both this certification and AZ-305.
**Exam:** AZ-104 (passing score 700/1000)
**Skills measured as of:** 23 Nov 2026 update (Microsoft Learn study guide)

> Already hold AZ-104? Skip this folder and go to [`../az-305/`](../az-305/README.md).

## Start here

| What | Where |
|------|-------|
| Progress dashboard (checkboxes, scores, error log) | [`../TRACKER.md`](../TRACKER.md) |
| 14-day study plan (suggested 15–28 Jan 2027, exam 29 Jan) | [`AZ-104-14-Day-Study-Plan.md`](./AZ-104-14-Day-Study-Plan.md) |
| **65-question practice bank** (original exam-style, with Case Study & answer key) | [`practice/Question-Bank.md`](./practice/Question-Bank.md) · [`practice/Answer-Key.md`](./practice/Answer-Key.md) |
| **Exam patterns & admin cheat sheet** | [`practice/Exam-Patterns.md`](./practice/Exam-Patterns.md) · [`practice/Cheat-Sheet.md`](./practice/Cheat-Sheet.md) |
| AZ-305 plan (first in the sequence) | [`../az-305/AZ-305-14-Day-Study-Plan.md`](../az-305/AZ-305-14-Day-Study-Plan.md) |
| AZ-305 decision tables (many apply here too) | [`../az-305/decision-tables/`](../az-305/decision-tables/) |

## How the two exams fit together

```
Microsoft Certified: Azure Administrator Associate (AZ-104)  ─┐
                                                              ├─►  Microsoft Certified: Azure Solutions Architect Expert
Pass AZ-305: Designing Microsoft Azure Infrastructure Solutions ┘
```

- You must earn the **Azure Administrator Associate** certification **and** pass AZ-305. Passing AZ-305 alone does not award the Expert badge.
- Recommended order for this plan: **AZ-305 on 14 Jan 2027 → AZ-104 on 29 Jan 2027** (AZ-305 study starts 31 Dec 2026). If you'd rather reverse the order, swap the dates in both plans.
- Don't study both at once unless you have 4+ hours a day — the domains overlap (identity, storage, networking, monitoring) but the question style is different: AZ-305 = *recommend the design*; AZ-104 = *configure / implement / troubleshoot*.

## Exam weighting

| Domain | Weight |
|--------|--------|
| Manage Azure identities and governance | 20–25% |
| Implement and manage storage | 15–20% |
| Deploy and manage Azure compute resources | 20–25% |
| Implement and manage virtual networking | 15–20% |
| Monitor and maintain Azure resources | 10–15% |

## Decision tables

| # | Table | Use on |
|---|-------|--------|
| 01 | [Identity & governance](./decision-tables/01-identity-governance.md) | Days 1–2 |
| 02 | [Storage](./decision-tables/02-storage.md) | Days 3–4 |
| 03 | [Compute & ARM/Bicep](./decision-tables/03-compute.md) | Days 5–6 |
| 04 | [Virtual networking](./decision-tables/04-networking.md) | Days 7–8 |
| 05 | [Monitoring, backup & recovery](./decision-tables/05-monitor-backup.md) | Days 8–9 |

## What makes AZ-104 different from AZ-305

1. **Defaults and SKUs are the question.** Know what a service does out of the box and which tier unlocks a feature (e.g., deployment slots require Standard App Service plan or higher; private endpoints on ACR require Premium; ZRS support differs by storage type).
2. **Portal/CLI mechanics count.** You'll be asked which settings to configure, in what order, and which command/tool to use.
3. **ARM/Bicep is examinable.** Be able to read a template and say what it deploys and which parameter type fits.
4. **Troubleshooting tools are examinable.** Effective security rules, IP flow verify, next hop, connection troubleshoot/monitor, Backup job errors, alert not firing.

> Sources: Microsoft Learn AZ-104 study guide and certification page; product documentation. Verify every SKU/limit against current docs before exam day.
