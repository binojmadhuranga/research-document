# 03 — Pilot Results Explained (Output by Output)
*PRio / SE 8101 — L.B. Madhuranga (21CSE0158) · 20 Dec 2026*
*Source: `PRio_pilot_outputs/` (Colab run, 20 Dec 2026) + corrected version in `PRio_pilot_outputs/corrected_v2/`*

---

## 0. The big picture in one minute

Your research asks: **"Does knowing that a PR was written by an AI agent help us predict how much human review it needs?"**

To answer it, you need two things for every PR:
1. **Inputs (features):** things known when the PR is opened, such as size, files, complexity, security, author history, and *who wrote it* (human or AI).
2. **Output (target):** how much human review it actually got.

The pilot tests the **output** part on 200 PRs. Can we measure "human review effort" correctly and fairly? Everything in `PRio_pilot_outputs/` is about that question.

**Short answer from the pilot: yes, with one bug fixed and two lessons learned.**

---

## 1. How the folder is organised

```
PRio_pilot_outputs/
├── data/pilot/
│   ├── pilot_sample.csv        ← which 200 PRs were chosen
│   ├── raw/  (200 .json files) ← everything GitHub returned, untouched
│   ├── pilot_events.csv        ← every review/comment, one row each (1,230 rows)
│   └── pilot_prs.csv           ← one row per PR with all targets (200 rows)
├── validation/
│   ├── data_quality_summary.json
│   ├── actor_labels_check.csv
│   ├── construct_convergent.csv
│   ├── construct_known_groups.csv
│   ├── construct_known_groups_tests.csv
│   ├── target_audit_sheet.csv                         ← YOU fill this
│   ├── comment_labelling_sheet.csv                    ← YOU + classmate fill this
│   ├── comment_labelling_KEY_do_not_open_before_labelling.csv
│   └── validation_scores.json  ← empty "{}" until the sheets are filled
└── corrected_v2/               ← same files after the bot fix (USE THESE)
```

Think of it as a pipeline: **sample → raw → events → PRs → checks → sheets**.

---

## 2. `pilot_sample.csv`: which PRs were chosen

**What it is:** a list of 200 PRs: repo, PR number, human or agent, which agent, author, dates.

**How they were chosen:**
- From AIDev v3, closed PRs only, created January–June 2025.
- 10 repos; from each repo, up to 10 agent PRs and 10 human PRs, picked randomly with a fixed seed (42), so anyone re-running gets **the same 200**.

**What came out:**

| Repo | Human | Agent | Which agent |
|---|---|---|---|
| airbytehq/airbyte | 10 | 10 | Devin |
| calcom/cal.com | 10 | 10 | Devin |
| liam-hq/liam | 10 | 10 | Devin 9, Codex 1 |
| novuhq/novu | 10 | 10 | Devin 8, Cursor 1, Codex 1 |
| dotnet/aspire | 10 | 10 | Copilot |
| microsoft/vscode | 10 | 10 | Copilot |
| mlflow/mlflow | 10 | 10 | Copilot |
| getsentry/sentry | 10 | 10 | Cursor |
| oven-sh/bun | 10 | 10 | Codex |
| prebid/Prebid.js | 10 | 10 | Codex |
| **Total** | **100** | **100** | Copilot 30 · Devin 37 · Codex 22 · Cursor 11 · Claude Code 0 |

**What it means:**
- ✅ Balanced: 100 vs 100, same repos, same months.
- ⚠ **Claude Code: 0 PRs.** It had very few PRs in these repos in early 2025. Report it as a limitation, or later add a repo where Claude Code is common.
- ⚠ **Each agent lives mostly in its own repos.** All Codex PRs come from bun and Prebid.js, and all Cursor PRs from sentry. A difference between "Codex" and "Copilot" could therefore really be a difference between *projects*. **Lesson:** in the real experiment, always compare agent PRs with human PRs **inside the same repo**, and use repo as a control or split variable. Your proposal's RQ4 (unseen repositories) already points this way.

---

## 3. `raw/*.json`: the untouched evidence (200 files)

**What it is:** one file per PR, exactly as GitHub returned it, with 6 parts:

| Part | What it holds | Example use |
|---|---|---|
| `pull` | Title, author, dates, size, assignees, description | Size features, who the requester is |
| `files` | Every changed file with lines added/removed | Sensitive paths, docs-only, tests |
| `reviews` | Each review: Approved / Changes requested / Commented | Review counts |
| `review_comments` | Comments on specific lines of code | Inline comment count (T_B) |
| `issue_comments` | Normal conversation comments | Discussion count |
| `commits` | Each commit, who made it and when | Rework after feedback, mixed authorship |

