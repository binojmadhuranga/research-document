# Milestone 1: Dataset Feasibility Report
**Research:** Risk-Based Code Review Prioritization in AI-Assisted Software Development (prototype: *PRio*)
**Module:** SE 8101 Research Project in Software Engineering, Faculty of Computing, Sabaragamuwa University of Sri Lanka
**Student:** L.B. Madhuranga (21CSE0158) · **Supervisor:** Mr. G.A.C.A. Herath
**Date:** 28 December 2026 · **Status:** Draft. Section 5.2 is completed when the second rater's labels arrive.

---

## 1. Summary

The proposal planned a pilot of 100–200 pull requests (PRs) to check that the data can support the experiment before scaling up. The pilot is done.

**Verdict: the study is feasible.** The data can be collected completely, the review-effort target can be measured reliably, and the target behaves like real review effort. Three measurement problems were found and fixed during validation, and one methodological decision about the main target is pending.

| Check | Result |
|---|---|
| Data collection | 200 of 200 PRs fetched from GitHub, 0 missing |
| Fair measurement | Same script, same repositories and same time window for human and agent PRs |
| Count accuracy (30-PR manual audit) | 93.3% before fixes → **100% after fixes** (threshold 95%) ✅ |
| Construct validity | Target rises with rework, review time and reviewer count (Spearman ρ 0.43–0.59); larger and security-related PRs get more review ✅ |
| Meaning of "real feedback" (comment labelling) | Pending second rater; preliminary result suggests refining the automatic filter (section 5.2) ⏳ |

---

## 2. Data source

- **AIDev** (Hao Li et al., SAIL lab, Queen's University; CC-BY-4.0; MSR 2026 Mining Challenge dataset). Hugging Face `hao-li/AIDev`.
- **Version decision:** the current release (v5, cutoff 31 Mar 2026) has **no human-PR table**. Only the **v3** tag (cutoff 1 Aug 2025) includes `human_pull_request` (6,618 human PRs, 818 repositories) alongside 33,596 agent PRs. The PR sample therefore comes from **v3**.
- **Review data:** human PRs have **no review data** in any AIDev version. To measure both groups the same way, all review data (reviews, inline comments, discussion comments, commits, changed files) is fetched from the **GitHub REST API** with one script.
- **Candidate pool:** 81 repositories contain both human and agent PRs and show active review culture (≥10 closed PRs of each kind, ≥30% of agent PRs reviewed): **2,988 closed human PRs + 4,159 closed agent PRs**.
- **Sparsity finding (whole AIDev-pop sample):** only 7.1% of closed agent PRs received a human inline comment (OpenAI Codex 0.8%), so the study is restricted to repositories where review actually happens.

## 3. Pilot design

| Item | Setting |
|---|---|
| Repositories | 10: liam, airbyte, cal.com, novu (Devin); aspire, vscode, mlflow (Copilot); bun, Prebid.js (Codex); sentry (Cursor) |
| Sample | 10 agent + 10 human closed PRs per repository, random seed 42 → **200 PRs** (100 human; Copilot 30, Devin 37, Codex 22, Cursor 11) |
| Time window | PRs created 1 Jan – 30 Jun 2025 (overlap of both groups) |
| Observation window | Review activity counted from PR creation to min(close, creation + 30 days); 40 later events excluded |
| Tooling | Google Colab notebook `02_fetch_pilot_prs.ipynb` (reproducible; raw JSON kept for audit) |

**Who counts as a reviewer.** Every actor is classified as author, bot, AI reviewer, *requester* (the human who asked Copilot or Devin to do the work), co-author, or human reviewer. Review effort = activity by **human reviewers and co-authors**. Requester activity ("steering") is recorded separately.

**Candidate targets.**

| ID | Definition | Type |
|---|---|---|
| T_A *(primary)* | PR received ≥1 non-trivial written comment or review from a human reviewer | Binary |
| T_A_incl_requester | Same, with requester steering included | Binary (sensitivity) |
| T_B | Number of human inline (code-line) comments | Count |
| T_C | Inline + discussion comments + reviews + changes-requested | Count (composite) |

---

## 4. Data-collection results

- 200/200 PRs fetched; 0 deleted or missing; ~15 minutes with a read-only GitHub token.
- 1,230 review events stored. After window and actor filtering: 134 PRs (67%) had human-reviewer activity, and **71 PRs (36%) received substantive review (T_A)**.
- 28 of 100 agent PRs received human commits after creation (`mixed` provenance: Copilot 12, Devin 13, Cursor 2, Codex 1). This is recorded for subgroup analysis (RQ3) and **never used as a model input**, because it is only known after the PR is opened.

---

## 5. Target validation

### 5.1 Count accuracy: 30-PR manual audit ✅
A stratified, shuffled sample of 30 PRs (15 human, 15 agent; zero, low and high effort) was counted by hand from the live GitHub web pages, independently of the script's data. The student re-checked the difficult rows (9, 19, 24, 29) with no discrepancies.

| Round | PRs fully matching | Cause of mismatch | Fix |
|---|---|---|---|
| Before fixes | 28/30 (93.3%) | Reviewers who also pushed a commit ("co-authors") had their reviews dropped | Co-author reviews now count as review effort |
| After fixes | **30/30 (100%)** | — | — |

Earlier, the actor-label check also found **three bot accounts registered as normal users** (`robobun`, `CLAassistant`, and the deleted-account placeholder `ghost`). They had inflated 26 PRs and were added to a permanent exclusion list.

### 5.2 Meaning of "real feedback": comment labelling ⏳
50 human comments (25 human PRs, 25 agent PRs) are labelled `substantive`, `minor` or `social`.
- **Rater 2:** a senior software engineer from the student's internship team (independent human), *labels pending*.
- **AI rater:** Claude (LLM), labelled independently and stored separately before human labelling.
- **Rater 1 (student):** labels were completed but coincide fully with the AI rater's labels (50/50), so they are **not treated as an independent rating**. Independent agreement will be reported as **rater 2 vs. the AI rater** (Cohen's κ; threshold ≥ 0.60).

