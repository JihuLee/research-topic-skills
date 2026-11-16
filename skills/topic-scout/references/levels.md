# Grounding levels and depth

## Level: how much the scout draws on the researcher's own material

The level changes only **where candidates come from** and **how they are ranked**. These never change with the level:
- profile exclusions, budgets and ground-truth policy;
- the ledger duplicate check;
- the novelty-gate's standards.

| | high | medium (default) | low |
|---|---|---|---|
| Candidate quota (own material : landscape) | 80 : 20 | 50 : 50 | 0 : 100 |
| Read | corpus (full audit), `assets.md`, ledger, profile | profile, ledger, `assets.md`, a light corpus pass (top leads only) | profile (interests and taste prose) and the ledger, for the duplicate check only. The corpus and `assets.md` are **not opened** |
| Lenses ([generation_lenses.md](generation_lenses.md)) | own-material lenses 1, 2, 3, 8, 9, 10 (1–2 transfer candidates), plus a few landscape lenses | both groups (1–2 transfer candidates from lens 10) | landscape lenses 0 and 4–7 applied to `landscape.md` entries |
| Ranking weights (info value, novelty headroom, own-asset edge, taste fit, low cost) | 0.30, 0.25, 0.25, 0.10, 0.10 | 0.30, 0.25, 0.15, 0.20, 0.10 | 0.30, 0.30, 0, 0.30, 0.10 |

For ranking, score each criterion 1–5 and store the weighted sum in the record's `rank` field. **Novelty headroom** comes from the quick novelty signal (see [prefilter.md](prefilter.md)):

| Headroom | Signal |
|---|---|
| 5 | Anchored, and no quick search hit covers the anchored gap. The anchor is a paper's quoted limitation, assumption or contradiction (ABS or FT), an `own-b0-anomaly` or `code-theory-gap` with its file and numbers, or a `ledger-revival` condition |
| 4 | Anchored as above, but one related paper is close in the recency window |
| 3 | No anchor of any kind; related work exists and differs. "Not found" alone never scores above 3 |
| 2 | A negative-pattern flag (naive A + B, unexplained extra term, trivial domain swap, standard tool), or several close competitors in the recency window |
| 1 | A quick hit looks like a near-duplicate (not yet confirmed, so not dropped) |

The landscape signal types (open problems, saturated benchmarks, contradictions and so on) are inputs to the lenses, not lenses themselves.

The quota is a target share of the raw candidates. With 12 raw candidates at medium, aim for about 6 from own material and 6 from the landscape. If one source runs dry, say so; do not pad it.

**What counts as own material:**
- the corpus, including the researcher's own experiment results;
- `assets.md`;
- the ledger's near misses and revival conditions;
- the abstract tools in the ledger and `lessons.md` (lens 10);
- the researcher's core operator.

**What counts as landscape:** recent literature found by [landscape_scan.md](landscape_scan.md).

**Profile prose:** taste, strengths and things to avoid steer every level. At low it is the only personal input besides interests.

## Depth: how far each run goes

| depth | Candidates | Gate | Query budget for the scout (landscape plus quick signals, excluding the gate) | Typical cost |
|---|---|---|---|---|
| quick | generate, pre-filter, quick novelty signals for the top ~5 | none; the user picks what to gate | ~20 | ~10 min |
| standard (default) | same, signals for the top ~8 | screen the top 3, vet the best 1 in light mode; if it fails and cannot be sharpened, vet the next (cascade, at most 2) | ~30 | ~30–45 min |
| full | same, signals for all survivors | screen the top 5, vet the best 3 in full mode | ~50 | an hour or more |

Screen, light and full mode are defined in the novelty-gate skill.

## Cascade: screen, vet, sharpen, move on

One weak top pick should not end a run. The gate step runs as a cascade:
1. **Screen** the top N by rank (3 at standard, 5 at full) with the gate's screen mode: ledger check, decomposition, one query each in families A, B and E, forward citations of the closest prior, and its abstract and limitations. Each gets a one-line outlook: open, crowded, or covered (naming the paper).
2. **Vet** the candidates with the best outlook, not simply the top-ranked: 1 in light mode at standard, 3 in full mode at full. This is full-text verification plus a B0 design.
3. **Sharpen.** If a vetted candidate ends as a near miss, or killed because a prior covers part of it, the gate tries one evidence-based sharpen (its `sharpen.md`).
4. **Move on (standard only).** If the vetted candidate still fails, vet the next-best screened candidate. Vet at most 2 in total, and stay within the query budget.

Report every screened candidate's outlook in `details.md`. The cascade stops as soon as one candidate is Recommended; "no topic passes" stays a valid end.

## Recording

Every candidate record carries `source` (`corpus`, `assets`, `ledger`, `landscape` or `profile`) and the run's `level`. The report states the level, the depth and the actual source mix, so the user can see that, for example, a low run never touched the corpus.
