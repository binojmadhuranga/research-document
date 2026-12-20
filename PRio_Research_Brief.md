# PRio — Research Brief & Dataset Plan
*Compiled 13 Dec 2026 from: the ChatGPT "Research" project (6 chats, 20 Sep – 13 Dec 2026), the files in this folder (submitted proposal, defense slides, methodology note), and a fresh check of current datasets and related work.*


> **Update 19 Dec 2026 — dataset exploration done (see `docs/01_AIDev_Exploration_Report.md`).** Corrections to §4 below:
> - The current AIDev **v5** (cutoff 31 Mar 2026) has **no `human_pull_request` table**. Only the **v3** tag has it (6,618 human PRs), so the PR sample comes from v3.
> - The 30-item truncation was **fixed in v5** (re-fetched Oct 2026). Human PRs have **no** review data in any version, so it must come from the GitHub API.
> - The target is very sparse: only 7.1 % of closed agent PRs got a human inline comment (Codex 0.8 %). Restrict to repos where review happens. 81 candidate repos found (2,988 human + 4,159 agent closed PRs).

---

## 1. Official details (from the submitted proposal, 25 Oct 2026)

| Item | Value |
|---|---|
| Module | SE 8101 Research Project in Software Engineering, Dept. of SE, Faculty of Computing, Sabaragamuwa University of Sri Lanka |
| Student | L.B. Madhuranga, 21CSE0158 |
| Supervisor | Mr. G.A.C.A. Herath |
| **Official research topic** | **Risk-Based Code Review Prioritization in AI-Assisted Software Development** |
| Product / prototype name | **PRio** (Pull Request Intelligence & Optimisation), tagline: *"Review smarter. Prioritise better."* (chosen 13 Dec) |
| Current stage | **Dataset finding / feasibility.** Proposal plan weeks 4–7: protocol, dataset eligibility, and a pilot of 100–200 PRs |

### Files in this folder
| File | What it is | Status |
|---|---|---|
| `21CSE0158_L.B.Madhuranga.pdf` | **Submitted proposal** (16 pp, 24-week plan, IEEE refs) | ✅ Source of truth |
| `21CSE0158_Proposal Defense .pptx` | Proposal defense slides (12 slides) | ✅ Matches proposal |
| `AI-Provenance-Aware Human Code Review Prioritization Framework - Research Proposal.pdf` | Earlier proposal draft | Superseded |
| `AI_Provenance_Aware_Code_Review_Research_Proposal.docx` | ChatGPT-generated proposal draft (Oct) | Superseded |
| `Short_Research_Methodology_AI_Provenance_Code_Review.docx` | Short methodology for supervisor discussion | ⚠ Partly superseded (see §5 note) |
| `PRio_Research_Brief.md` | This file | Living document |

---

## 2. How the topic evolved (ChatGPT history)
1. **20 Sep:** Brainstormed 10 SE+AI ideas. Your own idea was an AI/multi-agent Jira/Trello plugin that allocates sprint tasks from developers' history and how they handle critical tasks.
2. **22 Sep:** Gap analysis against the 58 abstracts in the SE 2020/21 batch abstract book. Requirements, defect prediction, XAI and LLM codegen are saturated.
3. **27 Sep:** Switched to the **code-review bottleneck in the AI era**: juniors and interns push large AI-generated PRs faster than seniors can review them. Chosen over task allocation because it is narrower, measurable and finishable in a year. Task allocation / "Human–AI SDLC orchestration" was kept as future work.
4. **Oct:** Added the novelty angle of **AI provenance**. Settled the tech stack and keywords, drafted the proposal from the template, then submitted the final proposal (25 Oct).
5. **Nov:** Agreed a **minimum-effort implementation** to fit around the internship (5–7 hrs/week).
6. **29 Nov:** Dataset question → **AIDev**, plus how to validate features and targets.
7. **13 Dec:** Named the prototype **PRio**.

---

## 3. Research questions & hypotheses (as submitted)
- **RQ1 (main):** Does adding explicit AI provenance to a conventional multi-dimensional PR model improve the prediction and ranking of human code-review priority?
- **RQ2:** Which feature groups (change size, complexity, security, developer/repo history, provenance) contribute most?
- **RQ3:** Does the value of provenance differ between verified agent-authored, human and mixed/uncertain PRs?
- **RQ4:** How well does the model generalise to repositories not seen in training?
- **RQ5:** Can feature-attribution explanations make the score interpretable enough for reviewer triage?
- **H1:** The provenance-aware model beats the baseline on ≥1 predefined metric. **H0:** no meaningful improvement. **H2 (exploratory):** the effect varies by repository and provenance-confidence group.

**Novelty claim (as submitted):** this is a controlled, leakage-aware **ablation** that tests whether explicit AI provenance adds predictive power *beyond* a conventional feature set (change, complexity, security, history, repo context). The study does not claim to invent PR risk prediction or AI code review. A null result is also a valid finding.

