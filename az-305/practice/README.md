# AZ-305 Practice Pack — 125 Questions, Case Study, Answer Key, Patterns & Cheat Sheet

This folder is the practice arm of the [AZ-305 14-day plan](../AZ-305-14-Day-Study-Plan.md). Everything here is aligned to **Exam AZ-305: Designing Microsoft Azure Infrastructure Solutions** (skills measured as of the **17 Apr 2026** update).

## What's inside

| File | What it is | When to use it |
|------|-----------|----------------|
| **[Question-Bank.md](./Question-Bank.md)** | **125 original exam-style questions** (Q1–Q100 Core Bank + Q101–Q125 Gap-Fill, Multi-Format & Case Study) | After each domain's study day, then as full timed sets |
| **[Answer-Key.md](./Answer-Key.md)** | Correct answer, why it is right, why each distractor is wrong, and the **exam signal** to recognize next time | Immediately after each block; log misses in [`../../TRACKER.md`](../../TRACKER.md) |
| **[Exam-Patterns.md](./Exam-Patterns.md)** | The recurring question archetypes, qualifier words, distractor construction, case-study and timing strategy | Read **before** your first attempt; re-read on Day 12 |
| **[Cheat-Sheet.md](./Cheat-Sheet.md)** | One-page decision matrices, numbers, and traps for all four domains | Daily recall; last 48 hours before the exam |

## Important: are these "real" exam questions?

**No — and you should not study leaked "real" questions.** Microsoft's candidate agreement makes live exam content confidential. Dump sites that claim to sell actual questions are copyright-problematic, frequently outdated, and teach wrong answers. What is in this pack instead:

- **125 original questions written in the real exam's style** — scenario-first, four plausible Azure options, one constraint that decides the answer — distributed in the published domain weights (Q1–Q100 core bank + Q101–Q125 gap-fill, multi-format & Case Study 1).
- **Patterns and qualifiers** cross-checked against multiple public AZ-305 study guides and the official Microsoft Learn study guide.
- **Every technical fact validated against Microsoft Learn documentation** (December 2026). Product names and limits change — when in doubt, the Microsoft Learn doc wins.

This gives you what the exam actually tests (decision-making under constraints) without relying on stolen content.

## Question distribution

| Domain | Weight | Questions | Count |
|--------|--------|-----------|-------|
| Design identity, governance, and monitoring solutions | 25–30% | Q1–Q28 | 28 |
| Design data storage solutions | 20–25% | Q29–Q50 | 22 |
| Design business continuity solutions | 15–20% | Q51–Q67 | 17 |
| Design infrastructure solutions | 30–35% | Q68–Q100 | 33 |
| Gap-fill, multi-format & Case Study 1 (all domains) | Mixed | Q101–Q125 | 25 |
| **Total** | | **Q1–Q125** | **125** |

## How to plug this into the 14-day plan

| Study day | Topic | Questions to answer (closed-book) | Target |
|-----------|-------|-----------------------------------|--------|
| Day 4 | Identity, governance, monitoring | Q1–Q28 | ≥ 22/28 (80%) |
| Day 6 | Data storage | Q29–Q50 | ≥ 18/22 (80%) |
| Day 7 | Business continuity | Q51–Q67 | ≥ 14/17 (80%) |
| Day 11 | Infrastructure | Q68–Q100 | ≥ 26/33 (80%) |
| Day 12 | Practice exam #1 | Q1–Q100 in **90 minutes**, mixed, no notes | ≥ 75% |
| Day 13 | Repair + practice exam #2 | All missed/guessed items + **Q101–Q125** (gap-fill, multi-select, Yes/No, ordering & Case Study 1) | ≥ 85% on the retry + gap-fill set |

**Recommended test conditions:** 100 questions in 90 minutes (about 54 seconds each; case studies take longer, short ones less). No notes, no searching. Mark guesses with "G" in your error log — a lucky guess is a gap.

## Scoring and review

- **1 point per question.** Record only the first attempt in [`../../TRACKER.md`](../../TRACKER.md).
- **Any score below 80% in a domain** → re-read that domain's [decision table](../decision-tables/) and answer key explanations the same day.
- **Below 70% in a domain** → do not take another full set until you have repaired that domain; re-test with its questions 48 hours later.
- For every wrong or guessed answer, write: *stem constraint → my answer → correct answer → the rule I will use next time.*
- Aim to reach **85%+ on a fresh pass** before exam day; memorizing question numbers is not the goal — recognizing the **exam signal** is.

## Sources used for patterns and validation

Exam scope and facts:
- Microsoft Learn — [Study guide for Exam AZ-305](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305) (skills measured as of 17 Apr 2026) and the [AZ-305 exam page](https://learn.microsoft.com/en-us/credentials/certifications/exams/az-305).
- Microsoft Learn product documentation for each service referenced in the explanations (identity, SQL, storage, backup, networking, compute, governance).
- Microsoft Learn — [Exam Readiness Zone: Preparing for AZ-305](https://learn.microsoft.com/en-us/shows/exam-readiness-zone/) and the Azure Architecture Center.

Public pattern cross-checks (used for question archetypes, qualifier words, and distractor patterns — **not** copied as questions):
- ExamCert — *AZ-305 Case Study Questions: How to Read and Answer Them* (case-study decode routine, qualifier words, distractor taxonomy).
- PrepKiwi — AZ-305 sample questions (original-question examples showing scenario style).
- ComputingForGeeks — AZ-305 practice questions (domain coverage and explanation style).
- PassCertFree — AZ-305 question patterns (qualifier wording).
- AzureCertPrep — AZ-305 exam tips (question types, case-study strategy).
- Other public sample sets reviewed for topic coverage (CertArea, PractiseExam, DailyDebian). Their questions were not copied.

## Version

- Written and validated: **31 Dec 2026**; gap-fill, 2026/2027 service updates, multi-format items & Case Study 1 added **2 Jan 2027**.
- Scope: AZ-305, skills measured as of 17 Apr 2026.
- Companion: AZ-104 practice coverage is folded into the [AZ-104 decision tables](../../az-104/decision-tables/) — a separate AZ-104 bank can be added the same way if needed.