**Why keep it:** this is your **audit trail**. If an examiner asks "how do you know PR #X had 3 reviews?", you open its JSON. Never edit these files. Later steps (complexity, Semgrep, author history) will also be built from them, without calling GitHub again.

---

## 4. `pilot_events.csv`: every review action, one row each (1,230 rows)

**What it is:** all reviews and comments from all 200 PRs, flattened into one table. Each row has:
- **kind:** review / inline_comment / discussion_comment
- **actor** and **actor_class:** who did it, and what kind of person or bot they are
- **state:** for reviews, APPROVED / CHANGES_REQUESTED / COMMENTED / DISMISSED
- **in_window:** whether it happened between PR creation and close (max 30 days)
- **trivial:** whether it's an empty, "LGTM" or "thanks" type message
- **body, url:** the text and a link

**Why it matters:** the targets are counted *from this table*, so if this table is right, the targets are right.

**What's inside (after the fix):**
- **40 events were outside the time window** and were excluded, for example a comment months after the PR closed. ✅ This is the window rule working.
- Human-reviewer events inside the window: **346**, made up of:
  - 214 reviews: 134 Approved, 66 Commented, 8 Changes requested, 6 Dismissed;
  - 99 inline comments;
  - 33 discussion comments.
- **53% of them are "trivial".** Most are **empty approvals**: 154 reviews have no text, often just a click on "Approve". So *real written feedback* is less common than raw counts suggest. This is why the main target (T_A) counts only **non-trivial** feedback.

---

## 5. `actor_labels_check.csv`: who is who (⚠ a bug was found here)

**What it is:** every account that appeared, with how the script classified it and how often.

| Class | Rows | Meaning | Counted as review effort? |
|---|---|---|---|
| author | 287 | Opened the PR | ❌ |
| bot | 250 | github-actions, vercel, netlify, codecov, changeset… | ❌ |
| ai_reviewer | 85 | Qodo, Copilot reviewer, Graphite, Cursor bot, CodeRabbit, Claude | ❌ |
| requester | 167 | Human who asked Copilot/Devin to do the work (steering) | Separately |
| co_author | 49 | Human who pushed code into someone else's PR | ❌ |
| human_reviewer | 392 | Everyone else | ✅ |

**🐞 The bug:** three accounts were wrongly counted as **human reviewers**, because GitHub lists them as normal users rather than bots:

| Account | What it really is | Rows | Where |
|---|---|---|---|
| `robobun` | Bun's build bot ("❌ your commit failed…") | 18 | oven-sh/bun |
| `CLAassistant` | Licence-agreement bot ("CLA assistant check") | 9 | airbyte, cal.com |
| `ghost` | GitHub's name for a **deleted account**; its comments read like AI summaries | 7 | liam, novu |

**Effect of the bug:** 26 PRs had wrong values, mostly in **oven-sh/bun**, which showed a fake 90% review rate.

**Fix (already applied):**
- the notebook now has a `KNOWN_BOT_USERS` list;
- `corrected_v2/` has the recomputed numbers;
- the sheets were regenerated without these accounts.

**Why this is good news:** this is *exactly* what the validation step exists for. You found and fixed a measurement error **before** building models on it. Write it in your thesis as: *"The pilot audit revealed three bot accounts registered as users; they were added to an exclusion list."* Examiners like this, because it shows your measurement was checked.

---

## 6. `pilot_prs.csv`: the main table (200 rows, one per PR)

This is the file your models will eventually learn from. Its columns fall into five groups.

**(a) Identity:** pr_id, repo, number, grp (human/agent), agent, url, author.

**(b) People roles:**
- `requesters`: who asked the agent.
- `co_authors` / `human_committers_after_creation`: humans who pushed code into the PR.
- `provenance`: `human` (100), `verified_agent` (72) or `mixed_after_creation` (28).
  - **28 agent PRs got human code pushed into them**: 12 Copilot, 13 Devin, 2 Cursor, 1 Codex. So "AI-written" is often really "AI + human". This supports your proposal's *mixed / uncertain provenance* group (RQ3).
  - ⚠ This is only known *after* the PR is opened, so it must **never be a model input**. It's only used to split results into subgroups.

**(c) Size and content (simple features for checks):**
- `loc_changed` (lines added + deleted), `changed_files`, `size_bucket` (XS ≤10, S ≤100, M ≤500, L >500);
- `touches_sensitive` (auth, SQL, config, CI…), `docs_only`, `touches_tests`.

