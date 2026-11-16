# report.md template (novelty gate, human report)

Follow [report_style.md](report_style.md): short sentences, the fixed term list, no internal codes. Write it in English. If an extra report language is set, also write `report.<code>.md` with the same structure, translating the prose only.

Put one block per candidate. For a single idea that is the whole report. Keep the order.

```markdown
# Novelty check: <short title>

<YYYY-MM-DD> · cutoff <YYYY-MM-DD> · <light | full> check · details: details.md

## Result
<One sentence. For example: "No idea is recommended. One idea is a near miss.">

## <id> · <short title> — <Recommended | Near miss | Rejected>[ (sharpened from <parent id>)]
novelty score <n>/5 · feasibility score <n>/5

**Idea.** <One or two sentences in plain words.>

**Why.** <Two or three sentences. Name the closest paper and say what it already does and what it does not do. For a near miss, say which condition for "Recommended" is missing.>

**Closest papers**
1. <Title> (<first author> et al., <year>). <URL>
   <It already does X. It does not do Y.> <How sure: confirmed in the full text | seen in the abstract only>
2. ...

**First test** (only for Recommended and Near miss)
<What to run, in one or two sentences.> Cost: <about N GPU-hours, N GB>.
Continue if <result>. Stop if <result>.

**Baselines to beat:** <three or four short names>

## Next step
- Say: "<the follow-up the user can type>"
```

Example of one candidate block:

```markdown
## C1 · Label smoothing vs temperature scaling under distribution shift — Near miss
novelty score 3/5 · feasibility score 5/5

**Idea.** Train with label smoothing and compare its calibration with temperature scaling on shifted test data.

**Why.** The closest paper shows that label smoothing improves calibration on in-distribution data. It does not compare the two methods under shift. We did not yet search all robustness benchmarks.

**Closest papers**
1. When Does Label Smoothing Help? (Müller et al., 2019). https://arxiv.org/abs/1906.02629
   It already shows better calibration in distribution. It does not test shifted data. Seen in the abstract only.

**First test**
Train a small CNN on CIFAR-10 with and without label smoothing. Measure calibration error on CIFAR-10-C. Cost: about 2 GPU-hours, 3 GB download.
Continue if label smoothing beats temperature scaling by at least 1 point of calibration error. Stop if not.

**Baselines to beat:** temperature scaling, plain training, focal loss
```

Example of a Recommended block before any experiment. The topic is abstract on purpose (method M, condition X): copy the structure, not the content. The effect is not observed yet. The gate recommends the idea because the difference is defined, the stakes are named, the closest paper was read in full, and a cheap first test decides it.

```markdown
## C1a · Method M under condition X, where the closest paper stops — Recommended (sharpened from C1)
novelty score 4/5 · feasibility score 5/5

**Idea.** Test whether method M still beats the common default when condition X holds. The closest paper excludes X.

**Why.** The closest paper states in its limitations that it assumes X does not occur. Data with X is common, and teams use M by default on it. If M loses under X, that default is wrong for them. Searches on M under X, and on later papers that cite the closest paper, found no paper that settles this.

**Closest papers**
1. <Title of the closest paper> (<first author> et al., <year>). <URL>
   It already shows M works without X. It does not test X. Confirmed in the paper's full text.

**First test**
Run M and the default on a public dataset split by X. Cost: about 3 GPU-hours, no new download.
Continue if M loses to the default by at least 1 point under X. Stop if it does not.

**Baselines to beat:** the common default, M without changes, a simple X-aware reweighting
```
