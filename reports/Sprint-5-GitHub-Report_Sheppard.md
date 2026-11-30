# Sprint 5 GitHub Report — Zachary Sheppard

**Sprint:** SCRUM Sprint 5 (4 Nov – 24 Nov 2026, code freeze 24 Nov)
**GitHub username:** zsheppard78

**Repository URLs** (all under https://github.com/Budgetly-Project-Structure/):
- Web app: [budgetly_web_customer](https://github.com/Budgetly-Project-Structure/budgetly_web_customer)
- Backend (Cloud Functions and security rules): [budgetly_backend_nodejs](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs)
- Data schemas: [budgetly_contracts](https://github.com/Budgetly-Project-Structure/budgetly_contracts)
- Docs and reports: [budgetly_assets](https://github.com/Budgetly-Project-Structure/budgetly_assets)
- [budgetly_web_dash](https://github.com/Budgetly-Project-Structure/budgetly_web_dash): no PRs this sprint

---

## Pull Requests Authored by Me (Merged During Sprint)

Query used: `is:pr is:merged author:zsheppard78 merged:2026-11-04..2026-11-24` (run in each repo; data pulled from the GitHub REST API `pulls?state=closed` and `pulls/{n}/reviews`, merger cross-checked against the merge commits on `main`).

Titles are the PR titles. Where a title was the default branch name, the ticket is added from the commit subject. My PR titles use the Sprint 5 plan number ("Sprint 5 #N"); the Jira key is in the Jira column of the contribution summary below. Reviewers: "Approved" means a formal GitHub approval on the PR. "No formal review (merged by X)" means my teammate merged it without leaving an approval. No PRs were closed without merging in the sprint window.

### budgetly_backend_nodejs

| # | PR Title | Link | Author | Reviewers | Merge Date |
|---|---|---|---|---|---|
| 37 | Sprint 5 #2: Import records stop copying their transactions | [PR #37](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/37) | zsheppard78 | tylerpetersen1 (Approved) | Nov 22, 2026 |
| 38 | Feature/sprint5 06 import cents (Sprint 5 #6: Import pipeline saves transaction amounts in cents) | [PR #38](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/38) | zsheppard78 | tylerpetersen1 (Approved) | Nov 22, 2026 |
| 39 | Feature/sprint5 11 archive collections (Sprint 5 #11: Locked archive collections and storage folders) | [PR #39](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/39) | zsheppard78 | tylerpetersen1 (Approved) | Nov 22, 2026 |
| 40 | Feature/sprint5 15 daily backups (Sprint 5 #15: Daily Firestore backups in the existing purge job) | [PR #40](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/40) | zsheppard78 | tylerpetersen1 (Approved) | Nov 22, 2026 |
| 48 | Sprint 5 #12: Purge moves expired data to the archive | [PR #48](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/48) | zsheppard78 | tylerpetersen1 (Approved) | Nov 23, 2026 |

### budgetly_web_customer

| # | PR Title | Link | Author | Reviewers | Merge Date |
|---|---|---|---|---|---|
| 50 | Sprint 5 #2: Import page counts transactions instead of reading a stored copy | [PR #50](https://github.com/Budgetly-Project-Structure/budgetly_web_customer/pull/50) | zsheppard78 | No formal review (merged by tylerpetersen1) | Nov 23, 2026 |
| 55 | Sprint 5 #12: Recently deleted says how long you can restore | [PR #55](https://github.com/Budgetly-Project-Structure/budgetly_web_customer/pull/55) | zsheppard78 | tylerpetersen1 (Approved) | Nov 23, 2026 |

### budgetly_contracts

| # | PR Title | Link | Author | Reviewers | Merge Date |
|---|---|---|---|---|---|
| 5 | Sprint 5 #2: Statement schema no longer stores copied fields | [PR #5](https://github.com/Budgetly-Project-Structure/budgetly_contracts/pull/5) | zsheppard78 | No formal review (merged by tylerpetersen1) | Nov 22, 2026 |
| 6 | Feature/sprint5 04 money cents (Sprint 5 #4: Contracts store money as whole cents) | [PR #6](https://github.com/Budgetly-Project-Structure/budgetly_contracts/pull/6) | zsheppard78 | No formal review (merged by tylerpetersen1) | Nov 22, 2026 |
| 7 | Feature/sprint5 17 accounts schema (Sprint 5 #17: Accounts schema with userId) | [PR #7](https://github.com/Budgetly-Project-Structure/budgetly_contracts/pull/7) | zsheppard78 | No formal review (merged by tylerpetersen1) | Nov 22, 2026 |

### budgetly_assets

| # | PR Title | Link | Author | Reviewers | Merge Date |
|---|---|---|---|---|---|
| 9 | Sprint 5 #1: Audit of duplicated data | [PR #9](https://github.com/Budgetly-Project-Structure/budgetly_assets/pull/9) | zsheppard78 | No formal review (merged by tylerpetersen1) | Nov 22, 2026 |
| 10 | Sprint 5 #10: Document the archive and backup plan | [PR #10](https://github.com/Budgetly-Project-Structure/budgetly_assets/pull/10) | zsheppard78 | No formal review (merged by tylerpetersen1) | Nov 22, 2026 |

**Totals:** 12 PRs authored and merged (5 backend, 2 web, 3 contracts, 2 assets). All 12 were merged by my teammate and none were self-merged, the same as Sprint 4. 6 of the 12 have a formal GitHub approval (every backend PR plus web #55). The other 6 were merged by tylerpetersen1 without an approval being recorded.

**PRs I reviewed and merged for my teammate:** all 16 of Tyler's Sprint 5 PRs. I formally approved the 8 backend ones (budgetly_backend_nodejs [#41](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/41) to [#47](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/47) and [#49](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/49)) and merged the other 8 (web #51 to #54, contracts #8, assets #11 to #13).

---

## Commit Activity

| Repo | My commits (non-merge, on `main`) |
|---|---|
| budgetly_backend_nodejs | 5 |
| budgetly_web_customer | 2 |
| budgetly_contracts | 3 |
| budgetly_assets | 2 |
| budgetly_web_dash | 0 |
| **Total** | **12** |

- **Date range:** Nov 22, 2026 (first commit) – Nov 23, 2026 (last commit), with commits on Nov 22 and Nov 23.
- Query: `git log origin/main --author=shepp014 --since=2026-11-04 --no-merges` (and `git shortlog -sne --no-merges --since=2026-11-04 origin/main` per repo).
- Every commit maps to one of the merged PRs above (one commit per PR), and there were no direct pushes to `main` this sprint. Branch names carry the plan number (e.g. `feature/sprint5-12-purge-to-archive`).

**Note (honest accounting):** my commits landed in the last three days before the code freeze rather than spread across the sprint. The branches were stacked so Tyler could review them in order, and every one still went through a PR merged by him.

---

## Individual Contribution Summary

| Area | What I delivered | PRs | Jira |
|---|---|---|---|
| Single source of truth | Audit of every place the same data was stored twice | assets #9 | SCRUM-144 *(key inferred)* |
| Single source of truth | Import records no longer copy their transactions (`transactionCount`, file name and type, account type); the Import page counts transactions instead; cleanup script run on live data (4 records) | backend #37, web #50, contracts #5 | SCRUM-145 *(key inferred)* |
| Money in cents | Contracts store money as whole cents (`amountCents`, `limitCents`) | contracts #6 | SCRUM-147 *(key inferred)* |
| Money in cents | Import pipeline saves transaction amounts in cents | backend #38 | SCRUM-149 *(key inferred)* |
| Archive and backup | Archive and backup plan in `docs/data-framework.md` | assets #10 | SCRUM-153 |
| Archive and backup | Locked `archive_*` collections and Storage folders that no client can read | backend #39 | SCRUM-154 |
| Archive and backup | Nightly purge moves expired data into the archive instead of deleting it; Recently deleted shows days left; emulator walkthrough of the whole lifecycle | backend #48, web #55 | SCRUM-155, SCRUM-160 |
| Archive and backup | Daily Firestore backups to `backups/` inside the existing nightly job, 7 days kept, plus `npm run backup`; deployed Nov 23 and running every night since | backend #40 | SCRUM-158 |
| Bank accounts | Accounts schema with `userId` | contracts #7 | SCRUM-165 |
| Review | Reviewed and merged all 16 of Tyler's PRs | — | — |

Not delivered: SCRUM-161 to 163 (free Gemini AI categorization) were moved to the backlog by choice, and SCRUM-169 (clearer import errors and AI consent wording) was paused after the freeze.

---

## Summary

Sprint 5 turned the professor's Sprint 4 feedback into working code. Each fact is now stored once, money is stored as whole cents, and nothing is thrown away: expired data moves into a locked archive, and the live database is backed up every night at no cost. I wrote the duplication audit, the cents contracts and import, the archive collections, the purge-to-archive job and the daily backups, and deployed all of it. On process, all 12 of my PRs were merged by Tyler with none self-merged, every backend PR has a formal approval, and there were no direct pushes to `main`. I reviewed and merged all 16 of Tyler's PRs. The thing to improve is timing: my work landed in the last days before the freeze instead of across the sprint.
