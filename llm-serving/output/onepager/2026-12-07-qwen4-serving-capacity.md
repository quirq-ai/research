# Qwen4-35B-A3B on one RTX PRO 6000: how many people it can serve

**Question.** How fast is our self-hosted Qwen4-35B-A3B API for one person,
and how many people can use it at the same time?

**Answer.** One person gets about **195 tokens/s**, and the answer starts in
about **40 ms**. The server works on at most **39 requests at once** (24 when
each prompt is a 32K-token document). Up to that point everyone is served
straight away, more slowly each; past it, extra requests wait in line, and
total output levels off at about **1,500 tokens/s**.

## What it means in practice

| Simultaneous users | Speed each person sees | Answer starts after (median) |
|---|---|---|
| 1 | 195 tokens/s | 0.04 s |
| 8 | 75 tokens/s | 0.12 s |
| 32 | 43 tokens/s | 0.19 s |
| 64 | 42 tokens/s | 2.9 s |
| 512 | 40 tokens/s | 58 s |

Short chats: about 260 tokens in and 200 out. Source:
[summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/users.csv).

- **Long prompts cost waiting time, not speed.** The answer starts after
  1.3 s at 32K tokens, 24 s at 512K and 54 s at 1M tokens; the server reads
  17,000 to 27,000 prompt tokens/s. Source:
  [summary/context.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/context.csv).
- **Documents lower the cap.** With 32K-token prompts, 24 requests run at
  once and each person gets about 18 tokens/s from 16 users up. Source:
  [summary/longdocs.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/longdocs.csv).
- **It is reliable.** 0 of 3,630 requests failed. Source: the summary CSVs.

## Why the cap is 39

The limit is the cache layout, not the GPU's compute. vLLM cuts Qwen4's cache
into 2,176-token blocks, 1,019 of them, and each running request reserves
about 26 blocks however short it is. 39 short chats fill 99.6% of a cache that
could hold two 1M-token prompts. Source:
[server-kv-cache.log](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/server-kv-cache.log),
[summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/users.csv). Raising it is the open next step.

## Setup

One NVIDIA RTX PRO 6000 Blackwell (96 GB); vLLM, Qwen4-35B-A3B in BF16,
thinking off, 1M-token context, speculative decoding. Measured with
`vllm bench serve` on 2026-12-07, fresh prompts at every step.
Details: [the report](../report/2026-12-07-qwen4-serving-benchmark.md) and
[the dashboard](../app/llm-benchmark-dashboard/).

## Sources

- Benchmark repo at commit 3316529:
  [llm-server-rtx-pro-6000](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/README.md)
- Results folder: [20261207-212702](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/meta.json) (raw JSON, logs, `samples.csv`, `summary/`)