**Preliminary result (AI-rater labels: 22 substantive, 13 minor, 15 social):** the script's automatic "trivial" filter catches only obvious cases ("LGTM", empty reviews).

| Question | Agreement with the script's filter |
|---|---|
| Substantive vs. not | **56%** (below the 80% threshold): renames, nits and bot commands such as `/backport` are counted as real feedback |
| Real feedback (substantive + minor) vs. social | **82%** (passes) |

→ **Decision needed (D6, below):** either redefine T_A as *"received real (non-social) written feedback"*, or improve the filter. To be confirmed with rater 2's labels.

### 5.3 Construct validity: convergent ✅
All Spearman correlations are significant at p < 0.001 (n = 200; time-based signals n = 130).

| Target | vs. distinct reviewers | vs. changes requested | vs. commits after first feedback | vs. hours feedback→close |
|---|---|---|---|---|
| T_B (inline) | 0.43 | 0.25 | 0.43 | 0.46 |
| Non-trivial count | 0.58 | 0.33 | 0.44 | 0.53 |
| T_C (composite) | 0.88\* | 0.29 | 0.43 | 0.59 |

\*T_C includes reviews, so its correlation with reviewer count is partly by construction.

### 5.4 Construct validity: known groups
| Expectation | Result | One-sided Mann-Whitney p | Verdict |
|---|---|---|---|
| Larger PRs get more review | T_A: XS 16% → S 33% → M 51% → L 60% | **0.007** | ✅ |
| Security/config-touching PRs get more | 48% vs 32% (T_A); 3.09 vs 1.63 (T_C) | **0.027** | ✅ |
| PRs touching tests get more | 41% vs 32% | — | ↗ direction as expected |
| Docs-only PRs get less | only 9 such PRs | 0.84 | ⚪ too few |
| Closed-unmerged PRs get more | **62% of closed-unmerged PRs got no human review** (vs 23% of merged) | 0.999 | ❌ opposite |

