# AZ-305 — Designing Microsoft Azure Infrastructure Solutions

**Credential:** Microsoft Certified: Azure Solutions Architect Expert
**Prerequisite:** Microsoft Certified: Azure Administrator Associate (**AZ-104**) — see [`../az-104/`](../az-104/README.md)
**Required exam:** AZ-305 (passing score 700/1000)
**Skills measured as of:** 17 Apr 2026 update (Microsoft Learn study guide)

## Start here

| What | Where |
|------|-------|
| Progress dashboard (checkboxes, scores, error log) | [`../TRACKER.md`](../TRACKER.md) |
| 14-day study plan (31 Dec 2026 → 13 Jan 2027, exam 14 Jan) | [`AZ-305-14-Day-Study-Plan.md`](./AZ-305-14-Day-Study-Plan.md) |
| **125-question practice bank** (original exam-style, Case Study 1 & answer key) | [`practice/Question-Bank.md`](./practice/Question-Bank.md) · [`practice/Answer-Key.md`](./practice/Answer-Key.md) |
| **Exam patterns & traps** (how stems are written, qualifiers, distractors, case-study routine) | [`practice/Exam-Patterns.md`](./practice/Exam-Patterns.md) |
| **One-page cheat sheet** (decision matrices, numbers) | [`practice/Cheat-Sheet.md`](./practice/Cheat-Sheet.md) |
| Daily decision tables | [`./decision-tables/`](./decision-tables/) |
| AZ-104 prerequisite plan | [`../az-104/`](../az-104/README.md) |
| Existing Azure notes in this repo | [`../README.md`](../README.md) — logging/monitoring, landing zones, B2B/B2C, service principals, HA strategies, data factory |

## Exam weighting

| Domain | Weight |
|--------|--------|
| Design identity, governance, and monitoring solutions | 25–30% |
| Design data storage solutions | 20–25% |
| Design business continuity solutions | 15–20% |
| Design infrastructure solutions | 30–35% |

## Practice pack ([`practice/`](./practice/README.md))

| Resource | What it gives you | When |
|----------|-------------------|------|
| [Question-Bank.md](./practice/Question-Bank.md) | 125 original scenario questions in the real exam's style (Q1–Q28 identity/governance/monitoring, Q29–Q50 data, Q51–Q67 continuity, Q68–Q100 infrastructure, Q101–Q125 gap-fill, multi-format & Case Study 1) | Domain blocks after Days 4, 6, 7, 11; full timed 90-minute set (Q1–Q100) on Day 12; Q101–Q125 + misses on Day 13 |
| [Answer-Key.md](./practice/Answer-Key.md) | Correct answer, why it is right, why every distractor is wrong, and the "exam signal" to look for | Review immediately after each block |
| [Exam-Patterns.md](./practice/Exam-Patterns.md) | 5-step stem decode, qualifier decoder, 14 question archetypes, distractor taxonomy, case-study routine, timing | Read before first attempt; re-read Day 12 |
| [Cheat-Sheet.md](./practice/Cheat-Sheet.md) | Decision matrices, numbers/defaults, last-24-hours rapid-fire | Daily recall; last 48 hours |

> **Integrity note:** these 125 questions are **original** and validated against Microsoft Learn docs (Jan 2027) — they are not leaked live exam items (Microsoft's candidate agreement keeps real exam content confidential; "real question" dumps are unreliable and unsafe). The patterns are cross-checked across the official study guide and multiple public AZ-305 guides. See [`practice/README.md`](./practice/README.md).

## Decision tables

Each table is the one-page "rule set" for that day: the service choices, the tie-breakers, and the traps to recognize in scenario stems. Write your own additions at the bottom as you study.

| # | Table | Use on |
|---|-------|--------|
| 01 | [AWS → Azure translation](./decision-tables/01-aws-to-azure-translation.md) | Day 1 and ongoing |
| 02 | [Identity & authentication](./decision-tables/02-identity-authentication.md) | Day 2 |
| 03 | [Authorization & secrets](./decision-tables/03-authorization-secrets.md) | Day 3 |
| 04 | [Governance, logging & monitoring](./decision-tables/04-governance-monitoring.md) | Day 4 |
| 05 | [Relational data](./decision-tables/05-relational-data.md) | Day 5 |
| 06 | [Non-relational data & integration](./decision-tables/06-nonrelational-integration.md) | Day 6 |
| 07 | [Backup, DR & high availability](./decision-tables/07-bcdr.md) | Day 7 |
| 08 | [Compute](./decision-tables/08-compute.md) | Day 8 |
| 09 | [Application architecture](./decision-tables/09-application-architecture.md) | Day 9 |
| 10 | [Networking](./decision-tables/10-networking.md) | Day 10 |
| 11 | [Migrations (CAF)](./decision-tables/11-migrations.md) | Day 11 |

## Study rules that matter for this exam

1. Every stem has a constraint — underline cost, effort, latency, RTO/RPO, hybrid, compliance, existing skills, SLA before reading the options.
2. When two options are technically valid and the stem says **minimize administrative effort**, pick the managed/PaaS option.
3. When two options are valid and the stem says **minimize cost**, look for a tier, licensing or redundancy lever (DTU vs vCore, serverless auto-pause, Blob Cool/Archive, Azure Hybrid Benefit, Basic vs Standard tiers).
4. You are being tested on **recommending**, not clicking. If you can explain *why* one option beats another in one sentence, you know it well enough.

> Sources: Microsoft Learn AZ-305 study guide and certification page; Azure Architecture Center. Always confirm details against the official docs before exam day.
