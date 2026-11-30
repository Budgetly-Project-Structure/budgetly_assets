# Sprint 5 GitHub Report — Tyler Petersen

**Sprint:** SCRUM Sprint 5 (4 Nov – 24 Nov 2026, code freeze 24 Nov)
**GitHub username:** tylerpetersen1

**Repository URLs** (all under https://github.com/Budgetly-Project-Structure/):
- Web app: [budgetly_web_customer](https://github.com/Budgetly-Project-Structure/budgetly_web_customer)
- Backend (Cloud Functions and security rules): [budgetly_backend_nodejs](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs)
- Data schemas: [budgetly_contracts](https://github.com/Budgetly-Project-Structure/budgetly_contracts)
- Docs and reports: [budgetly_assets](https://github.com/Budgetly-Project-Structure/budgetly_assets)
- [budgetly_web_dash](https://github.com/Budgetly-Project-Structure/budgetly_web_dash): no PRs this sprint

---

## Pull Requests Authored by Me (Merged During Sprint)

Query used: `is:pr is:merged author:tylerpetersen1 merged:2026-11-04..2026-11-30` (run in each repo; data pulled from the GitHub REST API `pulls?state=closed` and `pulls/{n}/reviews`, merger cross-checked against the merge commits on `main`).

Titles are the PR titles. Where a title was the default branch name, the Jira key is added from the commit subject. Reviewers: "Approved" means a formal GitHub approval on the PR. "No formal review (merged by X)" means my teammate merged it without leaving an approval. No PRs were closed without merging in the sprint window. Merge dates are local time; GitHub's API shows backend #49 and assets #12 as Nov 24 because it uses UTC.

### budgetly_backend_nodejs

| # | PR Title | Link | Author | Reviewers | Merge Date |
|---|---|---|---|---|---|
| 41 | SCRUM-148, SCRUM-150: Rules accept limitCents and amountCents | [PR #41](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/41) | tylerpetersen1 | zsheppard78 (Approved) | Nov 23, 2026 |
| 42 | Feature/sprint5 146 single source (SCRUM-146: Stop saving fields that duplicate the document ID or another field) | [PR #42](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/42) | tylerpetersen1 | zsheppard78 (Approved) | Nov 23, 2026 |
| 43 | SCRUM-151: Script converts existing amounts to cents | [PR #43](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/43) | tylerpetersen1 | zsheppard78 (Approved) | Nov 23, 2026 |
| 44 | SCRUM-152: Rules require whole-number cents | [PR #44](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/44) | tylerpetersen1 | zsheppard78 (Approved) | Nov 23, 2026 |
| 45 | SCRUM-166: Import files each statement under the right account | [PR #45](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/45) | tylerpetersen1 | zsheppard78 (Approved) | Nov 23, 2026 |
| 46 | SCRUM-167: Rules for the accounts collection | [PR #46](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/46) | tylerpetersen1 | zsheppard78 (Approved) | Nov 23, 2026 |
| 47 | SCRUM-168: An ATM sequence number is not masked with the street number | [PR #47](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/47) | tylerpetersen1 | zsheppard78 (Approved) | Nov 23, 2026 |
| 49 | SCRUM-156, SCRUM-157: Admin script restores archived data, with round-trip tests | [PR #49](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/49) | tylerpetersen1 | zsheppard78 (Approved) | Nov 23, 2026 |

### budgetly_web_customer

| # | PR Title | Link | Author | Reviewers | Merge Date |
|---|---|---|---|---|---|
| 51 | SCRUM-148, SCRUM-150: Budgets and manual transactions save in cents | [PR #51](https://github.com/Budgetly-Project-Structure/budgetly_web_customer/pull/51) | tylerpetersen1 | No formal review (merged by zsheppard78) | Nov 23, 2026 |
| 52 | Feature/sprint5 146 single source (SCRUM-146: Stop saving fields that duplicate the document ID or another field) | [PR #52](https://github.com/Budgetly-Project-Structure/budgetly_web_customer/pull/52) | tylerpetersen1 | No formal review (merged by zsheppard78) | Nov 23, 2026 |
| 53 | SCRUM-167: Accounts on the web app | [PR #53](https://github.com/Budgetly-Project-Structure/budgetly_web_customer/pull/53) | tylerpetersen1 | No formal review (merged by zsheppard78) | Nov 23, 2026 |
| 54 | SCRUM-168: Merchant names drop the state code | [PR #54](https://github.com/Budgetly-Project-Structure/budgetly_web_customer/pull/54) | tylerpetersen1 | No formal review (merged by zsheppard78) | Nov 23, 2026 |

### budgetly_contracts

| # | PR Title | Link | Author | Reviewers | Merge Date |
|---|---|---|---|---|---|
| 8 | SCRUM-146: Data model drops fields that duplicate the document ID or another field | [PR #8](https://github.com/Budgetly-Project-Structure/budgetly_contracts/pull/8) | tylerpetersen1 | No formal review (merged by zsheppard78) | Nov 23, 2026 |

### budgetly_assets

| # | PR Title | Link | Author | Reviewers | Merge Date |
|---|---|---|---|---|---|
| 11 | SCRUM-159: Backup restore runbook | [PR #11](https://github.com/Budgetly-Project-Structure/budgetly_assets/pull/11) | tylerpetersen1 | No formal review (merged by zsheppard78) | Nov 23, 2026 |
| 12 | SCRUM-170: Sprint 5 code freeze bug bash checklist | [PR #12](https://github.com/Budgetly-Project-Structure/budgetly_assets/pull/12) | tylerpetersen1 | No formal review (merged by zsheppard78) | Nov 23, 2026 |
| 13 | Feature/sprint5 170 bug bash results (SCRUM-170: Record Sprint 5 bug bash results) | [PR #13](https://github.com/Budgetly-Project-Structure/budgetly_assets/pull/13) | tylerpetersen1 | No formal review (merged by zsheppard78) | Nov 24, 2026 |

**Totals:** 16 PRs authored and merged (8 backend, 4 web, 1 contracts, 3 assets). All 16 were merged by my teammate and none were self-merged, compared with 7 self-merged web PRs in Sprint 4. 8 of the 16 have a formal GitHub approval (every backend PR). The other 8 were merged by zsheppard78 without an approval being recorded.

**PRs I reviewed and merged for my teammate:** all 12 of Zach's Sprint 5 PRs. I formally approved 6 (budgetly_backend_nodejs [#37](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/37) to [#40](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/40), [#48](https://github.com/Budgetly-Project-Structure/budgetly_backend_nodejs/pull/48), and budgetly_web_customer [#55](https://github.com/Budgetly-Project-Structure/budgetly_web_customer/pull/55)) and merged the other 6 (web #50, contracts #5 to #7, assets #9 and #10).

---

## Commit Activity

| Repo | My commits (non-merge, on `main`) |
|---|---|
| budgetly_backend_nodejs | 9 |
| budgetly_web_customer | 4 |
| budgetly_contracts | 1 |
| budgetly_assets | 4 |
| budgetly_web_dash | 0 |
| **Total** | **18** |

- **Date range:** Nov 23, 2026 (first commit) – Nov 24, 2026 (last commit), with commits on Nov 23 and Nov 24.
- Query: `git log origin/main --author=tylerpetersen --since=2026-11-04 --no-merges` (and `git shortlog -sne --no-merges --since=2026-11-04 origin/main` per repo).
- Every commit maps to one of the merged PRs above, and there were no direct pushes to `main` this sprint. Commit subjects and PR titles carry Jira keys (e.g. `SCRUM-151: Script converts existing amounts to cents`).

**Note (honest accounting):** my commits landed in the last two days before the code freeze rather than spread across the sprint. Every one still went through a PR merged by my teammate.

---

## Individual Contribution Summary

| Area | What I delivered | PRs | Jira |
|---|---|---|---|
| Single source of truth | Removed the other duplicates from the audit (fields that repeat the document ID or another field) in the data model, backend and web app | backend #42, web #52, contracts #8 | SCRUM-146 |
| Money in cents | Budgets and manual transactions save in cents; rules accept `limitCents` and `amountCents` | backend #41, web #51 | SCRUM-148, SCRUM-150 |
| Money in cents | Migration script converts existing amounts to cents | backend #43 | SCRUM-151 |
| Money in cents | Rules require whole-number cents | backend #44 | SCRUM-152 |
| Archive and backup | Admin script restores a user's data from the archive, with round-trip tests and an emulator check | backend #49 | SCRUM-156, SCRUM-157 |
| Archive and backup | Backup restore runbook (practice on a throwaway project, never restore over live data) | assets #11 | SCRUM-159 |
| Bank accounts | Import files each statement under the user's own account | backend #45 | SCRUM-166 |
| Bank accounts | Accounts on the web app (add, rename, remove) and rules for the accounts collection | backend #46, web #53 | SCRUM-167 |
| Bug bash fixes | Cleaner merchant names (state code dropped) and ATM sequence numbers no longer masked as street numbers | backend #47, web #54 | SCRUM-168 |
| Release readiness | Code freeze bug bash checklist and results | assets #12, #13 | SCRUM-170 |
| Review | Reviewed and merged all 12 of Zach's PRs | — | — |

---

## Summary

Sprint 5 put the professor's Sprint 4 feedback into the app. I removed the remaining duplicated fields, moved budgets and manual transactions to whole cents with a migration script and rules that reject anything else, wrote the admin restore script for the archive with round-trip tests, and wrote the backup restore runbook. I also built per-user bank accounts, so each statement is filed under the user's own account, fixed the merchant-name issues from the Sprint 4 bug bash, and ran the code freeze bug bash. On process, all 16 of my PRs were merged by Zach with none self-merged (down from 7 in Sprint 4), every backend PR has a formal approval, and there were no direct pushes to `main`. I reviewed and merged all 12 of Zach's PRs. The thing to improve is timing: my work landed in the last days before the freeze instead of across the sprint.
