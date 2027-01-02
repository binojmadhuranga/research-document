# PRio: Risk-Based Code Review Prioritization in AI-Assisted Software Development

**SE 8101 Research Project in Software Engineering** · Faculty of Computing, Sabaragamuwa University of Sri Lanka
**Student:** L.B. Madhuranga (21CSE0158) · **Supervisor:** Mr. G.A.C.A. Herath
**Status (2 January 2027):** ✅ Milestone 1 (dataset feasibility and target validation) **complete**. Next: supervisor sign-off, then full data collection.

---

## Contents
1. [The research in one page](#1-the-research-in-one-page)
2. [What has been achieved so far](#2-what-has-been-achieved-so-far)
3. [Folder structure](#3-folder-structure)
4. [Key results at a glance](#4-key-results-at-a-glance)
5. [How the target is measured](#5-how-the-target-is-measured)
6. [Deep dive: Cohen's kappa](#6-deep-dive-cohens-kappa)
7. [Deep dive: the other statistics used](#7-deep-dive-the-other-statistics-used)
8. [Deep dive: research-design concepts](#8-deep-dive-research-design-concepts)
9. [How to reproduce the work](#9-how-to-reproduce-the-work)
10. [Decisions for the supervisor](#10-decisions-for-the-supervisor)
11. [Next steps](#11-next-steps)
12. [Glossary](#12-glossary)
13. [References](#13-references)

---

## 1. The research in one page

**Problem.** AI coding agents (GitHub Copilot, Devin, OpenAI Codex, Cursor, Claude Code…) now open pull requests (PRs) at a very high rate. Human review time doesn't grow at the same speed, so reviewers need help deciding **which PRs deserve their attention first**.

**Idea.** Build a model that predicts how much human review effort a PR will need, and use it to rank PRs. The prototype tool is called **PRio** (Pull Request Intelligence & Optimisation).

**The research question (RQ1).** *Does knowing a PR's provenance (written by a human, an AI agent, or both) improve the prediction and ranking of human review effort, beyond the usual signals such as size, complexity, security and author history?*

**Method.** A controlled comparison between two models:
- a **baseline model** using conventional features;
- a **provenance-aware model** using the same features **plus** provenance.

If the second model is better, provenance adds value. If not, that's also a valid finding.

**Supporting questions:** which feature groups matter most (RQ2); whether the effect differs for human, agent and mixed PRs (RQ3); whether the model works on unseen repositories (RQ4); whether its explanations are understandable (RQ5).

---

## 2. What has been achieved so far

| Date | Milestone | Output |
|---|---|---|
| Sep 2026 | Topic exploration; gap analysis against the 58 SE 2020/21 batch abstracts | Topic chosen: AI-era code-review bottleneck |
| 25 Oct 2026 | Research proposal submitted (24-week plan) | `21CSE0158_L.B.Madhuranga.pdf`, defense slides |
| 13 Dec 2026 | Research brief consolidated; prototype named PRio | `PRio_Research_Brief.md` |
| 19 Dec 2026 | **Dataset found and explored** (AIDev on Hugging Face); 81 candidate repositories identified | `docs/01_AIDev_Exploration_Report.md`, `notebooks/01_explore_aidev.ipynb`, `data/exploration/pilot_candidate_repos.csv` |
| 20 Dec 2026 | **Validation plan** written; pilot notebook built; GitHub token set up; **200 PRs fetched** in Google Colab | `docs/02_Target_Validation_Plan.md`, `notebooks/02_fetch_pilot_prs.ipynb`, `PRio_pilot_outputs/` |
| 20 Dec 2026 | Pilot analysed; **bug 1 fixed** (3 bot accounts counted as humans) | `docs/03_Pilot_Results_Explained.md`, `PRio_pilot_outputs/corrected_v2/` |
| 27 Dec 2026 | **30-PR manual audit**: 93.3% → **100%** after **bug 2 fixed** (co-author reviews were dropped) | `corrected_v2/validation/target_audit_sheet.csv` |
| 27 Dec 2026 | **Bug 3 fixed** (empty approvals slipped into the labelling sheet) | Regenerated `comment_labelling_sheet.csv` |
| 29 Dec 2026 | **Comment labelling**: independent senior engineer vs. AI rater, **κ = 0.91** | `validation_scores.json` |
| 29 Dec 2026 | **Feasibility report** finalised for the supervisor | `docs/04_Feasibility_Report.md`, `docs/PRio_Milestone1_Feasibility_Report.pdf` |

**In short:** the data source is confirmed, data collection works end to end, the review-effort target has been validated in four ways, and three measurement errors were found and fixed **before** any model was built.

---

## 3. Folder structure

```
Research/
├── README.md                              ← this file
├── PRio_Research_Brief.md                 ← background, history of the topic, dataset notes
├── 21CSE0158_L.B.Madhuranga.pdf           ← SUBMITTED PROPOSAL (source of truth)
├── 21CSE0158_Proposal Defense .pptx       ← proposal defense slides
├── (older drafts: *.docx, earlier proposal PDF; superseded)
│
├── docs/
│   ├── 01_AIDev_Exploration_Report.md     ← dataset versions, sparsity finding, 81 candidate repos
│   ├── 02_Target_Validation_Plan.md       ← the four validation layers and rules
│   ├── 03_Pilot_Results_Explained.md      ← every pilot output explained in simple words
│   ├── 04_Feasibility_Report.md           ← final Milestone 1 report
│   └── PRio_Milestone1_Feasibility_Report.pdf  ← same report as a PDF, for the supervisor
│
├── notebooks/
│   ├── 01_explore_aidev.ipynb             ← profiles AIDev, finds candidate repos (Colab)
│   └── 02_fetch_pilot_prs.ipynb           ← samples 200 PRs, fetches from GitHub, computes targets,
│                                             exports validation sheets, runs construct checks (Colab)
│
├── data/exploration/
│   └── pilot_candidate_repos.csv          ← 81 repos with both human and agent PRs and active review
│
└── PRio_pilot_outputs/
    ├── data/pilot/                        ← ORIGINAL Colab run (kept as the record)
    │   ├── pilot_sample.csv               ← the 200 sampled PRs
    │   ├── raw/*.json                     ← untouched GitHub responses (audit trail; never edit)
    │   ├── pilot_events.csv               ← every review/comment (1,230 rows)
    │   └── pilot_prs.csv                  ← one row per PR (original rules)
    ├── validation/                        ← ORIGINAL sheets (before fixes)
    └── corrected_v2/                      ← ✅ USE THIS: all fixes applied
        ├── data/pilot_prs.csv             ← final targets per PR
        ├── data/pilot_events.csv          ← events with corrected actor labels
        └── validation/
            ├── target_audit_sheet.csv     ← 30-PR audit, completed (100%)
            ├── comment_labelling_sheet.csv← 50 comments, rater 1 + rater 2 labels
            ├── comment_labelling_CLAUDE_labels_…csv ← AI-rater labels
            ├── comment_labelling_KEY_…csv ← script's automatic flag per comment
            ├── comment_labelling_RATER2_blank.csv + RATER2_instructions.txt
            ├── construct_convergent.csv   ← Spearman correlations
            ├── construct_known_groups*.csv← group comparisons + Mann-Whitney tests
            ├── data_quality_summary.json  ← counts, exclusions, rule changes
            └── validation_scores.json     ← ALL validation results in one place
```

---

## 4. Key results at a glance

### Data
- **AIDev** dataset (Queen's University SAIL lab, CC-BY-4.0). Only the **v3** version includes human PRs (6,618) next to agent PRs (33,596), so v3 is the PR source.
- **Human PRs have no review data in AIDev**, so all review data is fetched from the **GitHub REST API** with the same script for both groups.
- Across AIDev-pop, only **7.1%** of closed agent PRs got a human inline comment (Codex 0.8%), so the study focuses on **81 repositories where review actually happens** (2,988 human + 4,159 agent closed PRs).

### Pilot (200 PRs, 10 repositories, Jan–Jun 2025)

| Check | Result | Pass mark | Status |
|---|---|---|---|
| Data collection | 200/200 fetched, 0 missing | all | ✅ |
| Count accuracy (30-PR audit) | 93.3% → **100%** after fix | ≥ 95% | ✅ |
| Rater agreement (senior engineer vs. AI) | **κ = 0.91** (94% raw) | κ ≥ 0.60 | ✅ |
| Script filter: feedback vs. social | **83%** | ≥ 80% | ✅ |
| Script filter: substantive vs. minor | 57% | ≥ 80% | ❌ → target redefined |
| Convergent validity | ρ = 0.43–0.59 with rework, time, reviewers (p < 0.001) | positive, significant | ✅ |
| Known groups: bigger PRs → more review | p = 0.007 | p < 0.05 | ✅ |
| Known groups: security/config PRs → more review | p = 0.027 | p < 0.05 | ✅ |

### What the pilot found (descriptive, not final results)

| Group | n | Real feedback (T_A) | With requester steering | Merged |
|---|---|---|---|---|
| Human | 100 | 37% | 37% | 87% |
| Devin | 37 | 49% | 54% | 54% |
| Cursor | 11 | 36% | 36% | 73% |
| Copilot | 30 | 27% | **77%** | 73% |
| OpenAI Codex | 22 | 18% | 18% | 59% |

- Only **about 1 PR in 3** gets real written review feedback; many are approved with a single click.
- **62% of PRs closed without merging got no human review at all**: they were ignored, not rejected after review.
- Copilot's number jumps from 27% to 77% when the **requester's steering comments** are counted.
- Among commented PRs, agent PRs got a larger share of **substantive** comments (56% vs 36%).

---

## 5. How the target is measured

**Target = what the model will predict.** Here that's how much *human review effort* a PR received. It's measured **after** the PR is reviewed, and it's never used as an input.

### Step 1: label every person on the PR

| Class | Who | Counted as review effort? |
|---|---|---|
| author | opened the PR (for Copilot/Devin, the bot) | ❌ |
| bot | github-actions, vercel, codecov, robobun, CLAassistant… | ❌ |
| ai_reviewer | CodeRabbit, Copilot reviewer, Qodo, Graphite, Cursor bot… | ❌ |
| requester | human who asked the agent to do the work (**steering**) | separately |
| co_author | human who also pushed a commit (e.g. a maintainer fixing something) | ✅ (fixed on 27 Dec) |
| human_reviewer | anyone else | ✅ |

### Step 2: count only inside the observation window
From PR creation to **min(close time, creation + 30 days)**. A comment written months after closing isn't review effort for that PR.

### Step 3: compute the targets

| ID | Meaning | Type | Role |
|---|---|---|---|
| **T_A** | PR received ≥1 **real (non-social)** written comment or review from a human reviewer | yes/no | **primary** |
| T_A_incl_requester | same, with requester steering counted | yes/no | sensitivity check |
| T_B | number of human inline (code-line) comments | count | secondary |
| T_C | inline + discussion + reviews + changes-requested | count | secondary |

**Why a yes/no primary target?** Because counts are "zero-heavy": T_B = 0 for 77% of PRs. A count model would mostly learn to predict zero. A yes/no question ("will this PR need real review?") is stable and directly useful for ranking.

---

## 6. Deep dive: Cohen's kappa

### 6.1 The problem kappa solves
We needed to check that "real feedback" is **objective**, meaning different people label the same comment the same way. The obvious measure is **raw agreement**: the share of comments where two raters chose the same label. But raw agreement has a flaw: **some agreement happens by pure luck.**

Imagine two raters who don't read the comments at all and just pick labels at random, using the labels as often as they normally would. They'll still "agree" on some comments. If one label is very common (say 90% of comments are "social"), two lazy raters who always say "social" will agree 90% of the time while understanding nothing.

**Cohen's kappa (κ)** corrects for this. It asks: *"Of all the agreement that was possible beyond luck, how much did the raters actually achieve?"*

### 6.2 The formula

$$\kappa = \frac{p_o - p_e}{1 - p_e}$$

- **p_o (observed agreement):** the share of items where the two raters gave the same label.
- **p_e (expected agreement by chance):** the agreement you'd expect if both raters labelled randomly, each keeping their own label frequencies.
- **1 − p_e:** the maximum agreement possible *above* chance.
- **p_o − p_e:** the agreement actually achieved *above* chance.

So kappa is "achieved extra agreement ÷ possible extra agreement".

### 6.3 Our data, step by step

**The confusion matrix** (rows = senior engineer, rater 2; columns = AI rater):

| Rater 2 ↓ / AI → | substantive | minor | social | Row total |
|---|---|---|---|---|
| **substantive** | **21** | 1 | 1 | 23 |
| **minor** | 1 | **12** | 0 | 13 |
| **social** | 0 | 0 | **14** | 14 |
| **Column total** | 22 | 13 | 15 | **50** |

The **diagonal** (bold) is where they agreed: 21 + 12 + 14 = **47**.

**Step 1: observed agreement.**
p_o = 47 / 50 = **0.94**

**Step 2: chance agreement.** For each label, multiply how often rater 2 used it by how often the AI used it, then add up:

| Label | Rater 2 share | AI share | Both by chance |
|---|---|---|---|
| substantive | 23/50 = 0.46 | 22/50 = 0.44 | 0.46 × 0.44 = 0.2024 |
| minor | 13/50 = 0.26 | 13/50 = 0.26 | 0.26 × 0.26 = 0.0676 |
| social | 14/50 = 0.28 | 15/50 = 0.30 | 0.28 × 0.30 = 0.0840 |
| **p_e** | | | **0.354** |

So even random labelling with these habits would agree about 35% of the time.

**Step 3: kappa.**
κ = (0.94 − 0.354) / (1 − 0.354) = 0.586 / 0.646 = **0.907 ≈ 0.91**

### 6.4 How to read the value

| κ | Landis & Koch (1977) interpretation |
|---|---|
| < 0 | worse than chance (systematic disagreement) |
| 0.00 – 0.20 | slight |
| 0.21 – 0.40 | fair |
| 0.41 – 0.60 | moderate |
| 0.61 – 0.80 | substantial ← our pass mark (≥ 0.60) |
| **0.81 – 1.00** | **almost perfect ← our result: 0.91** |

**Meaning:** after removing lucky matches, the two raters achieved 91% of the best possible agreement. The three labels are clear enough that an experienced engineer and an independent AI rater classify comments almost identically.

### 6.5 The same data, two simpler questions
Kappa can also be computed after merging labels into two groups:

| Question | Raw agreement | κ |
|---|---|---|
| Three labels | 94% | 0.91 |
| Substantive vs. not | 94% | 0.88 |
| Real feedback (substantive + minor) vs. social | 98% | 0.95 |

### 6.6 The three disagreements (and why they're reasonable)
1. `/backport to release/9.2`: the engineer said *substantive* (it triggers real work); the AI said *social* (a bot command, no review content).
2. A comment tagged "[nits]" that also explained a shell behaviour: *substantive* vs. *minor*.
3. "Add a snapshot of actual captured rawSql to ensure it's working": *minor* vs. *substantive*.

These are genuine borderline cases, not misunderstandings, which is what you'd expect at κ = 0.91.

### 6.7 Limits of kappa (good to mention in the viva)
- **The prevalence paradox:** if one label is very rare or very common, kappa can be low even when raw agreement is high. Our labels are balanced (23 / 13 / 14), so this isn't a problem here.
- **It treats all disagreements as equally bad.** Confusing *substantive* with *minor* is less serious than confusing *substantive* with *social*. **Weighted kappa** handles ordered labels (social < minor < substantive). Two of our three disagreements are between neighbouring labels, so weighted kappa is slightly higher: **0.91 (linear) to 0.92 (quadratic)**.
- **Two raters only.** For three or more raters, use **Fleiss' kappa** or **Krippendorff's alpha**.
- **Sample size.** 50 items is a standard pilot size. A bootstrap 95% confidence interval for our kappa is about **0.79 to 1.00**, so even the lowest plausible value is well above the 0.60 threshold.

### 6.8 How the raters were set up (transparency)
- **Rater 2:** the student's industry supervisor, a senior software engineer, labelling from a **blank copy** that showed no other labels.
- **AI rater:** Claude (an LLM), which labelled the comments **before** any human labelling; its labels were stored in a separate file.
- **Rater 1 (student):** the student's labels turned out **identical** to the AI rater's (50/50). A perfect match on every borderline case can't be treated as independent, so the reported kappa uses **rater 2 vs. the AI rater** only. Reporting it this way is honest and defensible.

**How to write it in the thesis:**
> *"Fifty review comments were labelled independently by a senior software engineer and an LLM rater. Inter-rater agreement was almost perfect (Cohen's κ = 0.91; 94% raw agreement)."*

---

## 7. Deep dive: the other statistics used

### 7.1 Raw agreement / match rate
The simplest check: the share of cases where two answers are identical. Used for the **30-PR audit** (script count vs. hand count). It's appropriate there because counts aren't guesses between labels; a count is either right or wrong, so there's no "luck" to correct for.
- Before the fix: 28/30 = **93.3%** (below the 95% pass mark).
- After the fix: 30/30 = **100%**.

**Why 95%?** The counting is mechanical, so near-perfect accuracy is expected. A lower bar would let systematic errors (like the co-author bug) slip into thousands of PRs.

### 7.2 Spearman's rank correlation (ρ, "rho")
**Question it answers:** *when one number goes up, does the other tend to go up too?*

- It works on **ranks** (1st, 2nd, 3rd…) instead of raw values, so it isn't thrown off by outliers (one PR with 50 comments) or by data that isn't bell-shaped. Review counts are exactly that kind of data, so Spearman is the right choice over Pearson.
- The range is −1 to +1:

| |ρ| | Strength |
|---|---|
| 0.0 – 0.1 | none |
| 0.1 – 0.3 | weak |
| 0.3 – 0.5 | moderate |
| 0.5 – 0.7 | strong |
| 0.7 – 1.0 | very strong |

**Our use (convergent validity):** if "number of human comments" really measures review effort, it should rise together with *other, independent* signs of effort:

| Target vs. … | ρ | Reading |
|---|---|---|
| commits pushed after first feedback (rework) | 0.43–0.44 | moderate ✅ |
| hours from first feedback to close | 0.46–0.59 | moderate to strong ✅ |
| distinct reviewers | 0.43–0.58 | moderate to strong ✅ |
| "changes requested" reviews | 0.25–0.33 | weak to moderate (only 8 such reviews) |

All are significant (p < 0.001). The composite T_C correlates 0.88 with reviewer count partly **by construction**, because T_C contains reviews, so that number isn't used as evidence.

### 7.3 p-value
**Question it answers:** *if there were really no effect, how surprising would our result be?*

- A p-value of 0.007 means: if bigger PRs didn't really get more review, a difference as large as ours would appear by chance only 0.7% of the time.
- Convention: **p < 0.05** counts as "statistically significant".
- What it does **not** say: how big or important the effect is. Always report the effect itself too (e.g. 16% → 60% substantive review from XS to L PRs).
- With only 200 PRs, small real effects may not reach p < 0.05; that's why "tests" and "docs-only" results are reported as *direction only*.

### 7.4 Mann-Whitney U test
**Question it answers:** *do values in group A tend to be higher than in group B?*

- It's a **rank-based** test (no assumption of normal data), the partner of Spearman for comparing two groups.
- It's **one-sided** when we have a clear expectation (e.g. "security PRs get **more** review").

**Our results (known-groups validity):**

| Expectation | p | Verdict |
|---|---|---|
| Larger PRs get more review | 0.007 | ✅ confirmed |
| Security/config PRs get more review | 0.027 | ✅ confirmed |
| Docs-only PRs get less | 0.84 | ⚪ only 9 such PRs, inconclusive |
| Unmerged PRs get more review | 0.999 | ❌ the opposite: most were ignored |

The last "failure" is informative, not a problem: **"closed without merge" doesn't mean "hard to review"**. It usually means nobody looked at the PR. That's a finding in itself.

### 7.5 Agreement of the automatic filter (accuracy)
We compared the script's automatic "trivial / non-trivial" flag with the 47 comments where both raters agreed:
- **Feedback vs. social: 83%** ✅ (pass mark 80%). The script can be trusted for this question.
- **Substantive vs. minor: 57%** ❌. The script counts renames, nits and bot commands as substantive.

→ **Decision D6:** the primary target is defined as *real (non-social) feedback*, the question the script answers reliably. A "substantive-only" target would need a better classifier (e.g. an LLM validated on these labels) and is left as future work.

**Why 80%?** The target will be computed automatically for thousands of PRs that nobody will check by hand. 80% is a common minimum for an automatic labeller in software engineering studies; below it, too much noise enters the target.

---

## 8. Deep dive: research-design concepts

| Concept | Plain meaning | Where it appears here |
|---|---|---|
| **Pilot study** | A small trial run to test the method before the real study | 200 PRs before ~7,100 |
| **Proxy** | A measurable stand-in for something hard to measure directly | Comment counts as a proxy for "review effort" |
| **Construct validity** | Does the measurement capture the concept it claims to? | Sections 7.2 (convergent) and 7.4 (known groups) |
| **Convergent validity** | A measure should agree with other measures of the same thing | Comments ↔ rework, time, reviewers |
| **Known-groups validity** | A measure should differ between groups that obviously differ | Big vs. small PRs, security vs. not |
| **Inter-rater reliability** | Do independent people apply the labels the same way? | κ = 0.91 |
| **Measurement accuracy** | Did the tool count correctly? | 30-PR audit, 100% |
| **Ground truth / gold standard** | The trusted "correct answer" used to check a tool | Hand counts from GitHub pages; consensus labels |
| **Stratified sampling** | Pick samples from each sub-group so none is missed | Audit sheet: human/agent × zero/low/high effort |
| **Random seed (42)** | Fixes the random choices so anyone gets the **same** sample | Pilot sample, audit and labelling sheets |
| **Observation window** | Only count activity within a fixed time after the PR opens | Creation → min(close, +30 days) |
| **Data leakage** | Accidentally giving the model information from the future | Review counts and "mixed" provenance are **never** inputs |
| **Provenance** | Who or what wrote the code: human, AI agent, or mixed | The key variable of RQ1 |
| **Mixed provenance** | An agent PR that later received human commits | 28 of 100 agent PRs in the pilot |
| **Requester steering** | The human who assigned the agent talks to it through PR comments | Copilot 27% → 77% |
| **Confounding** | A hidden factor that explains a difference | Each agent lives mostly in its own repos → compare within repos |
| **Sensitivity analysis** | Repeat the analysis with different definitions to see if results hold | T_A, T_B, T_C, T_A_incl_requester |
| **Ablation** | Remove one feature group and see how much performance drops | RQ2 (later) |
| **Null result** | "No improvement found": still a valid scientific answer | H0 in the proposal |
| **Reproducibility** | Others can re-run the work and get the same numbers | Notebooks, fixed seed, raw JSON kept |

### The four validation layers (the logic behind Milestone 1)
1. **Did we count correctly?** → 30-PR manual audit (accuracy) ✅
2. **Do the numbers mean real review effort?** → comment labelling (κ) + convergent and known-groups checks ✅
3. **Is the measurement fair and leak-free?** → same script for both groups, fixed window, no future information ✅
4. **Does the conclusion depend on one definition?** → sensitivity analysis across T_A/T_B/T_C (in the experiment phase) ⏳

### Bugs found by validation (and why that's a good thing)

| # | Bug | Found by | Effect | Fix |
|---|---|---|---|---|
| 1 | `robobun`, `CLAassistant`, `ghost` counted as human reviewers | actor-label check | 26 PRs inflated (esp. Bun) | permanent bot exclusion list |
| 2 | Reviewers who also pushed a commit had their reviews dropped | 30-PR audit (rows 24, 29) | 5 PRs under-counted; Devin 38% → 49% | co-author reviews count |
| 3 | Empty approvals appeared as "comments" in the labelling sheet | preparing the labelling | 22 of 50 items unlabelable | filter empty texts |

Finding and fixing these **before** modelling is exactly what validation is for. It's strong evidence for the thesis that the measurements were checked carefully.

---

## 9. How to reproduce the work

**Tools:** Google Colab (free), a GitHub account. No local installation is needed.

1. **Explore the dataset:** open `notebooks/01_explore_aidev.ipynb` in Colab → *Run all*. It reads AIDev v3/v5 from Hugging Face and writes the candidate-repo list.
2. **Create a GitHub token:** GitHub → Settings → Developer settings → Personal access tokens → *Fine-grained* → "Public repositories (read-only)". No other permissions are needed.
3. **Run the pilot:** open `notebooks/02_fetch_pilot_prs.ipynb` in Colab. Add the token in the 🔑 **Secrets** panel as `GITHUB_TOKEN` (never paste it into a cell) → *Run all* (~15 minutes). Results are saved in `/content/PRio` and downloaded as a zip.
4. **Validation sheets:** fill `target_audit_sheet.csv` and `comment_labelling_sheet.csv` (rules in `docs/03_Pilot_Results_Explained.md`, sections 10–11), then run the notebook's scoring section.

**Fixed settings (for identical results):** seed 42; PRs created 1 Jan – 30 Jun 2025; 10 agent + 10 human PRs per repository; 30-day observation window; AIDev `@v3` (PRs) and `@v5` (corrected review tables).

---

## 10. Decisions for the supervisor

| # | Decision | Recommendation |
|---|---|---|
| D1 | Dataset version | AIDev **v3** PR universe + GitHub API for all review data |
| D2 | Primary target | **Binary T_A**; T_B and T_C as secondary and sensitivity |
| D3 | Scope | Closed PRs, Jan–Jun 2025, 81 active-review repositories, within-repo comparison |
| D4 | Requester steering | Exclude from the primary target; report both ways |
| D5 | Claude Code | Exploratory subgroup (too few PRs) |
| D6 | "Real feedback" | **Non-social feedback** (filter 83%, κ = 0.91); substantive-only as future work |
| D7 | Second rater | Independent senior engineer + LLM rater, reported transparently |

---

## 11. Next steps

| Proposal weeks | Work | Output |
|---|---|---|
| 8–9 | Supervisor meeting and sign-off on D1–D7 | Approved design |
| 9–11 | `03_fetch_full_dataset.ipynb`: all ~7,100 closed PRs from the 81 repos (~9 h with token, in chunks); **structured literature review** (30–40 papers) | Full dataset; lit-review chapter |
| 12–14 | Features: change size, complexity (Lizard), security (Semgrep), author history *before* each PR, provenance | Feature table + leakage checks |
| 15–18 | Baseline vs. provenance-aware models (Random Forest, Gradient Boosting); time and repository splits; RQ2–RQ5 | Results = the research contribution |
| 19–20 | PRio Streamlit dashboard (0–100 priority score, ranking, explanations) | Prototype |
| 21–24 | Thesis writing, final presentation; then a paper (e.g. ICARC 2028 / SCSE / EASE) | Thesis + publication |

---

## 12. Glossary
- **PR (pull request):** a proposed code change waiting for review and merge.
- **Agentic PR:** a PR opened by an AI coding agent.
- **Review / inline comment / discussion comment:** a review submission ("approved", "changes requested", "reviewed") / a comment attached to a code line / a normal conversation comment.
- **Feature:** an input the model uses (e.g. lines changed).
- **Target:** the output the model predicts (here, review effort).
- **AIDev:** the public dataset of AI-agent PRs on GitHub used in this study.
- **GitHub REST API:** GitHub's official way for programs to read PR data.
- **Token:** a password-like key that lets a program use the API (5,000 requests/hour instead of 60).
- **Colab:** Google's free online Python notebook environment.
- **κ (kappa):** agreement between two raters beyond chance (section 6).
- **ρ (rho):** Spearman rank correlation (section 7.2).
- **p-value:** how surprising a result would be if there were no real effect (section 7.3).

## 13. References
- Cohen, J. (1960). A coefficient of agreement for nominal scales. *Educational and Psychological Measurement*, 20(1), 37–46.
- Landis, J. R., & Koch, G. G. (1977). The measurement of observer agreement for categorical data. *Biometrics*, 33(1), 159–174.
- Li, H., Zhang, H., & Hassan, A. E. (2025). The Rise of AI Teammates in Software Engineering (SE) 3.0. arXiv:2507.15003. Dataset: `huggingface.co/datasets/hao-li/AIDev`.
- Pansuriya et al. (2026). Predicting Acceptance and Review Effort in Human and Agent Pull Requests. arXiv:2607.12057 (proposal ref. [19]).
- Minh et al. (2026). Early-Stage Prediction of Review Effort in AI-Generated Pull Requests. MSR 2026, arXiv:2601.00753 (proposal ref. [20]).
- Spearman, C. (1904). The proof and measurement of association between two things. *American Journal of Psychology*, 15(1), 72–101.
- Mann, H. B., & Whitney, D. R. (1947). On a test of whether one of two random variables is stochastically larger than the other. *Annals of Mathematical Statistics*, 18(1), 50–60.
