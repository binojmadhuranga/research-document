# 01 — AIDev Exploration Report (Milestone 1, step 1)
*PRio / SE 8101 — L.B. Madhuranga (21CSE0158) · Run on 19 Dec 2026*

**What was done:** the AIDev dataset was located on Hugging Face (`hao-li/AIDev`, CC-BY-4.0) and the AIDev-pop tables were profiled: AI-agent PRs, human PRs, reviews, inline review comments, discussion comments and repositories. All numbers below come from reading the real parquet files. `notebooks/01_explore_aidev.ipynb` reproduces them in Google Colab.

---

## 1. Versions and what each one contains

| Version | Cutoff | PRs (all) | AIDev-pop PRs | Human PR table? | Review threads |
|---|---|---|---|---|---|
| **v3** (git tag) | 1 Aug 2025 | ~0.93M | 33,596 | ✅ **6,618 human PRs** (818 repos) | Capped at 30 items/PR |
| v4 (tag, "AIDev-2.7M") | Nov 2025 | 2.74M | 71.7k | ❌ | Capped at 30 items/PR |
| **v5** (main) | 31 Mar 2026 | 7.69M | 361k | ❌ | ✅ Re-fetched Oct 2026, **no cap** |

v5 file sizes: `pull_request` 362 MB, `pr_reviews` 212 MB, `pr_review_comments` 326 MB, `pr_comments` 690 MB, `pr_timeline` 1.1 GB, `pr_commit_details` 12.4 GB. The v3 files are small (pull_request 17 MB, human_pull_request 4.4 MB).

➡ **Only v3 has a human comparison group.** Your RQ1/RQ3 need human vs. agent PRs, so the PR sample should come from **v3**.

## 2. The v3 AIDev-pop sample

| Group | PRs | Merged | Closed (not merged) | Open | Repos | Distinct authors |
|---|---|---|---|---|---|---|
| OpenAI Codex | 21,799 | 18,004 | 2,989 | 806 | 1,248 | 1,284 |
| Copilot | 4,970 | 2,139 | 1,752 | 1,079 | 1,012 | 1 (bot) |
| Devin | 4,827 | 2,595 | 2,078 | 154 | 288 | 1 (bot) |
| Cursor | 1,541 | 1,005 | 342 | 194 | 327 | 363 |
| Claude Code | 459 | 271 | 109 | 79 | 213 | 236 |
| **Human** | **6,618** | 5,081 | 1,068 | 469 | 818 | 2,515 |

Agent PRs were created 24 Dec 2024 – 30 Jul 2025; human PRs 1 Jan – 28 Jun 2025. **Restrict both groups to the overlapping window (Jan–Jun 2025).**

## 3. Finding 1 — human PRs have **no** review data in AIDev
| | PRs | with ≥1 review row | with ≥1 comment row |
|---|---|---|---|
| Agent PRs | 33,596 | 8,140 | 12,975 |
| **Human PRs** | 6,618 | **0** | **0** |

v5's review tables have none of the human PRs either. ➡ **Reviews and comments for human PRs must be fetched from the GitHub REST API.** For a fair comparison, the pilot should fetch them **for both groups with the same script**, so that both groups are measured the same way.

## 4. Finding 2 — the review-effort target is very sparse
Human effort counts **exclude** the PR author, `Bot` accounts and AI reviewers. The top ones removed were copilot-swe-agent, coderabbitai, vercel, github-actions, copilot-pull-request-reviewer, cursor, codecov, qodo-merge, gemini-code-assist and claude[bot].

Closed agent PRs:

| Agent | Closed PRs | % with ≥1 human inline comment | % with ≥1 human review | % with any human inline/discussion | Mean human inline | p99 | Max |
|---|---|---|---|---|---|---|---|
| **ALL** | 31,284 | **7.1** | 16.5 | 15.9 | 0.30 | 8 | 57 |
| OpenAI Codex | 20,993 | **0.8** | 4.3 | 3.1 | 0.02 | 0 | 22 |
| Copilot | 3,891 | 29.0 | 54.9 | 60.9 | 1.38 | 17 | 57 |
| Devin | 4,673 | 18.0 | 36.7 | 36.1 | 0.67 | 11 | 33 |
| Cursor | 1,347 | 5.6 | 24.3 | 14.6 | 0.19 | 4 | 24 |
| Claude Code | 380 | 6.6 | 20.8 | 19.5 | 0.22 | 5 | 14 |

Interpretation:
- Most agent PRs **get no human review at all**. Codex PRs especially are typically merged by the same developer within seconds in personal repos. This is not "low review effort": no review happened. Mixing these PRs in would teach the model "Codex ⇒ zero effort" for the wrong reason, which would bias the provenance result.
- The 30-item cap barely matters in v3: only 21 PRs hit it for inline comments and 28 for discussion comments. Use v5 or the API anyway for complete threads.
- For Copilot PRs, the "author" is the bot, and the person who assigned the issue often **steers** it through comments. Decide whether steering counts as review effort, and write the decision down.

