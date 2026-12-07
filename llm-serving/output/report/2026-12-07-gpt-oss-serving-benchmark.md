# Serving gpt-oss-120b on one RTX PRO 6000: speed, latency and capacity

Benchmark run 2026-12-07, results folder `20261207-230642`, benchmark repo
[llm-server-rtx-pro-6000](https://github.com/quirq-gates/llm-server-rtx-pro-6000/tree/2815ff939ea3592f9803e24caa9ff50b2eb4530e)
at commit `2815ff9`. The same test as
[the Qwen4-35B-A3B report](2026-12-07-qwen4-serving-benchmark.md), on the same GPU.

## Summary

- One user: **184 tokens/s** median, answer starts after **42 ms**.
- **No cap on short chats within the test:** at 512 users, 511 requests ran at
  once with the cache at most 72% full. Each person gets slower (14 tokens/s
  at 512 users), but total output reached **4,483 tokens/s** and was still
  rising; the median start was **0.5 s**.
- **Long documents fit poorly:** with 32K-token prompts only **11** requests run
  at once and total output stays near **190 tokens/s**.
- The context limit is **131,072 tokens**. A 130,816-token prompt starts
  answering after **12.7 s**.
- **0 of 3,624** requests failed.

## Setup

| | |
|---|---|
| GPU | 1× NVIDIA RTX PRO 6000 Blackwell Server Edition, 96 GB |
| Model | openai/gpt-oss-120b, MXFP4 weights as released, reasoning effort `low` |
| Server | vLLM 0.34 (`vllm/vllm-openai:latest`); 131,072-token context; `--gpu-memory-utilization 0.90`; no speculative decoding |
| KV cache | 64-token blocks, 342,707 tokens in total ([server-kv-cache.log](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/server-kv-cache.log)) |

Serving config: [services/gpt-oss-120b/compose.yaml](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/services/gpt-oss-120b/compose.yaml).

## Method

Exactly as in the Qwen4 report: `vllm bench serve` driven by
[run_perf.sh](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/run_perf.sh), the same steps and the same
random seeds, a fresh seed for every step so nothing is served from the
prefix cache, and server state sampled every second
([samples.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/samples.csv)). Two differences, both forced by the model:

- **Prompt lengths stop at the model's limit.** gpt-oss-120b accepts at most
  131,072 tokens including the answer, so the prompt-length test runs 1K, 8K,
  32K and 130,816 tokens (+256 written) instead of going on to 1M.
- **Reasoning cannot be switched off.** Effort was set to `low`, the lowest
  setting; its short reasoning is part of each answer's token budget.

## Results

### More users

| Users | Per person tok/s | Total tok/s | First token, median | First token, slowest 10% | Running at peak | Waiting at peak | Cache at peak |
|---|---|---|---|---|---|---|---|
| 1 | 184.2 | 178.6 | 0.042 s | 0.067 s | 1 | 0 | 0.5% |
| 2 | 136.5 | 249.0 | 0.067 s | 0.086 s | 2 | 0 | 0.3% |
| 4 | 103.2 | 364.2 | 0.087 s | 0.111 s | 4 | 0 | 0.7% |
| 8 | 80.1 | 492.6 | 0.106 s | 0.131 s | 8 | 0 | 1.3% |
| 16 | 55.2 | 718.9 | 0.141 s | 0.289 s | 16 | 0 | 3.1% |
| 32 | 40.3 | 772.2 | 0.188 s | 0.447 s | 32 | 0 | 5.0% |
| 64 | 31.4 | 1,373.7 | 0.226 s | 0.795 s | 64 | 17 | 9.0% |
| 128 | 24.5 | 2,042.8 | 0.290 s | 1.167 s | 128 | 20 | 18.1% |
| 256 | 19.1 | 3,051.3 | 0.379 s | 2.257 s | 256 | 139 | 35.0% |
| 512 | 14.3 | 4,483.3 | 0.503 s | 4.353 s | 511 | 347 | 71.7% |

Source: [summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/summary/users.csv). Every user's requests ran
at once at every step. Total output grows the whole way. The 32-user step
looks low because its answers were shorter (152 tokens on average against
about 200 elsewhere). Some requests waited briefly before starting at 64
users and above, with the cache far from full. vLLM reads at most 8,192
prompt tokens per step ([server-kv-cache.log](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/server-kv-cache.log)),
which is the likely reason (inference). The median start stayed under
0.6 s, but the slowest 10% waited up to 4.4 s at 512 users.

### Longer prompts (one user)

| Prompt tokens | First token | Prompt read speed | Writing speed |
|---|---|---|---|
| 1,024 | 0.06 s | 16,516 tok/s | 184 tok/s |
| 8,192 | 0.35 s | 23,745 tok/s | 176 tok/s |
| 32,768 | 1.73 s | 18,974 tok/s | 158 tok/s |
| 130,816 | 12.66 s | 10,332 tok/s | 113 tok/s |

Source: [summary/context.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/summary/context.csv). Writing slows
steadily as the prompt grows. Reading also slows at the longest prompt.

### Long documents (32K-token prompts)

| Users | Per person tok/s | Total tok/s | First token, median | Running at peak | Cache at peak |
|---|---|---|---|---|---|
| 1 | 157.8 | 102.9 | 1.74 s | 1 | 12.8% |
| 4 | 57.5 | 157.4 | 4.01 s | 4 | 38.5% |
| 16 | 20.0 | 190.7 | 11.74 s | 11 | 99.5% |
| 32 | 18.8 | 192.1 | 58.48 s | 11 | 99.5% |
| 64 | 18.7 | 192.6 | 133.87 s | 11 | 99.5% |
| 128 | 18.7 | 193.1 | 304.30 s | 11 | 99.5% |

Source: [summary/longdocs.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/summary/longdocs.csv). The cache holds about
343K tokens, room for about ten 32K-token documents, and at most 11 ran at
once (the model's sliding-window layers, 128 tokens per its
[config.json](https://huggingface.co/openai/gpt-oss-120b/blob/main/config.json),
keep only part of each prompt).

### Failures

0 failed requests out of 3,624 across the three tests (the `failed` column
of each summary CSV).

## Compared with Qwen4-35B-A3B

| | Qwen4-35B-A3B | gpt-oss-120b |
|---|---|---|
| Speed for one person | 195 tok/s | 184 tok/s |
| First token, one person | 39 ms | 42 ms |
| Requests at once, short chats | 39, the rest queue | 511 at 512 users, no cap reached |
| Speed each person sees at 512 users | 40 tok/s | 14 tok/s |
| First token at 512 users, median | 58 s | 0.5 s |
| Total output at 512 users | 1,517 tok/s | 4,483 tok/s |
| Requests at once, 32K-token prompts | 24 | 11 |
| Longest prompt | 1M tokens (54 s to first token) | 131K tokens (12.7 s) |

Sources: the summary CSVs of both runs ([Qwen4](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/qwen4-35b-a3b/20261207-212702/summary/),
[gpt-oss](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/summary/)).

The two servers fail in opposite ways under load. Qwen4 serves 39 people at
about 40 tokens/s each and makes everyone else wait, so starts grow to a
minute. gpt-oss starts everyone almost at once and spreads the GPU across
all of them, so each person's speed falls instead. 14 tokens/s is still
faster than people read, or than speech at about 3 tokens/s. For many short
conversations gpt-oss carries about three times the load. For long documents
and very long context, Qwen4 is the stronger server here.

## Limits

- One run per model, on one vLLM build each (gpt-oss on vLLM 0.34; Qwen4 on
  an early Qwen4 support image), each with its own default settings. Neither
  server was tuned.
- gpt-oss ran with reasoning effort `low`, Qwen4 with thinking off. Reasoning
  tokens count as output, so the two are not exactly the same workload.
- The cache sizes differ (343K tokens for gpt-oss, 2.06M for Qwen4). A higher
  `--gpu-memory-utilization` would let gpt-oss hold more long documents; this
  was not measured.
- Speed only; answer quality was not measured.

## Reproduce

```bash
docker compose -f services/gpt-oss-120b/compose.yaml up -d
MODEL=gpt-oss-120b TOKENIZER=/data/models/gpt-oss-120b IMAGE=vllm/vllm-openai:latest \
  CTX_LENS_OVERRIDE="1024 8192 32768 130816" EXTRA_BODY='{"reasoning_effort":"low"}' \
  benchmarks/perf/run_perf.sh
python3 benchmarks/perf/analyze.py benchmarks/perf/results/gpt-oss-120b/<timestamp>
```

## Sources

- Benchmark repo at commit 2815ff9:
  [quirq-gates/llm-server-rtx-pro-6000](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/README.md)
- Results: [summary/users.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/summary/users.csv),
  [summary/context.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/summary/context.csv),
  [summary/longdocs.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/summary/longdocs.csv),
  [samples.csv](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/samples.csv),
  [server-kv-cache.log](https://github.com/quirq-gates/llm-server-rtx-pro-6000/blob/2815ff939ea3592f9803e24caa9ff50b2eb4530e/benchmarks/perf/results/gpt-oss-120b/20261207-230642/server-kv-cache.log), and the raw
  `vllm bench serve` JSON next to them.
- Model: [openai/gpt-oss-120b](https://huggingface.co/openai/gpt-oss-120b)
- ShareGPT conversations:
  [anon8231489123/ShareGPT_Vicuna_unfiltered](https://huggingface.co/datasets/anon8231489123/ShareGPT_Vicuna_unfiltered)