Median lines changed: Devin **135**, Codex 46, Human 25, Cursor 24, Copilot 17. Devin PRs are clearly bigger.

**(d) Review measurements:**
- `h_*` columns are from human reviewers: inline, reviews, changes_requested, discussion, nontrivial, people.
- `req_*` columns are the same, but from requesters (steering).
- Extra effort signals: `commits_after_first_feedback`, `hours_to_first_feedback`, `hours_feedback_to_close`.

**(e) The four candidate targets:**

| Target | Plain meaning | Type |
|---|---|---|
| **T_A_substantive_review** *(main)* | Did a human reviewer write at least one real (non-trivial) comment? | Yes/No |
| T_A_incl_requester | Same, but steering by the requester also counts | Yes/No |
| T_B_human_inline | How many line-level comments humans wrote | Count |
| T_C_composite | Inline + discussion + reviews + changes-requested | Count |

### Results (corrected)

| Group | PRs | Any human review | **T_A** (real feedback) | T_A incl. steering | T_C average | Merged |
|---|---|---|---|---|---|---|
| Human | 100 | 75% | **36%** | 36% | 1.92 | 87% |
| Copilot | 30 | 60% | **27%** | **77%** | 1.63 | 73% |
| Devin | 37 | 59% | **38%** | 46% | 1.51 | 54% |
| Codex | 22 | 27% | **18%** | 18% | 1.09 | 59% |
| Cursor | 11 | 73% | **36%** | 36% | 2.36 | 73% |
| **All agents** | 100 | — | **30%** | 48% | 1.55 | — |
| **All** | 200 | 129 PRs (65%) | **66 PRs (33%)** | — | — | — |

### What these numbers mean, in plain words
1. **Only about 1 in 3 PRs gets real written review feedback**, even in these active, well-reviewed repos. Many PRs are approved with a single click.
2. **Copilot shows why "steering" matters.** Counting only independent reviewers, 27% of Copilot PRs get real feedback. Counting the person who assigned the task too, it's **77%**. That person talks to Copilot through PR comments ("fix the test", "use X instead"). Whether that counts as review is a **decision for your supervisor** (decision #4). The safe approach: main target without steering, and report the other as a sensitivity check.
3. **Codex PRs get the least review (18%).** Careful: they all come from 2 repos (bun, Prebid.js), so this may be a *project* effect, not an *agent* effect.
4. **Human PRs are merged more often (87%)** than agent PRs (54–73%).
5. **The target is "zero-heavy":**
   - T_B (inline comments) is 0 for **78%** of PRs. A count model on T_B alone would mostly be predicting zero, which is why T_A (yes/no) is the main target.
   - T_C is 0 for 36% of PRs, so it's usable as a secondary count.

These are pilot numbers from 200 PRs. They show the method works; they are **not** your research result yet.

---

## 7. `data_quality_summary.json`: the health check

| Item | Original | Corrected | Meaning |
|---|---|---|---|
| Sampled / fetched / missing | 200 / 200 / 0 | same | ✅ Every PR still exists on GitHub; no data loss |
| PRs with any human-reviewer activity | 149 | **129** | Dropped by 20 after removing the 3 bot accounts |
| PRs with substantive review (T_A) | 86 | **66** | Same reason |
| PRs with requester steering | 28 | 28 | Agent PRs where the requester gave real feedback |
| Agent PRs with human commits (mixed) | 28 | 28 | 28% of agent PRs are really human + AI |
| Events outside the window | 40 | 40 | Excluded by the 30-day / close-date rule |

**For your feasibility report:** fetching worked 100%, nothing was missing, and the exclusions are documented.

---

## 8. `construct_convergent.csv`: do our numbers move together? (Layer 2b)

**The idea:** if "number of human comments" really measures review effort, it should **go up together** with other signs of effort, such as more reviewers, more "changes requested", more commits after feedback, and a longer time from first feedback to close.

**The tool:** Spearman's ρ (rho), a number from −1 to +1:
- 0 means no relationship;
- 0.1–0.3 is weak;
- 0.3–0.5 is moderate;
- above 0.5 is strong.

**p-value:** the chance of seeing this just by luck. Below 0.05 counts as "real".

**Corrected results** (all p < 0.01):

| Target | vs. reviews | vs. reviewers | vs. changes requested | vs. commits after feedback | vs. hours to close |
|---|---|---|---|---|---|
| T_B (inline) | 0.63 | 0.44 | 0.22 | 0.47 | 0.46 |
| T_C (composite) | 0.93* | 0.90* | 0.27 | 0.45 | 0.58 |
| Non-trivial count | 0.60 | 0.58 | 0.31 | 0.46 | 0.51 |

