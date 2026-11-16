# Pre-filter: drop on facts, annotate on judgment

The pre-filter shrinks the list before the expensive gate. It may only drop for **objective** reasons. Anything that is a judgment call gets annotated and passed on. The gate's evidence decides those.

## Drop (record the reason)

| Reason | Test |
|---|---|
| Profile exclusion | The topic falls in an `exclusions` area. |
| Ground-truth policy | The primary metric would need ground truth the policy forbids, such as new human ratings or LLM judgments. |
| Budget | A credible B0 cannot fit the largest budget tier. Effects visible only at scales beyond the budget count here. |
| Data unavailable | The required data or weights are provably not obtainable under the profile (non-public, or a license conflict). |
| Ledger duplicate | `ledger.py check` finds a past topic with verdict `killed`, `closed` or `dropped` that names a killer or a reason, and the candidate does not state what changed. |

## Flag and annotate (do not drop)

These are the classic ways an idea turns out empty. Flag them so the gate checks them first.

1. **Naive A + B:** a module or loss from one line of work attached to another, with no analysis of how the two interact or conflict. Keep it only if the interaction itself is the question.
2. **Unexplained extra term:** `L + λ·L_new` without a reason the terms are compatible, or a description of how they trade off.
3. **Trivial domain swap:** an existing method moved to new data with no defined failure point of the naive transfer. It needs lens 3 (breakdown-first).
4. **Standard tool already solves it:** recalibration, a known estimator, a data split, or a classical algorithm. If so, the tool becomes a baseline, not the contribution.
5. **Theory-forced finding:** the claimed result may be a mathematical necessity. The gate checks it.
6. **Crowded area:** recent activity nearby. This is information for the gate, not a verdict.
7. **No anchor** (`no-anchor`): the candidate rests on no anchor of any kind (see the anchor table in `generation_lenses.md`). It lowers novelty headroom; rewrite it from an anchor if you can. Never flag a candidate that has an `own-b0-anomaly`, `code-theory-gap` or `ledger-revival` anchor, or a `source: "ledger"` candidate with a stated revival condition: those are anchored, even without a paper's quote.

## Quick novelty signal

Run 1–2 targeted searches for the top survivors within the run's query budget (see `levels.md`), and attach what looks related, with links. Mark the others "not checked". Drop the idea only when a named paper clearly already contains its result, and say which paper. Everything else goes to ranking.

Record the signal in the candidate's `signal` field. Ranking turns it into novelty headroom (see the table in `levels.md`):

```json
"signal": {"closest": "https://…", "overlap": "none | partial | direct",
           "gap_quote": "the related paper's own sentence that leaves the gap open, if any",
           "tag": "ABS | FT", "competitors": 1}
```

- A `gap_quote` must be the paper's exact words and pass `quote_check.py`. A candidate's own anchor counts the same: an `own-b0-anomaly` or `code-theory-gap` quote copied verbatim from the cited file (check it with `quote_check.py`, using the file as the source), or a `ledger-revival` condition copied from the ledger. Without any of these, headroom is at most 3, however few hits the search returned.
- `competitors` counts close papers in the recency window. Several of them lower headroom; so does a negative-pattern flag from the list above.

## Flag resolution and synthesis (between pre-filter and ranking)

Do not just pass a flagged candidate on with a lower rank. Try to resolve its flag first, once, in one of two ways. Both rewrite the hypothesis, so re-run the quick novelty signal on the result.

### 1. Baseline-breaking contract (for "standard tool already solves it" and "classical root")
Simple baselines killed many past ideas: a scalar recalibration, a linear combination, a classical estimator. Ask under which condition such a baseline **structurally cannot work**. Typical conditions:
- anisotropic or structured noise;
- asymmetric information between parties;
- a single trial or online use, with no held-out calibration data;
- a non-monotone transformation.

If that condition occurs in data people care about, rewrite the hypothesis with the condition in its input contract and in `mechanism`. Record it:

```json
"resolution": {"flag": "standard tool", "contract": "the condition, as part of the input contract",
               "why_baseline_fails": "why the baseline cannot work under it, in one sentence"}
```

If no such condition occurs in practice, keep the flag. The standard tool becomes the baseline to beat.

### 2. Synthesis (two flagged candidates into one)
Merge two candidates only when **each fixes the other's blind spot**:
- one carries a "standard tool" flag;
- the other carries a "close competitor" flag;
- together, they define a regime where the simple baseline structurally fails **and** the competitor's stated assumption does not hold. Hierarchical, asymmetric and anisotropic settings often give such a regime.

Write the merged hypothesis for that regime only, with a new id (the next free number). Set `synthesized_from` to the two ids, and set both originals' `status` to `merged`.

A synthesis is **not** a sum of modules or losses. If the merged idea reads as "use A's module with B's loss", it is the naive A + B pattern above. Do not merge.

Limits: at most two syntheses per run, and one resolution attempt per candidate.
