# 📊 Certification Tracker — Azure Solutions Architect Expert (AZ-305 + AZ-104)

**Goal:** Microsoft Certified: Azure Solutions Architect Expert — requires **AZ-305** *and* the **AZ-104** prerequisite (Azure Administrator Associate).

| Certification | Exam | Status | Target date | Score | Badge |
|---------------|------|--------|-------------|-------|-------|
| Azure Administrator Associate | AZ-104 | ☐ Not started · ☐ Studying · ☐ Booked · ☐ Passed | Fri 29 Jan 2027 | ___ / 1000 | ☐ |
| Azure Solutions Architect Expert | AZ-305 | ☐ Not started · ☐ Studying · ☐ Booked · ☐ Passed | Thu 14 Jan 2027 | ___ / 1000 | ☐ |
| **Azure Solutions Architect Expert** | both | ☐ Awarded | after both pass | — | ☐ |

> Tick progress by changing `- [ ]` to `- [x]` in this file (or in your fork). Keep scores and the error log up to date daily.
> **Sequence:** AZ-305 first (31 Dec → 14 Jan), then AZ-104 (15 Jan → 29 Jan). If AZ-104 is already held, skip its table and mark it Passed.

**Quick links:** [AZ-305 plan](./az-305/AZ-305-14-Day-Study-Plan.md) · [AZ-305 tables](./az-305/decision-tables/) · [AZ-305 practice pack](./az-305/practice/README.md) · [Question bank (100)](./az-305/practice/Question-Bank.md) · [Answer key](./az-305/practice/Answer-Key.md) · [Exam patterns](./az-305/practice/Exam-Patterns.md) · [Cheat sheet](./az-305/practice/Cheat-Sheet.md) · [AZ-104 plan](./az-104/AZ-104-14-Day-Study-Plan.md) · [AZ-104 tables](./az-104/decision-tables/)

---

## 1. AZ-305 — 14-day plan tracker (31 Dec 2026 → 13 Jan 2027 · exam Thu 14 Jan)

Legend: **Study** = read/learn the day's objectives · **Table** = fill in / recall the decision table from memory · **Lab** = hands-on · **Quiz** = checkpoint questions.

| Day | Date | Focus | Study | Table | Lab | Quiz | Score / target | Done |
|-----|------|-------|:-----:|:-----:|:---:|:----:|----------------|:----:|
| 1 | Thu 31 Dec | Baseline diagnostic · set up · AWS→Azure map | [ ] | [ ] | [ ] | [ ] | ___% baseline | [ ] |
| 2 | Fri 1 Jan | Identity 1 — Entra ID, hybrid identity, Conditional Access, managed identities | [ ] | [ ] | [ ] | [ ] | __/15 (12) | [ ] |
| 3 | Sat 2 Jan | Identity 2 — RBAC, PIM, on-prem access, Key Vault | [ ] | [ ] | [ ] | [ ] | __/15 (12) | [ ] |
| 4 | Sun 3 Jan | Governance, logging, monitoring · **D1 checkpoint** | [ ] | [ ] | [ ] | [ ] | __/30 (24) | [ ] |
| 5 | Mon 4 Jan | Relational data — SQL family, tiers, scale, protection | [ ] | [ ] | [ ] | [ ] | __/12 (10) | [ ] |
| 6 | Tue 5 Jan | Non-relational data + integration/analysis · **D2 checkpoint** | [ ] | [ ] | [ ] | [ ] | __/25 (20) | [ ] |
| 7 | Wed 6 Jan | Business continuity — backup, DR, HA · **D3 checkpoint** | [ ] | [ ] | [ ] | [ ] | __/20 (16) | [ ] |
| 8 | Thu 7 Jan | Compute — VM, containers, serverless, batch | [ ] | [ ] | [ ] | [ ] | __/15 (12) | [ ] |
| 9 | Fri 8 Jan | Application architecture — messaging, API, cache, config, deployment | [ ] | [ ] | [ ] | [ ] | __/15 (12) | [ ] |
| 10 | Sat 9 Jan | Networking — connectivity, security, load balancing | [ ] | [ ] | [ ] | [ ] | __/20 (16) | [ ] |
| 11 | Sun 10 Jan | Migrations (CAF) + **mixed 40-Q checkpoint (D4)** | [ ] | [ ] | [ ] | [ ] | __/40 (32) | [ ] |
| 12 | Mon 11 Jan | **Practice exam #1** (timed) + deep review | — | [ ] | — | [ ] | ___% (75) | [ ] |
| 13 | Tue 12 Jan | Weak-domain repair + **practice exam #2** | [ ] | [ ] | [ ] | [ ] | ___% (80–85) | [ ] |
| 14 | Wed 13 Jan | Light review, logistics, rest | [ ] | — | — | — | — | [ ] |
| 🎯 | **Thu 14 Jan** | **AZ-305 EXAM** | | | | | **Pass ≥700** | [ ] |

