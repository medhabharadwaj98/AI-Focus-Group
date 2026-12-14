# Can an AI focus group predict how Spotify users react to a price hike? 🎧

**[▶ Open the interactive demo](https://medhabharadwaj98.github.io/spotify-ai-focus-group/)**

We built an "AI copy" of the Spotify Reddit community. We made 28 AI personas from posts written *before* two US price
hikes, showed them Spotify's announcement, and compared their reactions with what real users said afterwards.

*MSBA project, Analytics with Unstructured Data, University of Texas at Austin.*

---

## The question

Companies usually learn how customers feel about a price change only after they announce it. Can AI personas grounded
in a community's own posts give a realistic preview, and do they beat simply asking an AI to "simulate some users"?

## Two real events

| | Tuning event | Holdout test |
|---|---|---|
| Price change (US Individual) | $9.99 → $10.99 | $11.99 → $12.99 |
| Announced | 24 Jul 2023 | 15 Jan 2026 |
| News leaked | 21 Jul 2023 (WSJ) | ~25 Nov 2025 (Financial Times) |
| Persona data (pre-leak only) | 21 Jul 2022 – 20 Jul 2023 | 24 Nov 2024 – 23 Nov 2025 |
| Real reaction compared against | 24 Jul – 7 Aug 2023 | 15 – 29 Jan 2026 |

**Protocol:** build everything on 2023 → one tuning round → freeze → run 2026 exactly once, with no changes.

## Results

| | 2023: our personas | 2023: plain prompt | 2023: real | 2026: our personas | 2026: plain prompt | 2026: real |
|---|---|---|---|---|---|---|
| Say they'll leave (cancel / switch / downgrade) | 14% | 35% | 12% | 21% | 40% | 24% |
| Action gap vs real (TVD, lower = closer) | 0.11 | 0.30 | floor 0.06 | 0.14 | 0.24 | floor 0.07 |
| Theme rank correlation (Spearman) | 0.88 | 0.69 | | 0.70 | 0.75 | |

- **Grounded personas get much closer than a plain prompt**, which predicts about three times the real churn.
- **Real posts matter most when they contain a past reaction.** In 2026, adding retrieved posts cut the action gap
  from 0.22 to 0.14, because the 2025 posts included reactions to the June 2024 hike.
- **Personas over-focus on their pet topic.** App/UI complaints showed up in about 50% of persona answers vs 16% of real comments (2023).
- **No hindsight leaks:** no persona answer mentions the stock move, the press coverage or later prices.

The *noise floor* is the gap between two random halves of the real comments. No simulation can be expected to beat it.
Full write-ups: [`results/eval_2023/analysis.md`](results/eval_2023/analysis.md) and
[`results/eval_2026/analysis.md`](results/eval_2026/analysis.md).

## How it works

1. **Data:** r/spotify and r/truespotify posts and comments from the [Arctic Shift](https://arctic-shift.photon-reddit.com) archive. Usernames are replaced by hashes.
2. **Segments:** MiniLM sentence embeddings + k-means (k = 6, chosen with silhouette score). Five segments are simulated; one (general genre/artist talk) is left out.
3. **Personas (28):** keyword anchors for clear archetypes (students, family plans, Apple Music switchers, lossless seekers, artist-pay advocates), plus k-means sub-clusters for the rest. Claude Haiku writes each profile from about 40 of that persona's own posts. No post is shared between personas.
4. **Retrieval:** each persona searches only its own post history (cosine similarity) and gets the 8 posts closest to the announcement.
5. **Simulation:** three conditions (personas + retrieval, personas only, plain prompt) × 5 runs, with persona order shuffled each run.
6. **Scoring:** real comments are labeled with the same fixed categories as the AI answers: 6 actions, 4 sentiment levels and 12 themes. A second-model audit of 100 labels agreed about 97% of the time. Metrics: total variation distance (TVD), Spearman rank correlation, leave rate and a real-data noise floor.

All LLM steps ran as Claude Code subagents on Claude Haiku (definition in [`pipeline/agents/persona-sim.md`](pipeline/agents/persona-sim.md)).
The scripts write a *brief* file for each step; an agent reads the brief and writes a JSON file, and the scripts collect them.
No API key is used anywhere in this repo.

## Repository layout

```
index.html                  the interactive demo (self-contained, served by GitHub Pages)
pipeline/                   all code and configs, run from inside this folder
  arctic_shift_pull.py        1. pull Reddit data            holdout_2026_pull.py     pull 2026 data
  build_spotify_corpus.py     2. clean + label rows          holdout_2026_prepare.py  2026 personas / ground truth
  make_core_files.py          3. filter on-topic rows
  segment_personas.py         4. embeddings + k-means segments
  make_personas.py            5. persona pools, briefs, finalize
  persona_retriever.py           per-persona retrieval
  simulate.py                 6. simulation briefs / collect (label sets defined here)
  evaluate.py                 7. label real comments, score
  score.py                       metrics (TVD, Spearman, noise floor, hindsight check)
  export_results.py           8. results.json for the demo
  build_demo.py + demo_template.html   build index.html
  *.json                         event dates, dataset manifests, persona configs
  agents/persona-sim.md          Claude Code subagent definition
results/                    outputs: personas, simulated answers, scorecards, figures
requirements.txt
```

## Reproduce

```bash
pip install -r requirements.txt
cd pipeline

# Data (2023; add --event 2026 for the holdout)
python arctic_shift_pull.py
python build_spotify_corpus.py
python make_core_files.py
python segment_personas.py --input spotify_persona_core.csv --focus --sample 20000 --outdir .   # picks k by silhouette (we got 6)

# Personas: write briefs, let an LLM agent draft drafts/<id>.json from each brief, then finalize
python make_personas.py --config persona_config_v2.json --outdir personas_v2
python make_personas.py --config persona_config_v2.json --outdir personas_v2 --finalize

# Simulation and scoring (same brief → agent → collect pattern)
python simulate.py prep --tag v2      &&  python simulate.py collect --tag v2
python evaluate.py prep-labels        &&  python evaluate.py collect-labels
python evaluate.py score --event 2023

# Demo page
python export_results.py && python build_demo.py
```

The 2026 holdout uses `holdout_2026_pull.py`, `holdout_2026_prepare.py personas` / `ground-truth`, then the same steps
with `--event 2026` and `persona_config_2026.json`.

**Data note:** raw Reddit data (~700 MB) is not included. Re-pull it with the scripts above. Short public comments appear
in the demo and reports without usernames.

## Limitations

- Reddit users are louder and more negative than the average subscriber, and what people *say* is not what they *do*.
- Only two events, and the real comments were labeled by an LLM from the same model family as the personas.
- The 12 themes were chosen by hand (fixed before seeing any post-event data), not derived automatically.
- Personas lean too heavily on their segment's usual topic.
