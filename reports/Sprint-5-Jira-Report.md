# Sprint 5 Jira Report

**Jira Project:** Software Engineering (Financial Planner)
**Jira Link:** https://team3csci675.atlassian.net/jira/software/projects/SCRUM/boards/1
**Sprint:** SCRUM Sprint 5 (4 Nov – 24 Nov 2026, code freeze 24 Nov; final demo 1 Dec)
**Sprint Goal:** Every piece of data is stored once, money is stored as whole cents, and nothing is ever thrown away: expired data moves to a locked archive and the live database is backed up daily.

The goal came straight from the professor's feedback at the Sprint 4 demo: remove duplicate places data is held, store money in pennies, move data to a separate store instead of purging it, and set up backups through Firebase.

---

## Sprint Commitment vs Delivery

| Metric | Count |
|---|---|
| Issues committed at sprint start | 28 (SCRUM-144 – 171) |
| Issues completed | 23 |
| Issues not completed | 5 (SCRUM-161, 162, 163, 164, 169) |
| Issues added mid-sprint | 0 |

The 28 issues are 23 new ones from the Sprint 5 plan plus 5 carried over from Sprint 4, which were re-created in Sprint 5 under new keys: the emulator walkthrough (old SCRUM-128, now SCRUM-160), the three Gemini AI issues (old 129 – 131, now 161 – 163) and shared merchant memory (old 133, now 164).

---

## Issue Breakdown by Type

| Type | To Do | In Progress | Done |
|---|---|---|---|
| Story | 0 | 0 | 7 |
| Task | 5 | 0 | 16 |
| Bug | 0 | 0 | 0 |

| Epic | Issues | Done |
|---|---|---|
| Single Source of Truth | 3 (SCRUM-144 – 146) | 3 |
| Money in Cents | 6 (SCRUM-147 – 152) | 6 |
| Archive and Backup | 8 (SCRUM-153 – 160) | 8 |
| Smarter Categorization | 4 (SCRUM-161 – 164) | 0 |
| Bank Accounts | 5 (SCRUM-165 – 169) | 4 |
| Release Readiness | 2 (SCRUM-170, 171) | 2 |

---

## Per-Student Work Allocation

| Student | Issues Assigned | Issues Completed | Story Points Completed |
|---|---|---|---|
| ZS (Zachary Sheppard) | 15 | 11 | 21 of 30 |
| TP (Tyler Petersen) | 13 | 12 | 29 of 32 |

- **ZS:** duplication audit (SCRUM-144), import records stop copying their transactions (145), contracts in whole cents (147), import pipeline saves cents (149), archive and backup plan (153), locked archive collections (154), purge moves expired data to the archive (155), daily backups through Firebase (158), emulator walkthrough of the full lifecycle (160), accounts schema with userId (165) and the final demo script (171).
- **TP:** removed the other duplicates (SCRUM-146), budgets in cents (148), manual transactions and dashboard in cents (150), migration of existing amounts to cents (151), rules that require whole cents (152), archive tests (156), admin restore script (157), backup restore runbook (159), import files statements under the right account (166), accounts on the web app (167), merchant name fixes from the bug bash (168) and the code freeze bug bash (170).
- **Not completed:** ZS: the Gemini AI issues (SCRUM-161 – 163) and clearer import errors and AI consent wording (169). TP: shared merchant memory (164).

---

## Estimation & Accuracy

| Metric | Value |
|---|---|
| Total story points committed | 62 (ZS 30, TP 32) |
| Total story points completed | 50 (ZS 21, TP 29) |
| Completion % | 81% (50 / 62) |

Every issue was estimated at 1–3 points. The 12 points not completed are the 7-point Gemini chain, shared merchant memory (3) and SCRUM-169 (2). None of them belong to the three epics that came from the professor's feedback, and those epics were finished in full.

---

## Workflow Discipline

- [x] Issues moved through workflow states (To Do → In Progress → Done). Issues were moved to In Progress when their branch was started and to Done after the PR merged.
- [x] Issues closed only after acceptance criteria met. Each issue went to Done only after its PR was reviewed and merged by the other student and the change was deployed (backend and web app) and checked on the live project.
- [x] Sprint completed/closed in Jira. The unfinished issues were moved to the backlog.

---

## Blockers & Scope Changes

- **Major blockers:**
  - The nightly Firestore export (backups) needed a new IAM role (Cloud Datastore Import Export Admin) on the Cloud Functions service account before it could run.
  - The one-time cleanup and migration scripts needed admin credentials on the laptop. We used a temporary service account key kept outside the repo and deleted it afterwards.
  - Review was the bottleneck: most branches were stacked on each other, so they had to be merged in order, and the PRs all landed in the last few days before the freeze.
  - Jira: issues marked Done before the sprint was started dropped out of the sprint view and had to be set back to Sprint 5 in bulk.
- **Scope changes:**
  - The mobile app was held out of Sprint 5 so the sprint could focus on the professor's feedback.
  - "Move to a separate database" was done as admin-only `archive_*` collections in the same database, and backups use the free Firestore export to Storage. Both keep the project at $0; a second database and paid backups would be billed.
  - Money in cents was applied everywhere (transactions as well as budgets), so totals never mix dollars and cents.
  - The bug bash's per-user bank accounts issue from Sprint 4 became the Bank Accounts epic.
- **Why work spilled over:** the team decided not to finish the Gemini AI chain (SCRUM-161 – 163), since the free keyword rules and merchant memory already categorize about 97% of test statements, and moved it to the backlog. Shared merchant memory (164) ran out of time, and SCRUM-169 was paused at the code freeze.

---

## Jira Evidence Links

- **Sprint report link:** https://team3csci675.atlassian.net/jira/software/projects/SCRUM/boards/1/reports/sprint-retrospective (choose SCRUM Sprint 5)
- **Backlog link:** https://team3csci675.atlassian.net/jira/software/projects/SCRUM/boards/1/backlog
- **Board link (filtered to sprint):** https://team3csci675.atlassian.net/issues/?jql=project%20%3D%20SCRUM%20AND%20sprint%20%3D%20%22SCRUM%20Sprint%205%22%20ORDER%20BY%20status
