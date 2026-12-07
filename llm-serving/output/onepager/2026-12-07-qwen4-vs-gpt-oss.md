# Qwen4-35B-A3B or gpt-oss-120b: which serves more people on one RTX PRO 6000?

**Question.** On our one-GPU server, which model should carry many users at
once, and which handles long documents better?

**Answer.** For one person they are almost the same (about **190 tokens/s**,
answers start in about **40 ms**). Under load they differ sharply.
**gpt-oss-120b** ran all 512 users at once and reached **4,483 tokens/s** in
total. Answers still started in about **0.5 s** (median), with each person at
14 tokens/s. **Qwen4-35B-A3B** works on at most **39** requests at once and
queues the rest. Past that point answers start after up to a minute, at about
40 tokens/s each. For long documents it is the other way round: Qwen4 runs
**24** 32K-token prompts at once and accepts prompts up to **1M** tokens;
gpt-oss runs **11** and stops at **131K**.

| | Qwen4-35B-A3B | gpt-oss-120b |
|---|---|---|
| One person: speed / first token | 195 tok/s / 39 ms | 184 tok/s / 42 ms |
| 32 users: speed each / first token | 43 tok/s / 0.19 s | 40 tok/s / 0.19 s |
| 512 users: speed each / first token | 40 tok/s / 58 s | 14 tok/s / 0.5 s |
| Total output at 512 users | 1,517 tok/s | 4,483 tok/s |
| 32K-token prompts at once | 24 | 11 |
| Longest prompt / first token | 1M / 54 s | 131K / 12.7 s |
| Failed requests | 0 of 3,630 | 0 of 3,624 |

## What to use when

- **Chat, support or voice with many short conversations:** gpt-oss-120b.
  It starts answering everyone quickly. Even at 512 users its 14 tokens/s is
  faster than people read.
- **Long documents, or contexts above 131K tokens:** Qwen4-35B-A3B.
- **Up to about 32 users:** either one; the two measure almost the same.

## Why they differ

Qwen4's cache uses 2,176-token blocks, and each request reserves about 26 of
them however short it is. 39 short chats fill the cache. gpt-oss uses
64-token blocks, so 511 short chats used under three quarters of its cache.
Its cache is small, though: 343K tokens in total, against 2.06M for Qwen4.
So only 11 long documents fit. Sources: each run's
[Qwen4 server-kv-cache.log](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/server-kv-cache.log) and
[gpt-oss server-kv-cache.log](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/server-kv-cache.log).

## Caveats

Neither server was tuned. gpt-oss ran with reasoning effort low, because it
cannot be turned off; Qwen4 ran with thinking off. Speed only: answer quality
was not measured. Details:
[gpt-oss report](../report/2026-12-07-gpt-oss-serving-benchmark.md),
[Qwen4 report](../report/2026-12-07-qwen4-serving-benchmark.md) and
[the dashboard](../app/llm-benchmark-dashboard/).

## Sources

- Benchmark repo at commit 2815ff9:
  [quirq-gates/llm-server-rtx-pro-6000](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/README.md)
- Qwen4 results: [summary/](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/users.csv);
  gpt-oss results: [summary/](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/summary/users.csv)
