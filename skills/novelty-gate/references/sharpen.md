# Sharpen or pivot: one evidence-based revision

Researchers rarely keep an idea exactly as first written. After reading the closest prior in full, they narrow the claim to what that paper assumes away or cannot do, or turn it toward a failure regime the paper itself reports. This step lets the gate do the same, once, under rules that keep it honest.

## When to sharpen

Run at most **one** sharpen per candidate per run, after step 6 (attack and adjudicate). Sharpen only when:
- the candidate scored 3 (near miss); or
- it scored 2 because a prior covers **part** of the claim, and the uncovered part is still a real question.

Do not sharpen when:
- the core computation is a classical equivalent;
- the finding is theory-forced;
- a paper contains the whole claim;
- the candidate failed on feasibility alone.

A new idea that does not grow from the closest prior's text is not a sharpen. It belongs to topic-scout.

## Rules

1. **Anchor in full text.** Start from an exact quote in the closest prior, tag FT, logged in `evidence.jsonl` and passing `quote_check.py`. The quote must state one of these:
   - an assumption;
   - a limitation;
   - a regime the method avoids or fails in;
   - a condition the paper did not test.

   Abstracts, summaries and your own reading of what the paper "probably" lacks do not count.
2. **Change only what the quote supports.** The revised claim is either:
   - **narrower:** the same idea under the quoted condition; or
   - **pivoted:** the quoted gap becomes the question.

   Say in one sentence what changed, and list the parts of the original claim that were dropped.
3. **Search the new difference.** Run 2–3 targeted queries on the changed difference: families A, B and E of the playbook. Also run the forward citations of the closest prior, because later papers often fix the limitation it states. Add the queries to the coverage matrix. If a paper already handles the narrowed condition, the sharpened candidate is rejected and names that paper.
4. **Re-run the checks.** Run the classical-equivalence and theory-forced checks on the new claim, and the lessons that apply.
5. **Keep the stakes.** The sharpened claim must still meet condition 2 for a novelty of 4 in the rubric: a conclusion or practice that would change. Narrowing to a corner case that nobody relies on is not a promotion.
6. **Score it like any candidate.** It may reach PASS only if all four conditions for 4 hold and every PASS rule holds: an FT-verified closest prior, feasibility ≥ 3, and a designed B0. The original candidate keeps its own score and verdict.
7. **Stay in budget.** Do not move the B0 to a more expensive budget tier without saying so in the report.

## How to record it

- Give the sharpened candidate the next sub-id (`C1a`) and `"parent": "C1"`. When sharpening a candidate from an earlier run, use that run's ledger id as `parent` (for example `"2026-01-31-C1"`).
- Add a `sharpen` object to the candidate in `gate_summary.json`:

```json
"sharpen": {"basis": "E4",
            "change": "Narrowed from all detectors to detectors trained with mosaic augmentation, which the closest prior excludes (Sec. 6).",
            "dropped": "The claim about two-stage detectors.",
            "queries": ["<query 1>", "<query 2>"]}
```

  `basis` is the evidence id of the FT quote; `queries` lists the targeted searches (two or more).
- In `details.md`, add a "Sharpen" block under the candidate:
  - the original claim and the revised claim;
  - the quote;
  - the queries and what they found;
  - the new score.
- In `report.md`, title the card "<id> · <title> — <verdict> (sharpened from <parent>)". Say in one sentence what the closest paper leaves open.

## Limits on repeated sharpening

- A sharpen chain is the parent links in the ledger; `ledger.py family <ledger> --id <id>` shows it.
- If a chain already has **two sharpens that ended as near misses**, stop. Report that more narrowing needs new evidence, such as a B0 result, new data or a new paper. Do not sharpen again without it.
