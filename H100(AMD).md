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