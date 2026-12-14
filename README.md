# Jiazhan Yu

**Harbin Institute of Technology, Shenzhen** · LLM inference and GPU systems

I'm looking for an internship in **AI infrastructure or efficient inference**.

[AIMIA Lab ↗](https://aimia-pku.github.io/)　·　[Code ↗](https://github.com/yujiazhan/majian)　·　[Benchmarks ↗](https://github.com/yujiazhan/majian/blob/main/REPORT.md)

## [Majian · 码间](https://github.com/yujiazhan/majian)

Majian answers questions about a Git repository and cites the exact lines in the indexed commit. I built a replay benchmark to study what happens to short requests when a long prompt enters the queue.

**How much prefill work should run between decode steps?** I replayed the same mix of short and long prompts on one RTX 3090 with Qwen3-4B in BF16. Larger chunks cut the wait for the first token, but goodput barely changed until I enabled CUDA Graphs.

[![Short-request p95 latency fell from 1,957 to 393 to 242 ms. Goodput was 2.56, 2.51 and 6.35 requests per second.](./assets/majian.svg)](https://github.com/yujiazhan/majian/blob/main/REPORT.md)

<sub>Median of three runs with 12 requests each. A request counts toward goodput if the first token arrives within 2 seconds and no gap between tokens exceeds 150 ms.</sub>

[Replay the workload](https://github.com/yujiazhan/majian/blob/main/benchmarks/replay.py)　·　[Compare routing policies](https://github.com/yujiazhan/majian/blob/main/ROUTING.md)　·　[Inspect eight-GPU results](https://github.com/yujiazhan/majian/blob/main/examples/eight-gpu-scaling.json)

## Efficient KV Cache Compression

A research project on memory-efficient long-context inference through joint low-rank compression and quantization of the KV cache. The project explores adaptive resource allocation and GPU kernel optimization to reduce memory consumption while preserving model quality.

**Technologies** · PyTorch · Triton · CUDA · Quantization · Low-Rank Approximation

📝 Manuscript in preparation for ACL. Code and manuscript are currently private.

`Python`  `PyTorch`  `CUDA`  `Triton`  `Linux`
