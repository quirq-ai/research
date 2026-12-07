# Serving Qwen4-35B-A3B on one RTX PRO 6000: speed, latency and capacity

Benchmark run 2026-12-07, results folder `20261207-212702`, benchmark repo
[llm-server-rtx-pro-6000](https://github.com/quirq-gates/llm-server-rtx-pro-6000/tree/3316529cc7ddd4378029a3258da31a3a4a20bd6f)
at commit `3316529`.

## Summary

- One user: **195 tokens/s** median, answer starts after **39 ms**.
- At most **39 requests** are processed at once with short chats, **24** with
  32K-token prompts. Further requests queue.
- Total output levels off at about **1,500 tokens/s** (short chats) and
  **330 tokens/s** (32K-token prompts).
- Time to first token grows with prompt length: **1.3 s** at 32K, **24 s** at
  512K, **54 s** at 1M tokens.
- **0 of 3,630** requests failed.

![The dashboard: every chart from this report](2026-12-07-qwen4-serving-benchmark/dashboard.png)

## Setup

| | |
|---|---|
| GPU | 1× NVIDIA RTX PRO 6000 Blackwell Server Edition, 96 GB |
| CPU, RAM | AMD EPYC 9B45 (24 cores), 176 GiB |
| Model | Qwen/Qwen4-35B-A3B, BF16 weights, thinking off (`reasoning_effort: none`) |
| Server | vLLM, `vllm/vllm-openai:qwen4` image; 1,048,576-token context; NVFP4 KV cache; MTP speculative decoding (3 drafted tokens); the model's n-gram table (41 GB) kept in CPU RAM |

Serving config: [services/qwen4-35b-a3b/compose.yaml](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/services/qwen4-35b-a3b/compose.yaml).
Hardware: [README](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/README.md#hardware).

## Method

The tool is `vllm bench serve`, driven by
[run_perf.sh](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/run_perf.sh); the summary CSVs come from
[analyze.py](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/analyze.py). Three tests:

1. **Users.** Real ChatGPT conversations from ShareGPT (about 260 tokens in,
   200 out), with 1, 2, 4 ... 512 users each sending requests at the same
   moment; at least 24 requests per step, 3 per user from 16 users up.
2. **Context.** One user, synthetic prompts of exactly 1K, 8K, 32K, 131K,
   262K, 524K and 1M tokens, 256 tokens written each.
3. **Long documents.** 32,768-token synthetic prompts, 512 tokens written, at
   1, 4, 16, 32, 64 and 128 users.

Every step uses a new random seed, so no prompt was served from the prefix
cache of an earlier step: the worst case, where every user sends something
new. The server's running and waiting requests, KV-cache use and GPU power
were sampled every second ([samples.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/samples.csv)).

**Terms.** *Speed each person sees*: output tokens per second for one request
once it has started, median across requests. *Time to first token*: from
sending a request to receiving the first token, including any time waiting in
line. *Total output*: output tokens per second across all requests together.

## Results

### More users

| Users | Per person tok/s | Total tok/s | First token, median | First token, slowest 10% | Running at peak | Waiting at peak |
|---|---|---|---|---|---|---|
| 1 | 194.7 | 204.5 | 0.039 s | 0.059 s | 1 | 0 |
| 2 | 158.8 | 275.9 | 0.067 s | 0.082 s | 2 | 0 |
| 4 | 114.2 | 390.6 | 0.083 s | 0.112 s | 4 | 0 |
| 8 | 74.6 | 573.7 | 0.119 s | 0.123 s | 8 | 0 |
| 16 | 58.0 | 807.4 | 0.154 s | 0.227 s | 16 | 0 |
| 32 | 43.1 | 1,046.5 | 0.194 s | 0.387 s | 32 | 0 |
| 64 | 41.9 | 1,446.6 | 2.906 s | 4.263 s | 39 | 25 |
| 128 | 40.2 | 1,474.0 | 10.551 s | 11.807 s | 39 | 89 |
| 256 | 39.9 | 1,500.9 | 26.649 s | 28.554 s | 39 | 217 |
| 512 | 40.0 | 1,517.0 | 57.822 s | 60.58 s | 39 | 473 |

Source: [summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/users.csv). Up to 32 users every
request is processed at once: each gets slower, the server does more in total.
From 64 up the server holds 39 running and queues the rest, so per-person
speed stops falling and total output flattens; what grows is the wait.

### Longer prompts (one user)

| Prompt tokens | First token | Prompt read speed | Writing speed |
|---|---|---|---|
| 1,024 | 0.06 s | 17,067 tok/s | 144 tok/s |
| 8,192 | 0.31 s | 26,771 tok/s | 118 tok/s |
| 32,768 | 1.28 s | 25,700 tok/s | 264 tok/s |
| 131,072 | 5.24 s | 25,019 tok/s | 226 tok/s |
| 262,144 | 11.06 s | 23,693 tok/s | 219 tok/s |
| 524,288 | 24.39 s | 21,500 tok/s | 302 tok/s |
| 1,000,000 | 54.19 s | 18,455 tok/s | 206 tok/s |

Source: [summary/context.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/context.csv). Time to first token
grows about in line with prompt length. Writing speed jumps around because
random-token prompts make it unpredictable how many of the 3 drafted tokens
the model keeps; read it as about 120 to 300 tokens/s at any length, not as a
trend. A 1M-token prompt used 49.4% of the KV cache.

### Long documents (32K-token prompts)

| Users | Per person tok/s | Total tok/s | First token, median | Running at peak | KV cache at peak |
|---|---|---|---|---|---|
| 1 | 207.3 | 135.1 | 1.27 s | 1 | 4.9% |
| 4 | 80.8 | 232.1 | 1.61 s | 4 | 17.0% |
| 16 | 30.1 | 319.0 | 2.92 s | 16 | 66.2% |
| 32 | 18.5 | 323.3 | 15.10 s | 24 | 98.4% |
| 64 | 17.6 | 337.8 | 61.51 s | 24 | 98.4% |
| 128 | 17.5 | 334.1 | 158.90 s | 24 | 98.4% |

Source: [summary/longdocs.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/longdocs.csv).

### Failures

0 failed requests out of 3,630 across the three tests (the `failed` column
of each summary CSV).

## Why at most 39 requests run at once

From vLLM's startup log ([server-kv-cache.log](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/server-kv-cache.log)):

- "Setting attention block size to 2176 tokens to ensure that attention page
  size is >= mamba page size." Qwen4 mixes linear attention layers, whose
  state vLLM pages like a Mamba state, with full attention layers, and vLLM
  makes both share one page size.
- "Extended KV cache to 1019 blocks" and "GPU KV cache size: 2,058,764 tokens".

From the samples: with 64 or more short-chat users the server held 39
requests running and the cache at 99.6%
([summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/users.csv)). Those 39 requests hold about
19K tokens of text, about 1% of the 2.06M-token cache.

**Inference:** each running request reserves about 26 of the 1,019 blocks
(1,019 / 39) regardless of its length, so the cache fills with reserved
blocks, not with text. This is consistent with the 32K-token test, where 24
requests (about 42 blocks each) filled 98.4%. How vLLM splits those blocks
between layer groups is not shown in the log and was not measured.

## Limits

- One model, one GPU, one vLLM build (an early Qwen4 support image); numbers
  will move with vLLM versions and settings.
- Synthetic prompts in the context and long-document tests are random tokens;
  real documents would give speculative decoding a steadier hit rate.
- Speed only. Answer quality was not measured.
- Thinking was off. With thinking on, each answer has more output tokens, so
  the wait for a finished answer grows; this was not measured.

## Reproduce

```bash
docker compose -f services/qwen4-35b-a3b/compose.yaml up -d
benchmarks/perf/run_perf.sh            # about 30 minutes
python3 benchmarks/perf/analyze.py benchmarks/perf/results/<model>/<timestamp>
```

Full instructions: [the benchmark repo README](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/README.md).

## Sources

- Benchmark repo at commit 3316529:
  [quirq-gates/llm-server-rtx-pro-6000](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/README.md)
- Results: [summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/users.csv),
  [summary/context.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/context.csv),
  [summary/longdocs.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/longdocs.csv),
  [samples.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/samples.csv),
  [server-kv-cache.log](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/3316529cc7ddd4378029a3258da31a3a4a20bd6f/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/server-kv-cache.log), and the raw
  `vllm bench serve` JSON next to them.
- ShareGPT conversations:
  [anon8231489123/ShareGPT_Vicuna_unfiltered](https://huggingface.co/datasets/anon8231489123/ShareGPT_Vicuna_unfiltered)
- Model: [Qwen/Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)
