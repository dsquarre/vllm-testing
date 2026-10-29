# vllm-testing: Continuous Batching & Chunked Prefill Benchmarking on NVIDIA T4

An isolation stress-test evaluating the operational breaking point of open-source LLM engines under highly concurrent, zero-cache-hit production traffic profiles.

## Benchmarks
* **Model:** `Qwen/Qwen2.5-1.5B-Instruct`
* **Inference Engine:** vLLM (`PagedAttention` enabled)
* **Optimization Profile:** Chunked Prefill active (`--max-num-batched-tokens 512`)
* **Hardware Target:** 1x NVIDIA T4 (16GB VRAM, Kaggle Tier)
* **Traffic Simulation:** 100 concurrent requests (randomized roles/contents) staggered over a tight 10s window (sustained 10 requests/sec arrival pressure).
* **Cache State:** 0% KV-Cache hits (Absolute worst-case cold prefill state).

## Performance Metrics

| Metric | Measured Value | Operational Insight |
| :--- | :--- | :--- |
| **System Throughput** | **968.20 tokens/sec** | Satures T4 tensor core compute bounds during the decode phase. |
| **Sustained TPOT (P99)**| **40 ms / token** | `PagedAttention` memory blocks hot-swap fluidly without stalling pipelines. |
| **TTFT (P90)** | *9.13 seconds* | Heavy prompt matrices choke low-compute ingestion blocks. |
| **TTFT (P99)** | **9.98 seconds** | High latency profile renders configuration unfit for synchronous UX. |

## Conclusion
This setup confirms that while **vLLM's Continuous Batching** eliminates decode throughput choke points on legacy GPUs, compute constraints on the ingestion path make this architecture strictly optimized for **asynchronous, background offline batch processing workloads**, rather than live user applications.