### Agreed minimum-viable scope (Nov discussion, consistent with proposal Phase 5/7)
| Keep | Remove / postpone |
|---|---|
| Public dataset (AIDev) | Building your own AI-code detector / line-level attribution |
| 5 analyzer groups as **feature groups** feeding **one** model | A separate ML model per analyzer |
| Baseline vs. provenance-aware model (Random Forest, Gradient Boosting; regularised linear as a simple baseline) | LLM fine-tuning, multi-agent system |
| Regression: MAE/RMSE/R². Ranking: Spearman, Precision@K/NDCG. Binary high-effort: AUC-PR/ROC | Writing your own static/security analyzers |
| Feature importance (SHAP optional) | Full Bitbucket/GitHub plugin, webhooks, deployment (proposal says only "if API access and time allow") |
| Streamlit dashboard showing a 0–100 advisory score + key signals | |

**Stack:** Python, Pandas, Jupyter/Colab, scikit-learn (+LightGBM optional), Plotly, Streamlit, CSV/Parquet/SQLite. One tool each for complexity (Radon/Lizard) and security (Semgrep). Use SonarQube only if it's easy to run.

---

## 4. Dataset findings (checked 13 Dec 2026)

### 4.1 Primary dataset: AIDev (Queen's University, SAIL lab)
- Hugging Face `hao-li/AIDev` · Zenodo DOI 10.5281/zenodo.16899501 (your proposal cites v3: 10.5281/zenodo.16919272) · GitHub `SAILResearch/AI_Teammates_in_SE3` (Colab notebooks `load_AIDev.ipynb`, `dataset_overview.ipynb`) · **CC-BY-4.0**
- It is the official MSR 2026 Mining Challenge dataset, used by 70+ papers.
- **Versions differ, so pin one and cite it exactly:**
  - Paper version (cutoff 1 Aug 2025): 932,791 agentic PRs, 5 agents
  - `hao-li/AIDev-2.7M` = frozen v4 (cutoff Nov 2025): ~2.74M PRs, 6 agents (adds Google Jules)
  - Main repo v5 (cutoff 31 Mar 2026): ~7.6M PRs
- **Use the AIDev-pop subset** (repos with >100 stars). It is the only part with review data:

| Table | Content | Use |
|---|---|---|
| `pull_request` | ~33.6k agentic PRs / ~2.8k repos: agent, author, state, timestamps, title/body | Provenance label, metadata |
| **`human_pull_request`** | ~6.6k human PRs / ~818 repos | **Human comparison group** |
| `pr_reviews` | Review submissions and states | Review rounds (secondary target) |
| `pr_review_comments` | Inline review comments + author + time | **Primary target** |
| `pr_comments` | General discussion comments | Optional target component |
| `pr_commits`, `pr_commit_details` | Commits and file-level patches | Change + complexity features |
| `pr_timeline` | Event history | Review rounds, time to first review |
| `repository`, `user` | Stars, language, accounts | Context + history features |

**⚠ Caveats to address in the methodology:**
1. **Human PRs have no commit-level details.** Fetch commits and patches through the GitHub REST API, as several MSR'26 papers did.
2. In v4, **sub-resource tables are truncated at 30 items per PR**, so comment counts can be capped. Measure how many PRs hit 30 and re-fetch those.
3. Copilot, Devin and Jules PRs come from **bot accounts**. Codex, Cursor and Claude Code PRs come from **human accounts** (the agent is detected via branch names and metadata). Author ≠ provenance: use the `agent` field and keep **Unknown/Mixed**. This matches the proposal's Gap 4 and RQ3.
4. The agent mix is very unbalanced (Codex dominates). Stratify and report results per agent.
5. Remove bot and AI-reviewer comments (e.g. CodeRabbit, Copilot review) from the human-effort target.

### 4.2 Complementary / backup sources
| Source | What it is | Possible use |
|---|---|---|
| **SWE-Review-Chat** | Review-discussion data (already named in your methodology note) | Complementary review signals; check its coverage and license |
| **CodAGE** | 27.1M GitHub events from 16 coding agents incl. AI reviewers, Jan 2024–Apr 2026 | Separating AI review comments from human ones; newer replication data (RQ4) |
| **AgentPack** | 1.3M code edits co-authored by Claude Code / Codex / Cursor (Apr–Aug 2025) | Commit-level provenance |
| **ml4se-agentic** (HF, gated) | ~20k agentic PRs split by tool, with timeline items | Cross-dataset validation |
| **AgenticFlict** | Merge conflicts in agentic PRs (from AIDev) | Optional extra feature |
| GitHub REST API | `/pulls/{n}`, `/files`, `/reviews`, `/comments` | Filling gaps, verifying values, human-PR commits |

