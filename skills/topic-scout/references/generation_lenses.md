# Generation lenses

Each lens is a different way to look for candidates. Which lenses run depends on the level (see [levels.md](levels.md)):
- **own-material lenses** (1, 2, 3, 8, 9, 10) read the corpus, `assets.md`, the ledger and `lessons.md`;
- **landscape lenses** (0, 4, 5, 6, 7, applied to `landscape.md`) read recent literature;
- at level low only the landscape lenses run.

**Gap first, idea second.** An idea written first and checked against papers later usually lands at "incremental" (novelty 3). So fix the anchor before writing the hypothesis. An anchor is checkable evidence that something is open:

| `anchor.kind` | Evidence | Where it comes from |
|---|---|---|
| `assumption`, `limitation`, `untested-condition`, `failure-regime` | a paper's exact sentence (ABS or FT) | landscape scan, closest papers |
| `contradiction` | two papers' exact sentences that disagree | landscape scan |
| `own-b0-anomaly` | a measured counterexample or anomaly in the researcher's own result files: path, line and the numbers | earlier B0s, pilots, result notes (`corpus_audit.md`) |
| `code-theory-gap` | a mismatch between code and the stated method: `file:line` plus the equation or text it contradicts | the corpus (`corpus_audit.md`) |
| `ledger-revival` | a ledger entry's revival condition, or what would overcome its killer, now met or newly testable | the ledger (`ledger.py revivals`) |

- The researcher's own anomalies, code–theory gaps and ledger revival conditions are **first-class anchors**, equal to a paper's quote. Often they are better: nobody else has them.
- Landscape candidates start from lens 0, and at least half of them must have an anchor.
- Own-material candidates should also name the closest paper whose assumption they break, and quote it when possible.
- A candidate that reads as "apply X to Y" or "combine X and Y" with no anchor of any kind is not ready. Rewrite it from an anchor, or keep it with the flag `no-anchor`, which lowers its novelty headroom.

Fix the list before generating; skip lenses the profile excludes. Compute or systems optimization is **not** a default lens. Add it only when the profile allows such topics.

## Lenses

0. **Gap-first (quote-anchored).** Start from text, not from an idea:
   - **Anchor:** an exact sentence from a recent paper that states an assumption, a limitation, an untested condition or a failure regime; or two recent results that contradict each other. Quote it (ABS or FT, passing `quote_check.py`) and keep the URL.
   - **Invert it:** write the hypothesis as a test of the quoted sentence. "The method is not evaluated under X" becomes "Under X, the method's advantage over the default reverses, because …". For a contradiction, write the experiment that decides between the two results.
   - **State the stakes:** who relies on the assumption or on the result (a benchmark, a default setting, a stated conclusion), and what they would change.
   - Record the quote in the candidate's `anchor`.

1. **Heuristic → principle.**
   - Start from a code-only trick: a clamp, stop-gradient, epsilon, rescaling, warm-up or special case.
   - Ask why it works. Derive the objective, constraint or estimator it implicitly implements.
   - Predict where it fails. The candidate is "make the implicit thing explicit, and show the regime where the trick breaks."

2. **Assumption relaxation.**
   - Pick one strong assumption: isotropy, independence, linearization, stationarity, known noise, known operator, or a single mode.
   - Derive the error term when it breaks, and find a tractable correction.
   - Check that the breaking regime actually occurs in data people care about. Without that, the correction has no audience.

3. **Breakdown-first transfer** (to a new domain or task). Work through four steps in order:
   1. **Structural mapping:** what the core operator needs (continuity, a metric, calibrated uncertainty, a known likelihood) versus what the target domain offers.
   2. **Naive transplant failure:** show or predict why applying it unchanged breaks — exploding variance, a missing Jacobian, violated symmetry, collapse.
   3. **Minimal bridge:** the smallest change that fixes the failure, such as a projection, a surrogate or a reparameterization.
   4. **Target-domain value:** which problem that the target community already has gets solved.

   Without step 2, the idea is a trivial application.

4. **Evaluation that changes a conclusion.**
   - An existing benchmark or protocol whose ranking or conclusion could flip under a verifiable alternative.
   - State the mechanism of the flip.
   - Check first that the flip is not forced by theory; see the gate's playbook.

5. **Contradiction.** Two published findings that disagree. Design the experiment that tells them apart.

6. **Untested assumption.** Something everyone assumes and nobody has measured against verifiable ground truth.

