## Environment setup: 

``` sh
screen
export HOME=$PWD
echo $HOME
python3 -m venv env
source env/bin/activate
pip install cmind
cm init
chmod +x run.sh

## run.sh:

```sh
#llama2-70b-GPU
cm run experiment --tags=repro,run-mlperf,inference -- \
 cm run script --tags=run-mlperf,inference,_all-scenarios,_r4.1,_submission,_short  \
   --division=open \
   --category=datacenter \
   --device=cuda \
   --model=llama2-70b-99 \
   --precision=float32 \
   --implementation=nvidia \
   --backend=tensorrt \
   --execution_mode=test \
   --submitter=ArunT \
   --results_dir={{CM_EXPERIMENT_PATH3}} \
   --submission_dir={{CM_EXPERIMENT_PATH3}} \
   --power=no \
   --adr.python.version_min=3.8 \
   --compliance=no \
   --hw_name="AMD H100" \
   --quiet \
   --repro \
   --time \
   --docker \
   --docker_cache=no \
   --repro_extra.run-mlperf-inference-app.bench_uid=39877bb63fb54725 \
   --repro_extra.run-mlperf-inference-app.compute_uid=fe379ecd1e054a00 \
   --test_query_count=1 \
   --rerun

```
## HF Login
(![](https://github.com/KrArunT/CM-Docs/blob/main/image.png))

Provide your HF Username and password twice. 

#### Note: 
Inplace of Password use **HF_Access_Token** to login not your **HF password**.

(![](https://github.com/KrArunT/CM-Docs/blob/main/image2.png))

* [detached from 1822397.pts-19.smc3598gpu-os]

Screen (Detach/Attach) commands:
* Press Ctrl+A and then D (**Detach**)
* ```screen -r <screenid> ``` (**Attach**)
* Example: 
```screen -r 1822397.pts-19.smc3598gpu-os ```

