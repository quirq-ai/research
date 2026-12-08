# LLM serving

How fast, and for how many people at once, one RTX PRO 6000 serves
Qwen4-35B-A3B and gpt-oss-120b with vLLM: speed per user, total throughput,
time to first token, prompt length, and where each model's capacity limit
comes from.

| | |
|---|---|
| Status | Published |
| Owner | suraj |
| Started | 2026-12-07 |
| Last updated | 2026-12-07 |

Status is one of: Proposed, Researching, Published, Paused, Archived.

**See it: [the leaderboard](output/app/llm-benchmark-dashboard/)** (also live
on its own at [llm-benchmark-dashboard-roan.vercel.app](https://llm-benchmark-dashboard-roan.vercel.app/), from
[quirq-ai/llm-benchmark-dashboard](https://github.com/quirq-ai/llm-benchmark-dashboard)).

## What this topic is

quirq has a cloud VM with one NVIDIA RTX PRO 6000 Blackwell (96 GB) that
serves open-weight models through an OpenAI-compatible API. This topic
measures what that API can carry with two models: Qwen4-35B-A3B, a
mixture-of-experts model with 3B active parameters, run in BF16 with thinking
off and a 1M-token context; and gpt-oss-120b, run in MXFP4 as released with
reasoning effort low and its 131K-token context. The same three tests were run on each model with `vllm bench serve` on 2026-12-07: real
ChatGPT conversations (ShareGPT) at 1 to 512 simultaneous users, one user
with prompts of 1K tokens up to each model's limit, and 32K-token documents at 1 to 128 users.
Every step used a fresh random seed, so no step was served from cache. The
setup, scripts and every raw result are in
[llm-server-rtx-pro-6000](https://github.com/quirq-gates/llm-server-rtx-pro-6000/tree/3316529cc7ddd4378029a3258da31a3a4a20bd6f).
Purpose and research action live in [GOAL.md](GOAL.md).

## Research and findings so far

### Qwen4-35B-A3B

All numbers in this section are from the run started 2026-12-07 21:27 UTC,
results folder `20261207-212702`, at benchmark repo commit `3316529`.

- **One user gets a median of 195 tokens/s, and the answer starts after a
  median of 39 ms.** Speculative decoding keeps about 2.5 drafted tokens per
  step. Source: [summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/users.csv), row 1;
  [users_c001.json](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/users_c001.json). Verified: 2026-12-07.
- **The server processes at most 39 short-chat requests at once; past that,
  requests wait in line.** From 64 users up, the peak running count stays at
  39 with the KV cache at 99.6%, and up to 473 requests wait. Source:
  [summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/users.csv),
  [samples.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/samples.csv). Verified: 2026-12-07.
- **Total output levels off at about 1,500 tokens/s: 1,047 at 32 users, 1,447
  at 64 and 1,517 at 512.** Per user, speed falls from 195 tokens/s alone to
  about 40 tokens/s at 64 users and above. Source:
  [summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/users.csv). Verified: 2026-12-07.
- **Past the cap, waiting dominates: median time to first token is 0.19 s at
  32 users, 2.9 s at 64 and 58 s at 512.** Source:
  [summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/users.csv). Verified: 2026-12-07.
- **Prompt length mostly changes the wait, not the writing speed: time to
  first token is 0.06 s at 1K tokens, 1.3 s at 32K, 5.2 s at 131K, 24 s at
  524K and 54 s at 1M.** The server reads prompts at 17,000 to 27,000
  tokens/s at every length. Writing speed varies between about 120 and 300
  tokens/s with no trend, because random-token prompts make speculative
  decoding's hit rate jumpy. Source:
  [summary/context.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/context.csv). Verified: 2026-12-07.
- **With 32K-token prompts the cap drops to 24 requests at once; total output
  stays near 320 to 340 tokens/s from 16 users up, and each user gets about
  18 tokens/s.** Source: [summary/longdocs.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/longdocs.csv).
  Verified: 2026-12-07.
- **The cap comes from how the cache is cut up, not from the GPU's compute or
  the amount of text.** vLLM sets 2,176-token cache blocks so that Qwen4's two
  kinds of attention state share one page size, and the cache holds 1,019
  blocks (about 2.06M tokens). At the cap, 39 short chats hold about 19K
  tokens of text yet fill 99.6% of the cache, so each request reserves about
  26 blocks however short it is (inference from these figures). Source:
  [server-kv-cache.log](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/server-kv-cache.log),
  [summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/users.csv). Verified: 2026-12-07.
- **No request failed: 0 of 3,630, up to 512 simultaneous users and 1M-token
  prompts.** Source: the `failed` column of the three summary CSVs in
  [summary/](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/). Verified: 2026-12-07.

### gpt-oss-120b

All numbers in this section are from the run started 2026-12-07 23:06 UTC,
results folder `20261207-230642`, at benchmark repo commit `2815ff9`. Same
steps and seeds as Qwen4; the prompt-length test stops at 130,816 tokens
because the model accepts at most 131,072.

- **One user gets a median of 184 tokens/s, and the answer starts after a
  median of 42 ms.** Source: [summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/summary/users.csv), row 1.
  Verified: 2026-12-07.
- **No cap was reached with short chats: at 512 users, 511 requests ran at
  once with the cache at most 72% full, and total output reached 4,483
  tokens/s, still rising.** Each person's speed fell to 14 tokens/s, and the
  median start was 0.5 s (slowest 10%: 4.4 s). Source:
  [summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/summary/users.csv). Verified: 2026-12-07.
- **With 32K-token prompts only 11 requests run at once; total output stays
  near 190 tokens/s and starts reach 5 minutes at 128 users.** The cache
  holds 342,707 tokens. Source:
  [summary/longdocs.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/summary/longdocs.csv),
  [server-kv-cache.log](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/server-kv-cache.log). Verified: 2026-12-07.
- **Time to first token is 0.06 s at 1K tokens, 1.7 s at 32K and 12.7 s at
  130,816 tokens; writing slows from 184 to 113 tokens/s as the prompt
  grows.** Source: [summary/context.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/summary/context.csv).
  Verified: 2026-12-07.
- **No request failed: 0 of 3,624.** Source: the `failed` column of the three
  summary CSVs in [summary/](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/summary/). Verified: 2026-12-07.

### The two compared

- **Under load the two fail in opposite ways: Qwen4 holds each person at about
  40 tokens/s and makes the rest wait (58 s median start at 512 users);
  gpt-oss starts everyone within about 0.5 s and shares the GPU, so each gets
  14 tokens/s and the total is about three times higher (4,483 against 1,517
  tokens/s).** For long documents Qwen4 is ahead: 24 against 11 at once, and
  prompts up to 1M against 131K tokens. Source: the two users.csv and
  longdocs.csv files linked above. Verified: 2026-12-07.

### Open questions

- Which vLLM settings (prefix caching, block size, cache memory share) raise
  the cap of 39, and what that costs in single-user speed.
- Answer quality: speed is measured here; intelligence benchmarks are a
  later topic.
- How many long documents gpt-oss-120b holds with a larger cache
  (`--gpu-memory-utilization` above 0.90).
- How the two compare with reasoning switched to the same footing; gpt-oss
  cannot turn reasoning off.

## Status and progress

- [x] GOAL.md filled in and agreed with the requester
- [x] AGENTS.md filled in
- [x] Research under way
- [x] Findings verified against sources
- [x] Requested outputs published

## Published outputs

| Format | File | Date | Notes |
|---|---|---|---|
| app | [output/app/llm-benchmark-dashboard/](output/app/llm-benchmark-dashboard/) | 2026-12-08 | Leaderboard of every stored run, scored against the best on the board: use-case presets with adjustable weights and targets, per-model detail, side-by-side compare, all runs, and an interactive explanation of the tests and scores. |
| onepager | [output/onepager/2026-12-07-qwen4-serving-capacity.md](output/onepager/2026-12-07-qwen4-serving-capacity.md) | 2026-12-07 | The answer in one page: speed, capacity, the cap and what it means for users. |
| onepager | [output/onepager/2026-12-07-qwen4-vs-gpt-oss.md](output/onepager/2026-12-07-qwen4-vs-gpt-oss.md) | 2026-12-07 | Which model serves more people, which handles long documents, and when to use each. |
| report | [output/report/2026-12-07-qwen4-serving-benchmark.md](output/report/2026-12-07-qwen4-serving-benchmark.md) | 2026-12-07 | Setup, method, every result, why the cap exists, limits and how to reproduce. Figure in [output/report/2026-12-07-qwen4-serving-benchmark/](output/report/2026-12-07-qwen4-serving-benchmark/). |
| report | [output/report/2026-12-07-gpt-oss-serving-benchmark.md](output/report/2026-12-07-gpt-oss-serving-benchmark.md) | 2026-12-07 | gpt-oss-120b: setup, method, every result, the comparison with Qwen4, limits and how to reproduce. |