7. **Regime shift.** An unexplored regime (noise level, resolution, data size, dimension, compute), with a stated reason to expect the known answer to change there.

8. **Owned-asset reuse.**
   - Datasets, weights, caches or tools listed in `assets.md` that make a B0 nearly free.
   - Questions those assets uniquely enable.

9. **Near-miss revival.** Ledger near-misses whose flipping evidence has become cheaper: new public data, new code, or a newly released model. Anchor it as `ledger-revival`, citing the entry's revival condition.

10. **Methodological transfer** (from past runs and other tracks). A method that settled a question once often settles a structurally similar one elsewhere.
    - **Read** the ledger's killer reasons and revival conditions (`ledger.py revivals`), `lessons.md`, and the closing notes of past runs.
    - **Extract an abstract tool** that decided an earlier question. Examples:
      - a diagnostic probe;
      - a way to build a baseline that killed a claim;
      - a sham or shuffled control;
      - a metric or ranking audit;
      - a revival condition.
    - **Write it as an operator:** what it takes, what it tests, what it assumes.
    - **Transplant it** to a problem in the current focus that has the same structure. Say why the structure matches.
    - **Use it at levels high and medium**, aiming for 1–2 candidates per run.
    - **Record the source in `transfer`:**
      - `from`: the ledger id or lesson id;
      - `operator`: the abstract tool, in domain-free words.
    - **In a track:** take only the abstract tool from other tracks, never their topic, domain or data. Do not name them in the hypothesis or the report.

## Candidate record

One record per idea. These fields feed the pre-filter and the gate.

```json
{"id": "C7", "lens": "gap-first", "source": "landscape", "level": "medium",
 "hypothesis": "one sentence, falsifiable",
 "anchor": {"kind": "assumption | limitation | untested-condition | failure-regime | contradiction",
            "url": "https://…", "quote": "the paper's exact sentence", "tag": "ABS"},
 "subtask": "short slug of the sub-task or benchmark the candidate is about",
 "mechanism": "which closest paper's implicit assumption or conclusion this breaks, and why it would break",
 "conclusion_at_stake": "who relies on that conclusion (benchmark, default, stated result) and what changes for them",
 "contribution": "method | benchmark | analysis | theory | dataset",
 "b0_sketch": "cheapest test, one or two lines",
 "assets": ["owned asset names used, if any"],
 "seed": "corpus file:line, ledger id, or landscape.md entry that inspired it",
 "dedup_key": "short slug of the hypothesis",
 "status": "generated | dropped | merged | annotated | gated",
 "flags": ["negative patterns from prefilter.md, if any"],
 "related": [{"title": "...", "url": "...", "tag": "ABS"}],
 "reason": "why dropped, or the gate verdict",
 "rank": 3.6}
```

Write records in English so they match the ledger; the report uses the profile's language. `source` is one of `corpus`, `assets`, `ledger`, `landscape` or `profile`. `subtask` names the specific sub-task or benchmark the candidate is about. It lets the track history notice when one sub-task keeps failing (see the saturation pivot in `landscape_scan.md`). Ids are `C1`, `C2`, … in generation order and stay fixed for the whole run, so follow-up requests such as "gate C3" can refer to them.

Anchors of the researcher's own material use a file instead of a URL. `ledger-revival` uses the ledger id:

```json
"anchor": {"kind": "own-b0-anomaly", "source": "results/run-12/RESULT.md:41", "quote": "the line with the numbers, verbatim"}
"anchor": {"kind": "code-theory-gap", "source": "src/model.py:118", "quote": "the code line", "contradicts": "Eq. 4 of the draft"}
"anchor": {"kind": "ledger-revival", "ledger_id": "2026-01-31-C3", "quote": "the entry's revival condition"}
```

Optional fields:
- `transfer`: `{"from": "ledger id or lesson id", "operator": "the abstract tool"}`, for lens 10;
- `resolution`: how a pre-filter flag was resolved, for a rewrite (see `prefilter.md`);
- `synthesized_from`: `["C2", "C5"]`, for a synthesis (see `prefilter.md`).

`mechanism` and `conclusion_at_stake` must be specific. "Could improve robustness" does not count. "The closest paper assumes isotropic noise (anchor), so its estimator is biased when noise is structured, and benchmark B ranks methods under exactly that noise" does.

A good candidate:
- matters whichever way its B0 turns out;
- names its conclusion at stake and the closest paper it argues with;
- can be killed by a specific paper or experiment.
