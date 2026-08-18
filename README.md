# vllm-testing
## Testing the breaking point of vllm under realistic staggered load in Kaggle T4 GPU
- Model: Qwen/Qwen2.5-1.5B-Instruct
- Engine: vLLM with Continuous Batching and PagedAttention
- Optimization: Chunked Prefill enabled (--max-num-batched-tokens 512)
- Hardware: 1x NVIDIA T4 (16GB VRAM)
- Traffic Profile: 100 unique prompts(randomly pairing 10 random roles with 10 random content) staggered randomly across a 10-second window (10 requests/sec arrival rate).
- Cache State: 0% KV-Cache hit rate (simulating absolute worst-case prefill load).
- Server took 180.011s to load


## Load Test Results:

- Execution Time: **26.571s**
  
- Total Tokens Generated: **25726**

- System Throughput: **968.195 tokens/s**

- TTFT 90th percentile: *9.127s*

- TTFT P99th percentile: **9.977s**

- TPOT 90th percentile: *0.034s*

- TPOT 99th percentile: **0.040s**


## Analysis
1. Throughput of ~968 tokens per second and a sustained TPOT of ~40ms(25tokens/s) shows that Continuous Batching successfully saturated T4's memory during decode phase. Staggering the requests allowed PagedAttention to hot swap memory blocks without stalling.
2. TTFT of ~10s makes it unusable for synchronous user facing applications. T4 lacks the computing capacity required to injest heavy concurrent prompt matrices.
3. Enabling Chunking along with staggered requests prevented the pipeline lockup, keeping TPOT stable

### Conclusion: This hardware and software configuration is highly optimal for asynchronous, background batch processing.
