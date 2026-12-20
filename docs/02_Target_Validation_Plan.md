# 02 — Target Validation Plan & How to Run the Pilot
*PRio / SE 8101 — L.B. Madhuranga (21CSE0158) · 20 Dec 2026*

The review-effort target is a **proxy**, not ground truth: it is observable human review activity used to stand in for "how much human review attention a PR needs". It is validated in four layers. Layers 1–3 happen in the pilot (`notebooks/02_fetch_pilot_prs.ipynb`); layer 4 happens in the experiment.

---

## How to run the pilot (≈1 hour of your time)
1. **Create a GitHub token:** GitHub → Settings → Developer settings → Personal access tokens → *Fine-grained tokens* → Generate. Repository access: **Public repositories (read-only)**. No other permissions.
2. **Open Colab:** File → Upload notebook → `notebooks/02_fetch_pilot_prs.ipynb`.
3. **Add the token as a secret:** 🔑 icon in the left sidebar → *Add new secret* → name `GITHUB_TOKEN`, paste the token, switch on *Notebook access*. Never paste the token into a cell or a chat.
4. **Runtime → Run all.** Allow Google Drive access when asked, so outputs are saved to `MyDrive/PRio/`. Fetching ~200 PRs takes ~10–15 min and is cached, so you can re-run safely.
5. Copy the `PRio/` outputs from Drive into this Research folder (`data/pilot/`, `validation/`).
6. Fill the two sheets (below), put them back in `validation/` with the **same names**, and run section 9 of the notebook.

## What the notebook decides (fixed *before* looking at results)
| Rule | Setting |
|---|---|
| PR universe | AIDev **v3** (only version with human PRs), closed PRs only |
| Pilot repos | 10 repos covering Devin, Copilot, Codex, Cursor (+ Claude Code in mlflow) |
| Sample | 10 agent + 10 human PRs per repo, random seed 42 |
| Time window | PRs created 1 Jan – 30 Jun 2025 (overlap of both groups) |
| Measurement | **Same GitHub API code for both groups** |
| Observation window | From PR creation to min(close, creation + 30 days) |
| Excluded actors | PR author, bots, AI reviewers (CodeRabbit, Copilot reviewer, Qodo, Gemini…) |
| Requester | Human who asked the agent (assignee / "Requested by @x"). Counted **separately** as *steering* |
| Mixed provenance | Human commits on an agent PR → `mixed_after_creation` (subgroup only, never a model input) |

### Candidate targets (layer 4 compares all of them)
| ID | Definition | Type |
|---|---|---|
| **T_A** *(primary)* | PR received ≥1 **non-trivial** comment/review from a human reviewer | Binary |
| T_A_incl_requester | Same, but requester steering also counts | Binary (sensitivity) |
| T_B | Number of human inline review comments | Count |
| T_C | Inline + discussion comments + reviews + changes-requested | Count (composite) |

---

## Layer 1 — Measurement accuracy: did the script count correctly?
**File:** `validation/target_audit_sheet.csv`: 30 PRs, stratified (human/agent × zero/low/high effort) and shuffled.

For each row:
1. Open the PR link → *Conversation* tab and *Files changed* tab.
2. Count only activity from **humans who are not the PR author, not the requester (column `requesters`) and not bots**, between PR creation and close:
   - `manual_h_inline`: comments attached to lines of code (in *Files changed* or "reviewed" threads; replies count).
   - `manual_h_reviews`: review submissions (Approved / Changes requested / Commented headers).
   - `manual_h_discussion`: normal comments in the Conversation tab.
   - `manual_h_people`: distinct human reviewers.
3. Note anything odd in `notes`, e.g. "deleted comment" or "bot named like a person".

**Pass:** ≥ 95 % of PRs match on all counts. Every mismatch is listed in `audit_mismatches.csv`: fix the rule (usually the bot list) and re-run.

## Layer 2 — Construct validity: does it measure review effort?
**(a) Is the effort substantive? (needs a second person)**
`validation/comment_labelling_sheet.csv` holds 50 human comments (half human PRs, half agent PRs). You and a classmate label each one **independently**, without discussing:

| Label | Meaning | Examples |
|---|---|---|
| `substantive` | Points to a real problem or decision | bug, logic, edge case, design, security, missing test, performance, "why is this needed?" |
| `minor` | Small polish | naming, style, typo, nit, doc wording |
| `social` | No review content | "LGTM", "thanks", "ping @x", status updates |

Do **not** open the `..._KEY_do_not_open_before_labelling.csv` file until labelling is finished. It holds the script's automatic "trivial" flag.

**Pass:** Cohen's kappa ≥ 0.60 (substantial agreement), and the automatic flag agrees with the raters on ≥ 80 % of items. That second check justifies using T_A automatically on the full dataset.

**(b) Convergent validity (automatic):** `construct_convergent.csv`. Comment counts should correlate positively (Spearman ρ ≈ 0.3–0.6+) with other effort signals: number of reviews, distinct reviewers, changes requested, commits pushed after first feedback, and time from first feedback to close.

**(c) Known groups (automatic):** `construct_known_groups*.csv`. Expect more effort for larger PRs, PRs touching auth/SQL/config/CI paths, and rejected PRs, and less for docs-only PRs. One-sided Mann-Whitney tests are reported. With ~200 PRs, treat these as *direction checks*, not proof.

## Layer 3 — Definition validity: is it fair and leak-free?
Already fixed by the rules table above:
- Same instrument for both groups.
- Fixed observation window, so old PRs aren't favoured.
- Closed PRs only.
- Steering counted separately.
- Targets are never used as features.
- `mixed_after_creation` is never a feature.

Report the number of events excluded by the window (`data_quality_summary.json`).

## Layer 4 — Sensitivity (experiment phase)
Run the baseline vs. provenance-aware comparison with **T_A, T_B and T_C** (and T_A_incl_requester). If provenance helps under all of them, RQ1 is robust. If it helps under only one, report that. This matches the proposal's plan to use more than one observable signal and report limitations.

---

## What goes into the thesis (methodology → "Target validation")
| Evidence | Source file |
|---|---|
| Count match rate, mismatches fixed | `validation_scores.json`, `audit_mismatches.csv` |
| Kappa, % substantive by group | `validation_scores.json` |
| Spearman table | `construct_convergent.csv` |
| Known-groups table + tests | `construct_known_groups*.csv` |
| Exclusions and missing PRs | `data_quality_summary.json` |
| Fixed rules | This document (rules table) |

**Note on testing:** the notebook was tested end-to-end on realistic mock data, including the real patterns seen on GitHub (Copilot PRs where the requester approves, Devin PRs where a human pushes commits). It was not run against the live API from here, so check the first few PRs' numbers on GitHub before trusting the full run. The Layer 1 audit does exactly that.