**Interpretation:** most unmerged PRs were *ignored and later closed*, not rejected after scrutiny. "Unmerged" is therefore not a proxy for "hard to review". The ignored-PR phenomenon is reported as a finding in its own right.

---

## 6. Pilot findings (descriptive, n = 200; not final results)

| Group | n | Any human review | **T_A** | T_A incl. steering | T_C mean | Merged | Median LOC |
|---|---|---|---|---|---|---|---|
| Human | 100 | 76% | **37%** | 37% | 2.01 | 87% | 25 |
| Devin | 37 | 70% | **49%** | 54% | 2.51 | 54% | 135 |
| Cursor | 11 | 73% | **36%** | 36% | 2.36 | 73% | 24 |
| Copilot | 30 | 60% | **27%** | **77%** | 1.63 | 73% | 17 |
| OpenAI Codex | 22 | 27% | **18%** | 18% | 1.09 | 59% | 46 |

- Only about one PR in three receives substantive written feedback. 53% of human-reviewer actions are trivial, mostly text-less approvals.
- **Requester steering matters for Copilot** (27% → 77%), because the person who assigned the task interacts with the agent through PR comments.
- The target is zero-heavy: T_B = 0 for 77% of PRs, T_C = 0 for 33%. This supports a **binary primary target** with count targets as secondary.

## 7. Threats to validity and limitations
1. **Agent–repository confounding:** each agent appears mainly in its own repositories (e.g. all Codex PRs come from bun and Prebid.js). → Compare within repositories, and evaluate on unseen repositories (RQ4).
2. **Claude Code absent** (0 PRs in the sample) and **Cursor small** (11). → Report as exploratory, or add repositories where they are common.
3. **Target is a proxy** for review effort (as stated in the proposal). Mitigated by the four-layer validation and a sensitivity analysis across T_A, T_B and T_C.
4. **Bot and AI-reviewer detection** relies on rules and a growing exclusion list. → Re-check actor labels at every scale-up.
5. **Pilot size (200)** limits statistical power; directional results (e.g. tests, docs) will be re-tested on the full dataset.

## 8. Decisions requested from the supervisor
| # | Decision | Recommendation |
|---|---|---|
| D1 | Dataset version | AIDev **v3** PR universe + GitHub API for all review data |
| D2 | Primary target | **Binary** (T_A); T_B and T_C as secondary and sensitivity |
| D3 | Scope | Closed PRs, Jan–Jun 2025, 81 repositories with active review; within-repository comparison |
| D4 | Requester steering (Copilot, Devin) | Exclude from the primary target; report both ways |
| D5 | Claude Code | Exploratory subgroup only |
| D6 | Definition of "real feedback" | Pending rater 2: either *non-social feedback* (82% filter agreement) or an improved substantive filter |
| D7 | Second rater | Accept an independent senior engineer + LLM rater, reported transparently |

## 9. Next steps (proposal weeks 8–24)
| Weeks | Work | Output |
|---|---|---|
| 8–9 | Rater-2 kappa, finalise D6; supervisor sign-off | Final target definition |
| 9–11 | Fetch all PRs from the 81 candidate repositories (~7,100; ~9 h with token, in chunks); structured literature review | Full dataset, lit-review chapter |
| 12–14 | Feature extraction: change size, complexity (Lizard), security (Semgrep), author history before each PR, provenance | Feature table + leakage checks |
| 15–18 | Baseline vs. provenance-aware models; time and repository splits; ablation (RQ2), subgroups (RQ3), unseen repos (RQ4), explanations (RQ5) | Results |
| 19–20 | PRio Streamlit dashboard | Prototype |
| 21–24 | Thesis writing, final presentation | Thesis |

---
**Artefacts (Research folder):**
- `notebooks/01_explore_aidev.ipynb`, `notebooks/02_fetch_pilot_prs.ipynb`
- `PRio_pilot_outputs/corrected_v2/`: data, audit sheet, labelling sheets, construct checks, `validation_scores.json`
- `docs/01`–`03`: exploration report, validation plan, pilot results explained