**AZ-305 decision-table mastery** (tick when you can reproduce the key choices from a blank page):

- [ ] 01 AWS → Azure translation
- [ ] 02 Identity & authentication
- [ ] 03 Authorization & secrets
- [ ] 04 Governance, logging & monitoring
- [ ] 05 Relational data
- [ ] 06 Non-relational data & integration
- [ ] 07 Backup, DR & high availability
- [ ] 08 Compute
- [ ] 09 Application architecture
- [ ] 10 Networking
- [ ] 11 Migrations (CAF)

**AZ-305 error log (practice exams / checkpoints):**

| Date | Domain | Stem constraint | My answer → correct answer | Why I missed it | Rule to remember |
|------|--------|-----------------|----------------------------|-----------------|------------------|
| | | | | | |
| | | | | | |
| | | | | | |

---

## 2. AZ-104 — 14-day plan tracker (15 Jan → 28 Jan 2027 · exam Fri 29 Jan)

| Day | Date | Focus | Study | Table | Lab | Quiz | Score / target | Done |
|-----|------|-------|:-----:|:-----:|:---:|:----:|----------------|:----:|
| 1 | Fri 15 Jan | Baseline · Entra users, groups, licenses, external users, SSPR | [ ] | [ ] | [ ] | [ ] | ___% · __/12 (10) | [ ] |
| 2 | Sat 16 Jan | RBAC, subscriptions/MGs, policy, locks, tags, cost · **D1 checkpoint** | [ ] | [ ] | [ ] | [ ] | __/25 (20) | [ ] |
| 3 | Sun 17 Jan | Storage accounts, access, redundancy, encryption, AzCopy | [ ] | [ ] | [ ] | [ ] | __/15 (12) | [ ] |
| 4 | Mon 18 Jan | Blob + Azure Files management · **D2 checkpoint** | [ ] | [ ] | [ ] | [ ] | __/20 (16) | [ ] |
| 5 | Tue 19 Jan | ARM templates + Bicep (interpret, modify, deploy, export/convert) | [ ] | [ ] | [ ] | [ ] | drills pass | [ ] |
| 6 | Wed 20 Jan | VMs/disks/availability · VMSS · ACR/ACI/Container Apps · App Service · **D3 checkpoint** | [ ] | [ ] | [ ] | [ ] | __/30 (24) | [ ] |
| 7 | Thu 21 Jan | VNets, peering, NSG/ASG, public IPs, UDR, DNS, Bastion | [ ] | [ ] | [ ] | [ ] | __/20 (16) | [ ] |
| 8 | Fri 22 Jan | Service/private endpoints, load balancing, Network Watcher · Azure Monitor, KQL, alerts | [ ] | [ ] | [ ] | [ ] | __/20 (16) | [ ] |
| 9 | Sat 23 Jan | Backup vault vs RSV, policies, restore, ASR failover · **D5 checkpoint** | [ ] | [ ] | [ ] | [ ] | __/25 (20) | [ ] |
| 10 | Sun 24 Jan | Hands-on speed drills + weak-domain repair + mixed 30 Q | [ ] | [ ] | [ ] | [ ] | __/30 (24) | [ ] |
| 11 | Mon 25 Jan | **Practice exam #1** (timed) + deep review | — | [ ] | — | [ ] | ___% (75) | [ ] |
| 12 | Tue 26 Jan | Repair two weakest domains + Bicep/CLI drills | [ ] | [ ] | [ ] | [ ] | 20 Q/domain | [ ] |
| 13 | Wed 27 Jan | **Practice exam #2** + reproduce tables from memory | [ ] | [ ] | [ ] | [ ] | ___% (80–85) | [ ] |
| 14 | Thu 28 Jan | Light review, logistics, rest | [ ] | — | — | — | — | [ ] |
| 🎯 | **Fri 29 Jan** | **AZ-104 EXAM** | | | | | **Pass ≥700** | [ ] |

