# vllm-testing
##Testing the breaking point of vllm under realistic staggered load in Kaggle T4 GPU

Using vllm serve with Qwen/Qwen2.5-1.5B-Instruct with chunking prefill enabled. Max batch tokens=512

Server took 180.01129364967346 to load

100 prompts generated to testload the KV cache and fired at a random start time between 0-10 seconds

##Results:

Total Latency: 26.571080207824707

Total Tokens Generated: 25726

TTFT P90:9.127

TTFT P99:9.977

TPOT P90:0.034

TPOT P99:0.040

Throughput: 968.195
