# Scoring rubric

Score novelty and feasibility separately. A single blended score hides the usual failure: an idea that is novel but cannot be tested, or testable but already done.

## Novelty (1–5)

| Score | Meaning |
|---|---|
| 5 | No close prior. Neither the question nor its expected answer appears in prior work. |
| 4 | A closest prior, verified in full text, exists. The difference from it is precisely defined (computation, condition or evaluation). **If the B0 hypothesis is true**, a conclusion or ranking that the field relies on changes, and a B0 within budget can confirm or refute it. The effect does not need to be observed yet: the gate runs before any experiment. |
| 3 | Incremental: new scale, domain, combination or instantiation of known pieces, with no mechanism that would change a conclusion. Or a defined difference whose path to changing a conclusion is still unclear, or whose central claim first needs evidence that the B0 cannot supply (for example an unverified premise about the data). |
| 2 | The same computation or claim already exists under another name or in a close paper. This includes classical equivalents and results forced by theory. |
| 1 | Duplicate. |

How to apply it:
- Judge the idea, not each component. Known parts arranged to reveal something unknown can be novel. If the method is not novel but the finding would be, say so explicitly.
- Check the novelty of the method and of the experimental setting or evaluation separately.
- A score of 2 or below must name the paper (URL plus where in it) or give the derivation (classical equivalence or theory-forced result). No name, no kill.
- "Not found" never raises a score. "This area is crowded" never lowers one by itself.
- Work inside the recency window is reported as a race. If it already contains the result, the result is not novel.
- Ignore work dated after the literature cutoff when scoring. Mention it separately as post-cutoff.
- **2 versus 3.**
  - Score 2 when the core computation reduces to a known one **and** the claimed finding is already shown or forced by theory.
  - Score 3 when the parts are known but their specific combination makes a new, checkable claim that no paper shows.
- **3 versus 4, before any experiment.** Every effect is unobserved at this stage, so "not shown yet" is never by itself a reason to score 3. Score 4 when all four hold; score 3 when any one is missing, and name which one:
  1. **Defined difference.** One sentence states what the idea does that the closest prior (tag FT) does not: a computation, a condition or an evaluation. A reviewer can check it against the quoted text.
  2. **Conclusion at stake.** A named conclusion, ranking or common practice would change if the hypothesis is true, and the mechanism of the change is stated.
  3. **Decisive B0.** A B0 within the budget would confirm or refute the hypothesis. Its PROMOTE and KILLED outcomes both teach something.
  4. **Not already settled.** No named paper, classical equivalence or theory-forced result settles the hypothesis, after the search coverage and the recency sweep.
- Record the four conditions in `gate_summary.json` (`difference`, `conclusion_at_stake`; for a near miss, `missing_for_4`).

## Feasibility (1–5)

| Score | Meaning |
|---|---|
| 5 | Public data and weights. Fits the cheapest budget tier in the profile. Ground truth is verifiable and licenses are compatible. |
| 4 | Fits a higher budget tier (for example, small training), or has a minor license or setup caveat. |
| 3 | Fits the budget but carries one major risk: simulator engineering, unmeasured runtime, license uncertainty, or a download near the limit. |
| 2 | Likely exceeds the budget, or the ground truth is weak or unverifiable under the profile's policy. |
| 1 | Not doable under the profile. |

Check each of these separately and report what you found:
- Overlap between the training data of any pretrained weights and the evaluation pools.
- Near-duplicate and same-source items, which must be grouped before splitting.
- License of each asset separately: images, annotations, code, weights.
- Extra downloads triggered by default configs, such as pretrained backbones.
- Whether synthetic or simulated ground truth is being presented as real-sensor truth. It must not be.

A widely used public dataset that lacks a license file is a caveat to report. It lowers feasibility only when the plan needs to redistribute the data or derived assets.

## Verdict classes

| Class | Condition |
|---|---|
| PASS | Novelty ≥ the profile's entry threshold (default 4). Defended against at least one closest prior verified in full text (tag FT). Feasibility ≥ 3. A B0 is designed. |
| NEAR-MISS | Novelty = threshold − 1. State which condition for 4 is missing, and the cheapest evidence that would supply it (often a B0 or a narrower claim). |
| KILLED | Novelty ≤ threshold − 2; or a named paper already contains the result; or a classical or theory-forced reduction exists. |
| DROPPED | Scout only, decided before the gate: excluded by the profile, budget-infeasible, data provably unavailable, or a ledger duplicate with a named killer. |

If a runner derivation predicts that a NEAR-MISS candidate's B0 will fail:
- If the derivation needs extra assumptions, keep the candidate as NEAR-MISS and list the derivation as its main risk.
- If the derivation holds without extra assumptions, mark the candidate KILLED (theory-forced).

A candidate revised by the gate's sharpen step is scored like any other, under the same conditions. It must carry its parent's id and the full-text quote it is built on. Sharpening never changes the parent's own score.

The overall verdict of a run is **PASS** if any candidate passes. Otherwise it is **NONE**, and the near-misses are listed. Never promote a candidate to fill a quota.
