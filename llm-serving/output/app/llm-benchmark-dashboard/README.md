# bench

bench by quirq: a leaderboard of every benchmark run in this topic. Each run is
stored in `runs/<model>__<timestamp>/` (four summary CSVs and a `meta.json`) and
scored against the best run on the board; each model's MMLU-Pro result is stored
in `evals/<model>__mmlu-pro__<timestamp>/`. The pages:

- **Leaderboard:** models ranked overall or by category. Pick a use-case preset
  (balanced, voice & live chat, support with documents, long-context analysis,
  batch throughput), adjust the weights and targets, and plot any two categories.
- **Quality:** MMLU-Pro accuracy per model with its 95% range, speed vs quality
  with the models no one beats on both, accuracy by subject, and an answer
  browser with every question and each model's pick.
- **Model:** a per-metric score breakdown, the run's settings, and eight charts.
- **Compare:** two models side by side, metric by metric, with overlaid charts.
- **Runs:** every stored run, with its CSVs.
- **How it works:** the tests, an interactive "follow one request" view, and
  the scoring formulas with a worked example.

It supports every finding in the topic [README](../../../README.md).

This is a copy of
[quirq-ai/llm-benchmark-dashboard](https://github.com/quirq-ai/llm-benchmark-dashboard),
which also deploys on its own at
https://llm-benchmark-dashboard-roan.vercel.app/. Change it there first, then copy `src/`,
`runs/`, `evals/`, `test/` and `build.mjs` here. The scoring and how to add a run are explained in
that repo's README.

## Requirements

Node 22 (the hub's version). No npm dependencies. d3 7.9.0 is vendored in
`vendor/` (ISC licence, `vendor/LICENSE-d3.txt`).

## Run

```bash
npm test          # scoring tests
npm run build     # validates runs/ and evals/ and writes dist/ with relative paths
npm run dev       # builds, then serves dist/ on http://localhost:3000
```

The hub builds it as part of `npm run build` at the repo root, because the
topic lists it as a devDependency.

## What you should see

The header "quirq | bench", the title "Which open model serves best on one GPU?",
four stat tiles (8 models, 10 runs, 94,635 requests, 8 Dec 2026), and a ranked
table of eight models with five categories (Quality last). Under Balanced,
gpt-oss-20b is first at 88, Qwen3.5-4B second at 83 and PhoneLLM Mini Alpha 2
third at 82; gpt-oss-120b is last at 65. Every preset puts gpt-oss-20b first.
The Quality page ranks Qwen3.6-35B-A3B first at 85.9% and PhoneLLM Mini Alpha 2
last at 60.8%. The users charts of the six smaller models go to 2,048 users;
scores use only the steps every run has (up to 512 users).
