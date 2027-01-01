# research-topic-skills

[Korean](README.ko.md)

Agent Skills that help you **find research topics, check whether they are really new, and turn the good ones into a ready-to-run study plan.** They work in Claude Code, Codex and other agents that support [Agent Skills](https://agentskills.io/specification).

| Skill | You say | You get |
|---|---|---|
| `topic-scout` | "Find me a research topic" | Numbered candidate topics from your field (and, if you want, from your own papers and code), with the best one already vetted |
| `novelty-gate` | "Has anyone done this already?" | A verdict (Recommended, Near miss or Rejected) with the closest prior papers, linked, plus the cheapest first test that could prove the idea wrong |
| `research-brief` | "Write the study plan for C1" | An execution-ready study specification with baselines, data splits and thresholds frozen before any result |

They chain as **topic-scout → novelty-gate → research-brief**, and each one also works on its own.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/overview-dark.png">
  <img src="docs/images/overview.png" alt="Overview: you ask topic-scout for topics, or novelty-gate to check one idea. novelty-gate reads papers from arXiv and OpenAlex. A passed idea goes to research-brief, which writes a study plan for a team or an agent. Your private results, profile and ledger feed the scout (anomalies, taste, revival conditions and reusable tools), and new verdicts are saved only if you agree.">
</picture>

## Install

```bash
npx skills add JihuLee/research-topic-skills -g
```

- To install a single skill, add `--skill novelty-gate`.
- Update with `npx skills update -g`.
- The helper scripts need Python 3.8 or later and no extra packages.

## Example usage

Just talk to your agent. You don't need to name the skill.

### 1. Find topics

```
Find me a research topic, field: medical imaging.
```

The scout first shows how it read your request, then works:

```
level: medium (profile) · depth: standard (default) · gate: top 1, light mode
corpus: - [none]
direction: medical imaging · cutoff: 2026-11-04 · out: ./scout-2026-11-04-medium
```

You get a short report with numbered candidates (C1, C2, …) and a verdict on the top one. Steer it with plain words:

| You want | Say |
|---|---|
| Ideas from your field only, exploring recent papers | "explore broadly", "just the field" |
| Ideas built on your own work | "based on my code in ./my-project", "follow-up to my paper" |
| A quick list, no vetting yet | "quick", "candidates only" |
| Thorough vetting of the top three | "thorough", "in depth" |
| Stay on one topic across runs (scout, drop, scout again) | "fix this session on medical image segmentation", "track: med-seg" |

### 2. Check an idea

```
Has anyone already done this? Keep dropout on at test time and average several
predictions to get uncertainty estimates for a trained classifier.
```

Abridged example report:

```
## C1 · Test-time dropout for uncertainty — Rejected
novelty score 2/5 · feasibility score 5/5

**Why.** Gal & Ghahramani (2016) already state this exact method.
Confirmed in the paper's full text.
```

### 3. Continue from the results

```
Check C3 as well.
Sharpen C2: narrow it to what the closest paper leaves open.
Write the study plan for C1.
```

The scout also builds on your own history. A measured anomaly in your experiment results, or a past idea's revival condition, counts as strong evidence. Tools that settled earlier questions are reused on new ones, and when one sub-task keeps failing, the scout moves half a step to an adjacent setting.

A near miss is not the end. The gate reads the closest paper in full, and if that paper states an assumption or limitation the idea can attack, it sharpens the idea once and checks it again. You can ask for this yourself later ("sharpen C2", "rework the near misses").

## What you get

Each run writes a folder:
- `report.md`: the short report for you. It gives the decision, the reason and the next step, in plain English.
- `details.md`: the full audit record, with quotes, search coverage and settings. Read it to check a verdict.

Want the report in another language too? Say "also in Korean" (or `lang: ko`). You then also get `report.ko.md`. Only the prose is translated; technical terms stay in English. To get it every time, add `"extra_report_language": "ko"` to your profile.

## Your profile

On first use the skills ask four short questions:
1. your field;
2. topics to avoid;
3. a rough compute budget;
4. whether you also want reports in another language (English is the default).

They save the answers in `~/research-profile/`. Edit `profile.md` there whenever you like, to describe your taste or change the defaults. Keep that folder private.

## Good to know

- **Which files they read.** Only your profile folder, the folder you start the agent in, and folders you name. To build on your own work, name the folder ("based on my code in ./my-project") or list it under `corpus_paths` in your profile. They never search your whole home directory, so start the agent in a project folder, not in `~`.
- The skills design experiments but never download datasets or run experiments without asking you.
- **Your history stays small.** The skills read a short index of your past verdicts and only the lessons that fit the current idea. Every 20 checks they offer to tidy up duplicates and stale lessons, and you approve each change.
- They are meant for working with a person, not for autonomous research pipelines. To keep a pipeline from using them, set `RESEARCH_TOPIC_SKILLS_DISABLE=1` in its environment.
- For more literature searches per day, set a free OpenAlex key: `export OPENALEX_API_KEY=...`

### Optional: a second model family
[duo-skills](https://github.com/JihuLee/duo-skills) is a separate skill set. In its `idea-duo` skill, Claude and a Codex (GPT) model each propose ideas without seeing the other's, then attack the ones you pick. You could give it the open problems and quotes in a scout's `landscape.md` (not the candidates) for more ideas, which still need an anchor. You could also use its attack step as the second-model adversary in novelty-gate's step 6. This combination has not been tested yet. It needs a Codex CLI login, and what it sends goes to OpenAI, so leave out unpublished results you want to keep private.

Everything else is in the **[reference](docs/REFERENCE.md)**: how verdicts are made, the profile format, outputs, scripts and development.

## License

[MIT](LICENSE) © 2026 Jihu Lee
