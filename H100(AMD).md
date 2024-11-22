## LLAMA2-70B-99
* https://docs.mlcommons.org/inference/benchmarks/language/llama2-70b/#__tabbed_9_3

```sh
cm run script --tags=run-mlperf,inference,_find-performance,_full,_r4.1-dev \
   --model=llama2-70b-99 \
   --implementation=reference \
   --framework=pytorch \
   --category=datacenter \
   --scenario=Offline \
   --execution_mode=test \
   --device=cuda  \
   --docker --quiet \
   --test_query_count=50
```

```sh
cm run script --tags=run-mlperf,inference,_r4.1-dev,_all-scenarios \
   --model=llama2-70b-99 \
   --implementation=reference \
   --framework=pytorch \
   --category=datacenter \
   --server_target_qps=50 \
   --execution_mode=valid \
   --device=cuda \
   --quiet
```