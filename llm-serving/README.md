# LLM serving

How fast, and for how many people at once, one RTX PRO 6000 serves eight
open-weight models with vLLM: speed per user, total throughput, time to first
token, prompt length, and where each model's capacity limit comes from; and how
well each answers, on a 2,000-question MMLU-Pro sample. Two
large models (Qwen4-35B-A3B, gpt-oss-120b) and six smaller ones picked for
voice and chat assistants.

| | |
|---|---|
| Status | Published |
| Owner | suraj |
| Started | 2026-12-07 |
| Last updated | 2026-12-08 |

Status is one of: Proposed, Researching, Published, Paused, Archived.

**See it: [bench, the leaderboard](output/app/llm-benchmark-dashboard/)** (also live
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
On 2026-12-08 the same tests ran on six smaller models, one at a time with
nothing else on the GPU, going further: up to 2,048 users and 256 long-document
users. They are PhoneLLM Mini Alpha 2 (FP8), Qwen3.5-4B and Qwen3.5-9B (BF16),
gpt-oss-20b (MXFP4), Gemma-4-26B-A4B (BF16) and Qwen3.6-35B-A3B (FP8), each
served from its model card's vLLM recipe with thinking off (gpt-oss-20b:
reasoning effort low) and no speculative decoding. Their serving configs are in
[services/](https://github.com/quirq-gates/llm-server-rtx-pro-6000/tree/f6bd78620128cca0b7cdb21774bcf4b00d762247/services).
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

### The six smaller models

All numbers in this section are from the runs of 2026-12-08, at benchmark repo
commit `f6bd786`; each run's folder is named in its first source link.

- **gpt-oss-20b is the fastest for one user and carries the most load: 255
  tokens/s alone with the first token after 25 ms, and 13,249 tokens/s in total
  at 2,048 users, with 2,014 requests running at once and the cache only 33%
  full.** Requests still waited to start (median 2.5 s at 1,024 users, 7.6 s
  at 2,048), most likely because vLLM reads at most 8,192 prompt tokens per
  step. Source: [summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/f6bd78620128cca0b7cdb21774bcf4b00d762247/benchmarks/perf/results/gpt-oss-20b/20261208-050209/summary/users.csv) (run `20261208-050209`), rows 1 and 1,024-2,048. Verified: 2026-12-08.
- **PhoneLLM Mini Alpha 2 is second for one user (237 tokens/s, 23 ms) and
  keeps its writing speed on long prompts: 239 tokens/s at 1K tokens and 206 at
  262K.** It works on at most about 794 short chats at once (cache 99.9% full)
  and reaches 6,336 tokens/s in total. Source: [summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/f6bd78620128cca0b7cdb21774bcf4b00d762247/benchmarks/perf/results/phonellm-mini-alpha-2/20261208-081304/summary/users.csv) (run `20261208-081304`),
  [summary/context.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/f6bd78620128cca0b7cdb21774bcf4b00d762247/benchmarks/perf/results/phonellm-mini-alpha-2/20261208-081304/summary/context.csv). Verified: 2026-12-08.
- **PhoneLLM Mini Alpha 2 holds the most 32K-token documents at once, 104,
  although its cache was only 52% full there; the logs do not show what holds
  it at 104.** gpt-oss-20b holds 81, Qwen3.5-4B 63, Qwen3.6-35B-A3B 58,
  Qwen3.5-9B 55 and Gemma-4-26B-A4B 27, each with its cache full. Source: the
  `peak_running` and `peak_kv_cache_pct` columns of each run's
  summary/longdocs.csv, e.g. [summary/longdocs.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/f6bd78620128cca0b7cdb21774bcf4b00d762247/benchmarks/perf/results/phonellm-mini-alpha-2/20261208-081304/summary/longdocs.csv). Verified: 2026-12-08.
- **The hybrid Qwen models (linear plus full attention) and Gemma hit a cap
  well before 2,048 users: Qwen3.5-4B at about 940 requests at once,
  Qwen3.5-9B at about 820, Gemma-4-26B-A4B at about 507 and Qwen3.6-35B-A3B at
  about 500, each with the cache at 99.9-100%.** Past the cap the median wait
  for the first token at 2,048 users is 36 s, 51 s, 75 s and 64 s. Source:
  [summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/f6bd78620128cca0b7cdb21774bcf4b00d762247/benchmarks/perf/results/qwen3.5-4b/20261208-090214/summary/users.csv), [summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/f6bd78620128cca0b7cdb21774bcf4b00d762247/benchmarks/perf/results/qwen3.5-9b/20261208-035329/summary/users.csv), [summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/f6bd78620128cca0b7cdb21774bcf4b00d762247/benchmarks/perf/results/gemma-4-26b-a4b/20261208-054736/summary/users.csv), [summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/f6bd78620128cca0b7cdb21774bcf4b00d762247/benchmarks/perf/results/qwen3.6-35b-a3b-fp8/20261208-070540/summary/users.csv). Verified: 2026-12-08.
- **Qwen3.6-35B-A3B's cache reads full at about 500 short chats, far sooner
  than its 2.1M tokens would suggest; most likely each request also keeps a
  fixed-size state for the linear-attention layers.** This is an inference
  from the cache size in server-kv-cache.log and the samples, not a measured
  breakdown. Source: [server-kv-cache.log](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/f6bd78620128cca0b7cdb21774bcf4b00d762247/benchmarks/perf/results/qwen3.6-35b-a3b-fp8/20261208-070540/server-kv-cache.log),
  [summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/f6bd78620128cca0b7cdb21774bcf4b00d762247/benchmarks/perf/results/qwen3.6-35b-a3b-fp8/20261208-070540/summary/users.csv). Verified: 2026-12-08.
- **Single-user speed: gpt-oss-20b 255 tokens/s, PhoneLLM Mini 237,
  Qwen3.6-35B-A3B 210, Qwen3.5-4B 145, Gemma-4-26B-A4B 135, Qwen3.5-9B 85.**
  First token after 15 to 26 ms for all six. Source: row 1 of each run's
  summary/users.csv. Verified: 2026-12-08.
- **No request failed in any of the six runs.** Two first runs (PhoneLLM Mini,
  Qwen3.5-4B) lost their 1,024- and 2,048-user steps to the benchmark client's
  open-file limit, not to the server; they were re-run with the limit raised
  and are not published. Source: the `failed` columns of each run's summary
  CSVs; [benchmarks/perf/README.md](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/f6bd78620128cca0b7cdb21774bcf4b00d762247/benchmarks/perf/README.md). Verified: 2026-12-08.

### All eight compared

- **On the leaderboard gpt-oss-20b ranks first for every use case (balanced
  90, voice 90, support 89, long-context analysis 91, batch 96), followed by
  PhoneLLM Mini Alpha 2 and Qwen3.5-4B.** The two large models rank last or
  near it: Qwen4-35B-A3B is held back by its cap of 39 requests at once,
  gpt-oss-120b by holding only 11 long documents. Scores are relative to the
  best run on the board and computed only on the steps every run has (up to
  512 users and 128 long-document users). Source: `src/scoring.js` and
  `runs/` in [the app](output/app/llm-benchmark-dashboard/). Verified: 2026-12-08.
  With quality counted as a fifth category (below), gpt-oss-20b still ranks
  first for every use case (balanced 88).

### Answer quality (MMLU-Pro)

Every model answered the same 2,000 MMLU-Pro questions (10 options, 14
subjects, sampled in proportion from the 12,032-question test set), served by
the same vLLM setup as the speed tests, with thinking off (gpt-oss: reasoning
effort low), the official zero-shot chain-of-thought prompt, greedy decoding
and up to 8,192 tokens per answer. Each 95% range is about ±2 points.

- **Qwen3.6-35B-A3B answers best: 85.9% (84.3–87.3%), then Gemma-4-26B-A4B
  83.6%, Qwen4-35B-A3B 81.6% and Qwen3.5-9B 81.3%; the last two cannot be told
  apart.** gpt-oss-120b scores 77.2%, Qwen3.5-4B 76.1%, gpt-oss-20b 69.5% and
  PhoneLLM Mini Alpha 2 60.8%. Source: each model's `summary.json` under
  [benchmarks/quality/results](https://github.com/quirq-gates/llm-server-rtx-pro-6000/tree/6ef824735a8fb4c40ca5b1910c906d8e66222afb/benchmarks/quality/results). Verified: 2026-12-08.
- **The fastest servers answer worst, and the best answerers serve slowest.**
  gpt-oss-20b leads every serving preset but is seventh on quality; Qwen3.6-35B-A3B
  is first on quality and fourth on serving. Models no other model beats on
  both: Qwen3.6-35B-A3B, Qwen3.5-4B and gpt-oss-20b. Source: the Quality page
  of [the app](output/app/llm-benchmark-dashboard/). Verified: 2026-12-08.
- **Qwen3.5 and Qwen3.6 reason at length even with thinking off: 1,350 to
  1,600 tokens per answer, against 650 for Qwen4, 740 for Gemma, 360 to 370 for
  gpt-oss and 200 for PhoneLLM Mini.** That makes each of their answers several
  times slower and costlier. 128 of 2,000 Qwen3.5-4B answers ran out of the 8,192-token budget (mostly long
  engineering and physics working, rarely loops) and count as wrong unless a
  letter could still be read. Source: `output_tokens_mean` and `truncated` in
  each `summary.json`. Verified: 2026-12-08.
- **Law is the hardest subject for every model (34% to 70%) and math among the
  easiest (74% to 95%).** Subjects have 63 to 225 questions, so their ranges
  are wide (about ±8 points at 120 questions). Source: each model's
  `subjects.csv`. Verified: 2026-12-08.

### Open questions

- Which vLLM settings (prefix caching, block size, cache memory share) raise
  the cap of 39, and what that costs in single-user speed.
- How the models rank on other quality tests (coding, instruction following,
  long answers), and with thinking on; only MMLU-Pro with thinking off is
  measured here.
- How many long documents gpt-oss-120b holds with a larger cache
  (`--gpu-memory-utilization` above 0.90).
- How the two compare with reasoning switched to the same footing; gpt-oss
  cannot turn reasoning off.
- Whether a larger `max_num_batched_tokens` (8,192 now) cuts the wait for the
  first token on gpt-oss-20b at 1,024 users and above, where the cache is far
  from full.
- What holds PhoneLLM Mini Alpha 2 at 104 long documents with its cache half
  full.
- How the two large models do at 1,024 and 2,048 users, which they were not
  tested at; until then the scores stop at 512.
- Speculative decoding (MTP) for the Qwen3.5/3.6 models, which their model
  cards recommend and which was off here.

## Status and progress

- [x] GOAL.md filled in and agreed with the requester
- [x] AGENTS.md filled in
- [x] Research under way
- [x] Findings verified against sources
- [x] Requested outputs published

## Published outputs

| Format | File | Date | Notes |
|---|---|---|---|
| app | [output/app/llm-benchmark-dashboard/](output/app/llm-benchmark-dashboard/) | 2026-12-08 | bench: leaderboard of every stored run, scored against the best on the board, with MMLU-Pro quality (ranking, speed vs quality, subjects, answer browser): use-case presets with adjustable weights and targets, per-model detail, side-by-side compare, all runs, and an interactive explanation of the tests and scores. |
| onepager | [output/onepager/2026-12-07-qwen4-serving-capacity.md](output/onepager/2026-12-07-qwen4-serving-capacity.md) | 2026-12-07 | The answer in one page: speed, capacity, the cap and what it means for users. |
| onepager | [output/onepager/2026-12-07-qwen4-vs-gpt-oss.md](output/onepager/2026-12-07-qwen4-vs-gpt-oss.md) | 2026-12-07 | Which model serves more people, which handles long documents, and when to use each. |
| report | [output/report/2026-12-07-qwen4-serving-benchmark.md](output/report/2026-12-07-qwen4-serving-benchmark.md) | 2026-12-07 | Setup, method, every result, why the cap exists, limits and how to reproduce. Figure in [output/report/2026-12-07-qwen4-serving-benchmark/](output/report/2026-12-07-qwen4-serving-benchmark/). |
| report | [output/report/2026-12-07-gpt-oss-serving-benchmark.md](output/report/2026-12-07-gpt-oss-serving-benchmark.md) | 2026-12-07 | gpt-oss-120b: setup, method, every result, the comparison with Qwen4, limits and how to reproduce. |