*T_C contains reviews inside it, so 0.93 and 0.90 are partly "counting itself". Don't use those two as evidence.

**Meaning:** ✅ **Pass.** All targets rise with the independent effort signals: rework commits (≈0.46), time to close (≈0.5) and reviewer count. The weakest link is "changes requested" (0.2–0.3), because only 8 reviews used that button. Most reviewers comment instead. **This supports that the target measures real review effort.**

---

## 9. `construct_known_groups.csv` + `_tests.csv`: do the obvious cases behave as expected? (Layer 2c)

**The idea:** some PRs *should* need more review: bigger ones, security-related ones, rejected ones. If the target agrees, that's more evidence it's valid.

**Mann-Whitney test:** checks whether one group's values are generally higher than another's. p < 0.05 means yes.

**Corrected results:**

| Expectation | Result | p | Verdict |
|---|---|---|---|
| **Bigger PRs get more review** | T_A: XS 16% → S 31% → M 51% → L 45%; T_C: 1.06 → 1.61 → 1.88 → 3.65 | **0.033** | ✅ Confirmed |
| Security/config PRs get more | 39% vs 31% (T_A); 2.15 vs 1.61 (T_C) | 0.22 | ↗ Right direction, not significant (only 46 such PRs) |
| PRs that touch tests get more | 40% vs 29% | — | ↗ Right direction |
| Docs-only PRs get less | Only **9** docs-only PRs | 0.88 | ⚪ Too few to judge |
| **Rejected PRs get more** | Rejected: T_C 1.02; merged: 1.97 | 1.00 | ❌ **Opposite!** |

### The surprise: rejected PRs get *less* review
- 50 PRs were closed without merging. **70% of them got no human review at all**, and they stayed open a median of **207 hours (~9 days)** before being closed.
- Merged PRs: only 24% had no review, and they closed in a median of **6 hours**.

**Meaning:** most "rejected" PRs weren't rejected *after* a careful review. They were **ignored and later closed**: abandoned agent attempts, duplicates, stale PRs. So "closed without merge" ≠ "hard to review". Our expectation was wrong, not the target.

**What to do:**
- Don't use "rejected = more effort" as a validity check. Report this finding honestly; it's interesting in itself.
- Your main experiment should treat **"ignored" PRs separately**, or include "PR got reviewed at all?" as a first-stage question. The pilot already suggests that many AI PRs are simply never looked at.

**Small-sample note:** with 200 PRs, only big effects show up as "significant". Security PRs went in the right direction, but n=46 is too small to prove it. The full dataset (thousands of PRs) will settle it.

---

## 10. `target_audit_sheet.csv`: your job #1 (Layer 1: did the script count correctly?)

**What it is:** 30 PRs, chosen to mix human and agent PRs with zero, low and high effort, then shuffled. Use the version in `corrected_v2/validation/`, which is regenerated after the bot fix: 15 human, 7 Devin, 4 Codex, 3 Copilot, 1 Cursor.

**Columns:**
- `url`: click it to open the PR on GitHub.
- `author`, `requesters`: people **not** to count.
- `script_h_inline`, `script_h_reviews`, `script_h_discussion`, `script_h_people`: what the script counted.
- `manual_h_inline`, `manual_h_reviews`, `manual_h_discussion`, `manual_h_people`, `notes`: **you fill these.**

**How to count (per PR, about 3–5 minutes each):**
1. Open the URL.
2. **Only count humans** who are **not** the author, **not** listed in `requesters`, and **not** bots. Bots have `[bot]` or a "bot" badge; also skip robobun, CLAassistant and deleted ("ghost") users.
3. Only count things **between PR creation and close**.
4. Count:
   - **Reviews:** grey header boxes like "X approved these changes" / "X requested changes" / "X reviewed".
   - **Inline comments:** comments attached to code lines (visible under "Files changed", or inside review boxes); replies count too.
   - **Discussion comments:** normal comments in the Conversation tab.
   - **People:** how many different human reviewers.
5. Write anything strange in `notes`, e.g. "bot named like a person: xyz".

**Pass rule:** ≥ 95% of PRs match exactly. Every mismatch teaches you something; fix the rule and re-run. Example: robobun would have been caught right here.

---

## 11. `comment_labelling_sheet.csv`: your job #2 (Layer 2a: is the feedback real?)

**What it is:** 50 real human comments (25 from human PRs, 25 from agent PRs; 35 from reviewers, 15 from requesters), shuffled, with a link and the text. The corrected version contains **no** bot comments.