---

## 5. Closest prior work (already cited in the proposal)
- **[19] Pansuriya et al., arXiv:2607.12057 (Jul 2026):** AIDev; submission-time features (text, repo, time, diff stats, task tag); RF/GB. Review-comment MAE ≈ 1.00, **R² ≈ 0.20**; time-to-merge R² ≈ 0.12. Contributor type is used only to **split views**, not as a feature. No semantic, complexity or security analysis (listed as their future work). → **Use as the reference baseline.**
- **[20] Minh et al., "Early-stage prediction of review effort in AI-generated pull requests", MSR 2026:** 33,707 agentic PRs, structural model for high review effort. → Shows effort prediction for agentic PRs exists. Your contribution is the provenance *increment* plus the complexity/security/history groups.
- Other useful additions for the lit review: arXiv:2601.18749 (64 features, human vs. agentic PRs in AIDev); arXiv:2601.19287 (themes in reviews of agentic code); arXiv:2404.10703 (file-level review-activity prediction; reordering files improved review); arXiv:2601.13754 (expanding AIDev-pop with human PRs from the same repos and time window, which is the same design as your pilot).

> **Note on the methodology .docx:** it proposed a **manually rated 0–100 risk rubric** (300–500 PRs rated by several reviewers, with inter-rater agreement) as the target. The **submitted proposal (Phase 3)** instead uses an **observable review-effort proxy** and maps model output to 0–100 only for display. Stick with the submitted version: it costs far less effort and is more defensible. Optionally, have a small manual sample rated to sanity-check the score.

---

## 6. Dataset design (draft)

**Unit:** one row = one PR. **Prediction point:** PR creation.

| Group | Features (known at PR creation) |
|---|---|
| A. Provenance | `provenance` ∈ {human, verified_agent, mixed, unknown}; `agent_name`; `provenance_confidence` |
| B. Git/change | additions, deletions, LOC changed, files changed, churn ratio, file-type mix, dirs/modules touched, test files touched, task type |
| C. Complexity | Δ cyclomatic complexity, max function CC (Radon / Lizard on changed files) |
| D. Security | # Semgrep findings, max severity, touches auth/crypto/SQL/config paths |
| E. Dev/repo history | author's prior PRs in repo (**before** creation), prior merge rate, tenure, repo stars/language/size |

**Primary target:** human inline review-comment count (excluding the PR author, bots and AI reviewers). Optionally derive a **binary high-effort** label (e.g. top quartile within each repo).
**Secondary signals:** review rounds, time to first review, time-to-merge. Use reverts or follow-up fixes as defect validation where they can be linked.

**Leakage rules:** no review, merge or post-creation data as inputs. History features only from PRs created earlier. **Temporal and/or repository hold-out splits**, not a random 80/20 (the methodology docx said 80/20; the proposal's Phase 6 is the correct one).

**Validation:** manually audit 20–30 PRs per feature against GitHub. Write a validation report (collected / verified / excluded with reason / missingness). Keep raw data immutable and record the dataset version and retrieval date.

---

## 7. Next steps (Milestone 1: dataset feasibility, ~2 weeks)
1. Load AIDev-pop in Colab with `load_AIDev.ipynb`; record the version or commit.
2. Profile `pull_request` + `human_pull_request`: agent counts, closed vs. open, and **repos that have both human and agentic PRs**.
3. Pick the pilot: 10–20 such repos → ~100 agentic + ~100 human PRs from the same repos and time window.
4. Join reviews and comments. Check the 30-item truncation, the share of PRs with ≥1 human review comment, and the bot/AI-reviewer share.
5. Fetch missing commit details for human PRs from the GitHub API (needs a personal access token).
6. Extract feature groups B–E. Run Radon/Lizard + Semgrep on the changed files.
7. Manually validate a sample; write `pilot_feasibility_report.md`; review it with Mr. Herath.
8. Then: freeze rules → scale → baseline → provenance-aware model → ablation/subgroup/hold-out evaluation → Streamlit PRio dashboard.

### Open decisions (for the supervisor)
- Which AIDev version to pin (v4 snapshot vs. v5)
- Primary target: comment count, binary high-effort, or a predefined composite
- How to treat Codex/Cursor/Claude Code PRs from human accounts (verified agent vs. mixed)
- Final sample size after the pilot (proposal aspiration: 3,000–5,000)

### Suggested folder layout as the project grows
```
Research/
├── docs/            # proposal, slides, briefs, reports (.md)
├── data/raw/        # untouched downloads (git-ignored)
├── data/processed/  # research_dataset.csv
├── notebooks/       # 01_explore_aidev.ipynb, 02_pilot_sample.ipynb, ...
├── src/             # collect_prs.py, extract_features.py, validate.py, train.py
└── dashboard/       # PRio Streamlit app
```
