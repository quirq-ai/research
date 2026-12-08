# Goal: llm-serving

## Purpose

quirq runs open-weight LLMs on its own GPU machine. Before anyone builds on
that API, they need to know what it can carry: how fast one person gets an
answer, how many people can use it at once, what happens past that, and how
long prompts change the wait. This topic answers that for one machine and one
model, and two models compared, with every number traceable to a raw benchmark
result.

## Research questions

1. How fast does one user get tokens, and how soon does the answer start?
2. How many requests does the server process at once, and what happens to
   speed and waiting time as more people send requests at the same moment?
3. How do time to first token and writing speed change with prompt length,
   from 1K up to 1M tokens?
4. What limits the number of requests processed at once?
5. How do Qwen4-35B-A3B and gpt-oss-120b compare on the same test, and which
   suits which workload?
6. Which smaller model (up to about 35B total) serves a voice or chat
   assistant best on the same machine, tested up to 2,048 users?

## Research action

Serve Qwen4-35B-A3B (BF16) with vLLM on one NVIDIA RTX PRO 6000 Blackwell
(96 GB) and load it with `vllm bench serve` in three tests: real ShareGPT
conversations at 1 to 512 simultaneous users; one user with exact-length
prompts of 1K to 1M tokens; and 32K-token prompts at 1 to 128 users. Sample
the server's running and waiting requests and KV-cache use every second.
Every step uses a fresh random seed, so nothing is served from the prefix
cache. Publish the scripts and raw results, and present them as a dashboard,
a report and a one-pager.

## Scope

**In scope:**

- Speed, latency and capacity of Qwen4-35B-A3B (BF16, thinking off) and
  gpt-oss-120b (MXFP4, reasoning effort low) on one RTX PRO 6000, with the
  vLLM settings in the benchmark repo.
- The same for six smaller models (PhoneLLM Mini Alpha 2, Qwen3.5-4B,
  Qwen3.5-9B, gpt-oss-20b, Gemma-4-26B-A4B, Qwen3.6-35B-A3B), with users up to
  2,048 and long documents up to 256 users.
- The reason for the cap on requests processed at once, as far as vLLM's
  own log and the samples show it.
- Answer quality of all eight on a 2,000-question MMLU-Pro sample, thinking
  off, served by the same setup (added 2026-12-08).

**Out of scope:**

- Other quality benchmarks (coding, instruction following) and thinking-on runs.
- Other models, other GPUs and other serving engines.
- Tuning the server to raise the cap; recorded as an open question.

## Done when

- Every number in the outputs links to a raw result file at a recorded commit.
- The dashboard draws from the same summary CSVs the benchmark produced.

## Requested outputs

Tick only the formats the requester asked for. Agents publish into these
folders and no others.

- [x] onepager: `output/onepager/`
- [ ] slide: `output/slide/`
- [x] report: `output/report/`
- [x] app: `output/app/`

Requested by: suraj, on 2026-12-07 (a dashboard of all results, plus a
report and a one-pager; replaces the earlier topics on the hub). The same test on gpt-oss-120b,
with its report, was requested by suraj the same day.