**What to do:** you and a classmate label each comment **separately**, without talking about it:

| Label | Use when the comment… | Examples |
|---|---|---|
| `substantive` | points to a real problem or decision | "This breaks when token is null", "Why is this sleep needed?", "Add a test for the empty case", "This SQL is slow" |
| `minor` | asks for small polish | "Rename x to count", "typo", "nit: spacing", "reword this doc line" |
| `social` | has no review content | "LGTM", "Thanks!", "@x please review", "merging now" |

Put labels in `rater1_label` (you) and `rater2_label` (classmate). Spell them exactly: `substantive`, `minor`, `social`.

**Why two people:** if two people agree on what counts as "real feedback", the label is objective, not just your opinion. **Cohen's kappa** measures agreement *beyond luck*. 0.60 or more is "substantial" and passes.

**Why the KEY file is hidden:** it holds the script's own guess (trivial or not). If you see it first, it may influence you. After labelling, the notebook compares the script's guess with your consensus (target: ≥ 80% agreement). That's the proof that **T_A can be computed automatically** for thousands of PRs.

---

## 12. `validation_scores.json`: empty for now

It shows `{}` because the sheets aren't filled yet. After you fill both sheets and run the notebook's section 9, it will show:
- match rate per count;
- % of PRs fully matching;
- raw agreement %, Cohen's kappa;
- auto-flag agreement %;
- % substantive overall and for human vs agent PRs.

These numbers go straight into your thesis's "Target validation" section.

---

## 13. Overall verdict of the pilot

| Question | Answer |
|---|---|
| Can we collect the data? | ✅ 200/200 fetched, 0 missing, ~15 min |
| Is the measurement fair? | ✅ Same script for both groups, same repos and months, fixed window |
| Did validation catch errors? | ✅ Yes: 3 bot-like accounts found and fixed |
| Does the target behave like effort? | ✅ Moderate–strong links with rework, time and reviewers; bigger PRs get more review |
| Anything surprising? | ⚠ Rejected PRs are mostly *ignored*, not heavily reviewed. Copilot steering changes the picture a lot |
| Is the sample good enough for the full study? | ⚠ Mostly. Needs within-repo comparison; Claude Code missing; Cursor small |

### Five lessons that change the full study
1. **Keep the bot exclusion list growing**, and check `actor_labels_check.csv` every time you scale up.
2. **Main target = T_A (real written feedback, yes/no)**; T_C as the secondary count; T_B only as a sensitivity check (78% zeros).
3. **Report with and without requester steering** (Copilot 27% vs 77%).
4. **Compare agents with humans inside the same repo**, and test on unseen repos (RQ4), so project effects aren't mistaken for agent effects.
5. **"Ignored" PRs are their own phenomenon.** Consider a two-step view: (1) will the PR get reviewed at all? (2) if yes, how much? Report the "70% of closed-unmerged PRs got no review" finding.

---

## 14. What to do next (in order)
1. ✅ *Done by Claude:* bug fixed, corrected outputs in `corrected_v2/`, notebook updated.
2. **You:** fill `corrected_v2/validation/target_audit_sheet.csv` (30 PRs, ~2 hours).
3. **You + classmate:** fill `corrected_v2/validation/comment_labelling_sheet.csv` (50 comments, ~45 min each, separately).
4. Send both back and Claude computes the scores.
5. Claude writes the **feasibility report**; you meet **Mr. Herath** with the 5 decisions:
   - dataset version: v3 + GitHub API;
   - main target: T_A;
   - scope: same-repo, Jan–Jun 2025, closed PRs;
   - steering: report both ways;
   - Claude Code: exploratory.
6. Then scale up to the 81 candidate repos (Phase 2 of the roadmap).

### Glossary
- **PR (pull request):** a proposed code change waiting for review.
- **Target:** what the model tries to predict (here, review effort).
- **Feature:** information the model uses to predict it.
- **Proxy:** a measurable stand-in for something hard to measure directly.
- **Observation window:** the time span in which activity is counted.
- **Spearman ρ:** strength of a "goes up together" relationship (−1 to +1).
- **p-value:** chance the pattern is just luck (< 0.05 = probably real).
- **Mann-Whitney test:** checks whether one group's values tend to be higher than another's.
- **Cohen's kappa:** agreement between two raters beyond luck (≥ 0.60 = good).
- **Data leakage:** accidentally giving the model information from the future (e.g. mixed provenance, review counts).
- **Provenance:** who or what wrote the code (human, AI agent, or mixed).
