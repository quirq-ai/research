# llm-benchmark-dashboard

A dashboard of every result in this topic, for both models: a side-by-side
comparison, then one model in detail (a toggle switches between them): speed
each person sees and total output by number of users, time to first token,
the server's queue during the test, prompt length, 32K-token documents, and
the full table.
It supports every finding in the topic [README](../../../README.md).

This is a copy of
[quirq-ai/llm-benchmark-dashboard](https://github.com/quirq-ai/llm-benchmark-dashboard),
which also deploys on its own at
https://llm-benchmark-dashboard-roan.vercel.app/. Change it there first, then copy `src/`,
`data/` and `build.mjs` here.

## Requirements

Node 22 (the hub's version). No npm dependencies; d3 7.9.0 is vendored in
`vendor/` (ISC licence, `vendor/LICENSE-d3.txt`).

## Run

```bash
npm run build     # writes dist/ with relative paths
npm run dev       # builds, then serves dist/ on http://localhost:3000
```

The hub builds it as part of `npm run build` at the repo root, because the
topic lists it as a devDependency.

## What you should see

The title "Two models on one RTX PRO 6000", a comparison table and four
comparison charts, then the selected model's four headline figures (Qwen4:
195, 39, 39, 1,517), eight charts and a table of the users test. Adding
`#model=gpt-oss-120b` to the URL opens the gpt-oss view. The data is in
`data/<model>/`, copied from each run's `summary/` folder.
