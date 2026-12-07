# Agent instructions: llm-serving

Read the root [AGENTS.md](../AGENTS.md) first. This file adds instructions for
this topic only.

## What to research

1. Run the benchmark in
   [llm-server-rtx-pro-6000](https://github.com/quirq-gates/llm-server-rtx-pro-6000)
   (`benchmarks/perf/run_perf.sh`, then `analyze.py` on the results folder).
2. Commit the raw results there, and record the commit.
3. Copy the four `summary/*.csv` files into
   `output/app/llm-benchmark-dashboard/data/` and update the numbers in the
   README, the one-pager and the report.

## Sources

**Prefer:** the raw `vllm bench serve` JSON, `samples.csv` and the summary
CSVs in the benchmark repo at a recorded commit, and vLLM's own startup log
(`server-kv-cache.log`) for cache layout.

**Avoid:** vendor speed claims and numbers from other hardware; they do not
describe this machine.

## How to verify

- Each number in an output matches its CSV row (rounded as written).
- Links point at the benchmark repo at a full commit hash, not at `main`.
- The dashboard builds (`npm run build` in `output/app/llm-benchmark-dashboard/`)
  and every chart draws at desktop and phone widths.
- No IP addresses, hostnames, cloud project ids or usernames in any output.

## Publishing

Follow steps 5 to 8 of the root [AGENTS.md](../AGENTS.md): publish only into
the formats ticked in [GOAL.md](GOAL.md), then update [README.md](README.md)
and run `npm run topics` at the repo root.

## Topic-specific notes

- The dashboard is also its own repo,
  [quirq-ai/llm-benchmark-dashboard](https://github.com/quirq-ai/llm-benchmark-dashboard).
  Change it there first, then copy `src/`, `data/` and `build.mjs` here, so
  the two stay the same.
