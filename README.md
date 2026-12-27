# Prahlada Question Generator

> **Status: original prototype, no longer developed.** This is the first version of the pipeline I built in July 2026 for the Prahlada AI research group at BITS Pilani. The solver-gated difficulty check and the reaction knowledge graph started here. The project then continued as a shared pipeline in [vidurr01/Chemistry-Problem-Generation-](https://github.com/vidurr01/Chemistry-Problem-Generation-), and the work was published as [*Synthesizing Synthesis: Synthetic Data Generation in Organic Chemistry*](https://openreview.net/pdf?id=fKJctseb2k) (CAISc 2026).

It generates JEE Advanced-level organic chemistry questions and only keeps the ones that are hard but solvable. A question is accepted only if a strong model solves it reliably and a weaker model mostly fails.

## How a question is made

1. **Pick a reaction path.** The chemistry lives in a hand-checked reaction graph (`knowledge/reaction_graph.json`: 81 compound classes, 390 reactions, each with conditions, selectivity notes and known exceptions). The pipeline samples multi-step chains from it, for example alkene → alcohol → aldehyde, and prefers chains that haven't been used much.
2. **Write the question.** A generator model writes a question and a worked solution grounded in that path. A premise check rejects questions built on impossible setups, such as a stereocentre that can't exist.
3. **Verify.** A verifier solves the question blind and checks the chemistry and the answer. If it fails, the question is revised (up to 3 rounds), and then a new path is tried (up to 3 paths).
4. **Gate on difficulty.** A strong solver must score **≥ 85%** and a weak solver **≤ 60%**. These thresholds were calibrated on real JEE Advanced questions (2012–2020): the strong solver averaged 96.4% (σ 12.1) and the weak solver 41.7% (σ 24.6).
5. **Tag it.** Each accepted question gets six difficulty meta-tags, scored as z-scores against the same past papers.

The models are all reached through OpenRouter: DeepSeek V3.2 as generator and verifier, Llama 4 Maverick as the strong solver, and Llama 3.3 70B as the weak solver (prompted as a typical JEE student).

## Running it

```bash
pip install -r requirements.txt
cp .env.example .env        # then set OPENROUTER_KEY
python3 run_graph.py
```

This produces one accepted question in `generated_questions.json`. The current entry point covers one chapter and question type (hydrocarbons, multi-step synthesis).

`run_groundup.py` is an older version that skips the graph and still expects a local Ollama model for the weak solver.

## Layout

```
run_graph.py     main pipeline
core/            generator, verifier, solvers, graph traversal, coverage tracking, meta-tags
knowledge/       reaction graph, concept book, reagent orders, qualitative tests
calibration/     scripts and results that set the 85/60 thresholds and the tag norms
tools/           scripts that build and audit the graph
data/            past JEE Advanced papers and chapter-wise questions used for calibration
archive/         earlier pipeline versions
OBSERVATIONS.md  running log of what worked, what failed, and why
```

## What's unfinished

- The graph covers part of the syllabus. 288 transformations from the concept book still aren't mapped to edges (listed in `knowledge/graph_unmapped.json`).
- Coverage-driven sampling across chapters and question types is written (`core/coverage.py`) but not wired into `run_graph.py`.
- There's no generation path yet for comparison-style questions (acidity, basicity, reactivity orders).

These were picked up in the shared pipeline linked at the top.
