# llm-benchmark-dashboard

A dashboard of every result in this topic: speed each person sees and total
output by number of users, time to first token, the server's queue during the
test, prompt length up to 1M tokens, 32K-token documents, and the full table.
It supports every finding in the topic [README](../../../README.md).

This is a copy of
[quirq-ai/llm-benchmark-dashboard](https://github.com/quirq-ai/llm-benchmark-dashboard),
which also deploys on its own. Change it there first, then copy `src/`,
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

The title "Qwen4-35B-A3B on one RTX PRO 6000", four headline figures (195,
39, 39, 1,517) and eight charts, then a table of the users test. The data is
the four CSVs in `data/`, copied from the benchmark's `summary/` folder.