**AZ-104 decision-table mastery:**

- [ ] 01 Identity & governance
- [ ] 02 Storage
- [ ] 03 Compute & ARM/Bicep
- [ ] 04 Virtual networking
- [ ] 05 Monitoring, backup & recovery

**AZ-104 error log:**

| Date | Domain | Key phrase in stem | My answer → correct answer | Miss type (knowledge / SKU / misread / mechanics) | Rule to remember |
|------|--------|--------------------|----------------------------|---------------------------------------------------|------------------|
| | | | | | |
| | | | | | |
| | | | | | |

---

## 3. Weekly review (fill in Sundays and after each practice exam)

| Date | Domains ≥80% | Domains <70% | Top 3 rules I keep missing | Plan change for next 3 days |
|------|--------------|--------------|----------------------------|-----------------------------|
| | | | | |
| | | | | |
| | | | | |

## 4. Day-10 hands-on drills (AZ-104) — tick when done without notes

- [ ] Resource group + Standard GPv2 storage account (ZRS, secure transfer, public access disabled) + container + blob upload via CLI
- [ ] VM with no public IP, SSH key, in a zone; data disk attached; NSG allows 443 only
- [ ] VNet with 2 subnets, peering to another VNet, UDR to an appliance, private DNS zone linked
- [ ] Contributor at RG scope to a group; CanNotDelete lock; budget with alert
- [ ] Standard App Service plan + app + staging slot + swap
- [ ] Log Analytics workspace + diagnostic setting + metric alert with action group

## 5. Exam-day checklist (both exams)

- [ ] Exam booked for the target date/time; calendar invite accepted
- [ ] Government/photo ID valid and matches registration name
- [ ] Test center route planned **or** online proctor system test passed (camera, mic, browser, quiet room)
- [ ] Internet/power backup plan (for online proctoring: hotspot + charged laptop)
- [ ] Error log and one-page defaults sheet reviewed the evening before (not cramming new topics)
- [ ] Sleep ≥7 h; light breakfast; arrive/log in early
- [ ] After the exam: record score in this tracker; if passed, update badge status

## 6. AZ-305 practice bank log — [100-question bank](./az-305/practice/Question-Bank.md) · [answer key](./az-305/practice/Answer-Key.md)

Answer closed-book first, then score and log every miss in the error log above.

| Attempt | Date | Questions | Score | Target | Weakest domain / Q numbers missed | Done |
|---------|------|-----------|-------|--------|------------------------------------|:----:|
| Domain block — Identity, governance & monitoring | | Q1–Q28 | __/28 | 22 (80%) | | [ ] |
| Domain block — Data storage | | Q29–Q50 | __/22 | 18 (80%) | | [ ] |
| Domain block — Business continuity | | Q51–Q67 | __/17 | 14 (80%) | | [ ] |
| Domain block — Infrastructure | | Q68–Q100 | __/33 | 26 (80%) | | [ ] |
| **Full timed set #1** (90 min, mixed, no notes) | | Q1–Q100 | __/100 (__%) | 75 | | [ ] |
| Misses retake (only wrong + guessed) | | Q___ | __/__ | 100% | | [ ] |
| **Full set #2** (fresh random order / remaining unseen) | | Q1–Q100 | __/100 (__%) | 85 | | [ ] |

**What to do with a miss:** write the stem's constraint, your answer, the correct answer, and the one rule you will apply next time in the AZ-305 error log (section 1). Re-test those questions 48 hours later.

## 7. Rules of the tracker

1. **A day is Done only when its Quiz is graded and the score is written.** A checked Study box with no score is not progress.
2. Any score below target → add the missed rules to the error log the same day and re-test them 48 hours later.
3. Below 70% on a full practice exam → replace the next new-topic block with targeted repair; do not move forward on a weak domain.
4. The score targets are floors, not ceilings: aim for ≥80% consistently before exam day.
