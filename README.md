# kv-cache-study

When is it better to load a KV cache from disk than to recompute it?

## First result: prefix caching in vLLM

| Prefix caching | Median TTFT |
|---|---|
| Off | 3727.6 ms |
| On (warm cache) | 81.2 ms |

Setup: Qwen2.5-1.5B-Instruct, vLLM 0.34.0, Google Colab T4, FP16.
Document: 4,452 tokens (synthetic). 5 questions per setting, one run.
With caching on, the first request (empty cache) took 3867.0 ms.

This is an early result. Next: a two-tier cache simulator.

## TTFT vs. document length

![TTFT vs. document length](ttft_by_length.png)

Median of 3 runs per length. Cold = new document, warm = cached in GPU memory.

[Notebook](notebooks/01_ttft_baseline.ipynb)
