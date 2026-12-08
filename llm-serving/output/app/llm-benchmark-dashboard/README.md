# llm-benchmark-dashboard

A leaderboard of every benchmark run in this topic. Each run is stored in
`runs/<model>__<timestamp>/` (four summary CSVs and a `meta.json`) and scored
against the best run on the board. The pages:

- **Leaderboard:** models ranked overall or by category. Pick a use-case preset
  (balanced, voice & live chat, support with documents, long-context analysis,
  batch throughput), adjust the weights and targets, and plot any two categories.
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
`runs/`, `test/` and `build.mjs` here. The scoring and how to add a run are explained in
that repo's README.

## Requirements

Node 22 (the hub's version). No npm dependencies. d3 7.9.0 is vendored in
`vendor/` (ISC licence, `vendor/LICENSE-d3.txt`).

## Run

```bash
npm test          # scoring tests
npm run build     # validates runs/ and writes dist/ with relative paths
npm run dev       # builds, then serves dist/ on http://localhost:3000
```

The hub builds it as part of `npm run build` at the repo root, because the
topic lists it as a devDependency.

## What you should see

The title "Which open model serves best on one GPU?", four stat tiles (8
models, 10 runs, 94,635 requests, 8 Dec 2026), and a ranked table of eight
models. Under Balanced, gpt-oss-20b is first at 90, PhoneLLM Mini Alpha 2
second at 84 and Qwen3.5-4B third at 81; gpt-oss-120b is last at 59. Every
preset puts gpt-oss-20b first. The users charts of the six smaller models go
to 2,048 users; scores use only the steps every run has (up to 512 users).