➡ **Methodology implications (to discuss with the supervisor):**
1. **Only use repos where review actually happens** (the candidate filter below), and drop self-merged PRs that nobody else touched.
2. **The target is zero-inflated.** Options:
   - (a) a binary *"received substantive human review"* label, plus a count model for PRs that did get review;
   - (b) a count model built for many zeros (Poisson/Tweedie or hurdle);
   - (c) a composite: inline comments + review rounds + discussion comments.
   Your proposal already allows a binary high-effort target with AUC-PR/ROC (Phase 6), so (a) fits within it.
3. Report ranking metrics (Precision@K, NDCG) alongside MAE. Mean-error metrics look deceptively good when most values are 0.

## 5. Pilot candidates — repos with both human and agent PRs
- 2,815 repos in total; **810 have both human and agent PRs**, holding 6,569 human and 9,750 agent PRs.
- Filter: ≥10 closed human PRs, ≥10 closed agent PRs, and ≥30 % of closed agent PRs with some human review activity.
- → **81 candidate repos** with **2,988 closed human PRs + 4,159 closed agent PRs**. Full list: `data/exploration/pilot_candidate_repos.csv`.

Top 10 (ranked by agent PRs with human inline comments):

| Repo | Lang | Human closed | Agent closed | % agent reviewed | Agents |
|---|---|---|---|---|---|
| liam-hq/liam | TS | 248 | 343 | 80 | Devin, Claude Code, Codex |
| dotnet/aspire | C# | 90 | 150 | 89 | Copilot |
| airbytehq/airbyte | Python | 153 | 218 | 68 | Devin |
| calcom/cal.com | TS | 140 | 210 | 56 | Devin |
| GlareDB/glaredb | Rust | 94 | 97 | 77 | Devin |
| mlflow/mlflow | Python | 59 | 88 | 91 | Copilot, Claude Code |
| microsoft/vscode | TS | 78 | 147 | 67 | Copilot |
| microsoft/testfx | C# | 32 | 51 | 92 | Copilot |
| near/nearcore | Rust | 40 | 45 | 84 | Devin |
| antiwork/flexile | Ruby | 144 | 205 | 39 | Devin |

**Coverage by v5's uncapped review tables:** 7,949 of the 8,140 v3 agent PRs with reviews (98 %) are present in v5. For the 4,159 candidate agent PRs, 2,332 have reviews in v5 and 2,399 in v3.

### Suggested pilot (≈200 PRs): ~10 repos covering every agent type
| Agent coverage | Repos |
|---|---|
| Devin | liam-hq/liam, airbytehq/airbyte, calcom/cal.com |
| Copilot | dotnet/aspire, mlflow/mlflow, microsoft/vscode |
| Codex | oven-sh/bun (103 Codex), prebid/Prebid.js (126 Codex) |
| Cursor | getsentry/sentry (51 Cursor), novuhq/novu (28 Cursor) |
| Claude Code | ⚠ too few: 459 PRs in all of v3. Use liam-hq/liam (9) and mlflow/mlflow (6), or treat Claude Code as an exploratory group |

Take ~10 closed agent PRs and ~10 closed human PRs per repo from the overlapping time window. Python and TypeScript repos dominate. Use **Lizard** for complexity, since it handles many languages; Radon is Python-only.

## 6. Decisions needed (for Mr. Herath)
1. **Dataset version:** v3 PR universe (the only one with human PRs) + review threads from v5/GitHub API. *Recommended.*
2. **Target:** binary "substantive human review" + count, or a composite. *Recommended:* binary primary (fits proposal Phase 6), count secondary.
3. **Scope:** only PRs in repos where review happens, overlapping Jan–Jun 2025 window, closed PRs only.
4. **Copilot steering comments:** do they count as review effort or not?
5. **Claude Code:** too few PRs for a separate subgroup in v3. Fold it into an "AI agent" class or report it as exploratory.

## 7. Next step — `02_fetch_pilot_prs`
A Colab notebook that, for the ~200 pilot PRs, calls the GitHub REST API (`/pulls/{n}`, `/pulls/{n}/files`, `/pulls/{n}/reviews`, `/pulls/{n}/comments`, `/issues/{n}/comments`) and saves raw JSON plus a tidy CSV. **Needs a free GitHub personal access token** (read-only, public repos; 5,000 requests/hour ≈ 1,000 PRs/hour).

---
**Reproducibility:** `notebooks/01_explore_aidev.ipynb` (pinned to `hao-li/AIDev@v3` and `@v5`). The figures in this report were computed on 19 Dec 2026 by reading the same parquet files.
