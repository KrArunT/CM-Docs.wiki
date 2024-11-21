# MLPerf Benchmark commands on NVIDIA GPU

## Concepts:
https://github.com/mlcommons/ck/blob/master/docs/tutorials/concept.md

## Steps: 

``` sh
screen
export HOME=$PWD
echo $HOME
python3 -m venv env
source env/bin/activate
pip install cmind
cm init
chmod +x run.sh

```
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

![alt text](image.png)

Provide your HF Username and password twice. 

#### Note: 
Inplace of Password use **HF_Access_Token** to login not your **HF password**.

![alt text](image-1.png)

* [detached from 1822397.pts-19.smc3598gpu-os]

Screen (Detach/Attach) commands:
* Press Ctrl+A and then D (**Detach**)
* ```screen -r <screenid> ``` (**Attach**)
* Example: 
```screen -r 1822397.pts-19.smc3598gpu-os ```

## CPU Genoa RUN LLama2-70b-99 logs:

### Run.sh (CPU)
```sh
cm run script --tags=run-mlperf,inference,_r4.1-dev,_performance-only,_short  \
   --division=open \
   --category=datacenter \
   --device=cpu \
   --model=llama2-70b-99 \
   --precision=float32 \
   --implementation=mlcommons-python \
   --backend=pytorch \
   --scenario=Offline \
   --execution_mode=test \
   --power=no \
   --adr.python.version_min=3.8 \
   --clean \
   --compliance=no \
   --quiet \
   --time \
   --test_query_count=10 \
   --rerun

```
```
INFO:root:* cm run script "run-mlperf inference _r4.1-dev _performance-only _short"
INFO:root:  * cm run script "detect os"
INFO:root:         ! cd /mnt/UserData/Arun/backup
INFO:root:         ! call /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os/run.sh from tmp-run.sh
INFO:root:         ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os/cus                                 tomize.py
INFO:root:    - running time of script "detect-os,detect,os,info": 0.04 sec.
INFO:root:  * cm run script "detect cpu"
INFO:root:    * cm run script "detect os"
INFO:root:           ! cd /mnt/UserData/Arun/backup
INFO:root:           ! call /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os/run.sh from tmp-run.                                 sh
INFO:root:           ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os/c                                 ustomize.py
INFO:root:      - running time of script "detect-os,detect,os,info": 0.04 sec.
INFO:root:         ! cd /mnt/UserData/Arun/backup
INFO:root:         ! call /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-cpu/run.sh from tmp-run.s                                 h
INFO:root:         ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-cpu/cu                                 stomize.py
INFO:root:    - running time of script "detect,cpu,detect-cpu,info": 0.46 sec.
INFO:root:  * cm run script "get python3"
INFO:root:       ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/804f2c011a5b41ca/cm-cached-state.json
INFO:root:    - running time of script "get,python,python3,get-python,get-python3": 0.01 sec.
INFO:root:Path to Python: /mnt/UserData/Arun/backup/cm/bin/python3
INFO:root:Python version: 3.10.12
INFO:root:  * cm run script "get mlcommons inference src"
INFO:root:       ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/72913320a0744727/cm-cached-state.json
INFO:root:    - running time of script "get,src,source,inference,inference-src,inference-source,mlperf,mlcommons": 0.00                                  sec.
INFO:root:  * cm run script "get sut description"
INFO:root:    * cm run script "detect os"
INFO:root:           ! cd /mnt/UserData/Arun/backup
INFO:root:           ! call /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os/run.sh from tmp-run.                                 sh
INFO:root:           ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os/c                                 ustomize.py
INFO:root:      - running time of script "detect-os,detect,os,info": 0.04 sec.
INFO:root:    * cm run script "detect cpu"
INFO:root:      * cm run script "detect os"
INFO:root:             ! cd /mnt/UserData/Arun/backup
INFO:root:             ! call /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os/run.sh from tmp-ru                                 n.sh
INFO:root:             ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os                                 /customize.py
INFO:root:        - running time of script "detect-os,detect,os,info": 0.04 sec.
INFO:root:           ! cd /mnt/UserData/Arun/backup
INFO:root:           ! call /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-cpu/run.sh from tmp-run                                 .sh
INFO:root:           ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-cpu/                                 customize.py
INFO:root:      - running time of script "detect,cpu,detect-cpu,info": 0.44 sec.
INFO:root:    * cm run script "get python3"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/804f2c011a5b41ca/cm-cached-state.json
INFO:root:      - running time of script "get,python,python3,get-python,get-python3": 0.01 sec.
INFO:root:Path to Python: /mnt/UserData/Arun/backup/cm/bin/python3
INFO:root:Python version: 3.10.12
INFO:root:    * cm run script "get compiler"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/80883401e6f34a37/cm-cached-state.json
INFO:root:      - running time of script "get,llvm,compiler,c-compiler,cpp-compiler,get-llvm": 0.01 sec.
INFO:root:    * cm run script "get generic-python-lib _package.dmiparser"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/cda530aa9ba04dee/cm-cached-state.json
INFO:root:      - running time of script "get,install,generic,generic-python-lib": 0.01 sec.
INFO:root:    * cm run script "get cache dir _name.mlperf-inference-sut-descriptions"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/3619418677714940/cm-cached-state.json
INFO:root:      - running time of script "get,cache,dir,directory": 0.01 sec.
Generating SUT description file for amd-pytorch
INFO:root:         ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/get-mlperf-in                                 ference-sut-description/customize.py
INFO:root:    - running time of script "get,mlperf,sut,description,system-under-test,system-description": 0.54 sec.
INFO:root:  * cm run script "get mlperf inference results dir _version.r4_1-dev"
INFO:root:       ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/39032027819b4125/cm-cached-state.json
INFO:root:    - running time of script "get,mlperf,inference,local,results,dir,directory": 0.01 sec.
INFO:root:  * cm run script "install pip-package for-cmind-python _package.tabulate"
INFO:root:       ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/ae3bcae469d7407a/cm-cached-state.json
INFO:root:    - running time of script "install,pip,package,pip-package,for-cmind-python,for.cmind-python": 0.01 sec.
INFO:root:  * cm run script "get mlperf inference utils"
INFO:root:    * cm run script "get mlperf inference src"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/72913320a0744727/cm-cached-state.json
INFO:root:      - running time of script "get,src,source,inference,inference-src,inference-source,mlperf,mlcommons": 0.                                 01 sec.
INFO:root:         ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/get-mlperf-in                                 ference-utils/customize.py
INFO:root:    - running time of script "get,mlperf,inference,util,utils,functions": 0.03 sec.
Using MLCommons Inference source from /mnt/UserData/Arun/backup/CM/repos/local/cache/359eb3944da7489c/inference
=========================================================
Cleaning results in /mnt/UserData/Arun/backup/CM/repos/local/cache/39032027819b4125/test_results
=========================================================

Running loadgen scenario: Offline and mode: performance
INFO:root:* cm run script "app mlperf inference generic _mlcommons-python _llama2-70b-99 _pytorch _cpu _test _r4.1-dev_                                 default _float32 _offline"
INFO:root:  * cm run script "detect os"
INFO:root:         ! cd /mnt/UserData/Arun/backup
INFO:root:         ! call /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os/run.sh from tmp-run.sh
INFO:root:         ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os/cus                                 tomize.py
INFO:root:  * cm run script "get sys-utils-cm"
INFO:root:    * cm run script "detect os"
INFO:root:           ! cd /mnt/UserData/Arun/backup/CM/repos/local/cache/eacb376fc1f84f63
INFO:root:           ! call /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os/run.sh from tmp-run.                                 sh
INFO:root:           ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os/c                                 ustomize.py
INFO:root:  * cm run script "get python"
INFO:root:       ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/804f2c011a5b41ca/cm-cached-state.json
INFO:root:Path to Python: /mnt/UserData/Arun/backup/cm/bin/python3
INFO:root:Python version: 3.10.12
INFO:root:  * cm run script "get mlcommons inference src"
INFO:root:       ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/72913320a0744727/cm-cached-state.json
INFO:root:  * cm run script "get mlperf inference utils"
INFO:root:    * cm run script "get mlperf inference src"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/72913320a0744727/cm-cached-state.json
INFO:root:         ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/get-mlperf-in                                 ference-utils/customize.py
INFO:root:  * cm run script "app mlperf reference inference _cpu _llama2-70b-99 _offline _pytorch _fp32"
INFO:root:    * cm run script "detect os"
INFO:root:           ! cd /mnt/UserData/Arun/backup/CM/repos/local/cache/eacb376fc1f84f63
INFO:root:           ! call /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os/run.sh from tmp-run.                                 sh
INFO:root:           ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os/c                                 ustomize.py
INFO:root:    * cm run script "detect cpu"
INFO:root:      * cm run script "detect os"
INFO:root:             ! cd /mnt/UserData/Arun/backup/CM/repos/local/cache/eacb376fc1f84f63
INFO:root:             ! call /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os/run.sh from tmp-ru                                 n.sh
INFO:root:             ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os                                 /customize.py
INFO:root:           ! cd /mnt/UserData/Arun/backup/CM/repos/local/cache/eacb376fc1f84f63
INFO:root:           ! call /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-cpu/run.sh from tmp-run                                 .sh
INFO:root:           ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-cpu/                                 customize.py
INFO:root:    * cm run script "get sys-utils-cm"
INFO:root:      * cm run script "detect os"
INFO:root:             ! cd /mnt/UserData/Arun/backup/CM/repos/local/cache/eacb376fc1f84f63
INFO:root:             ! call /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os/run.sh from tmp-ru                                 n.sh
INFO:root:             ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os                                 /customize.py
INFO:root:    * cm run script "get python"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/804f2c011a5b41ca/cm-cached-state.json
INFO:root:Path to Python: /mnt/UserData/Arun/backup/cm/bin/python3
INFO:root:Python version: 3.10.12
INFO:root:    * cm run script "get generic-python-lib _torch"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/7a366c5b3daa4792/cm-cached-state.json
INFO:root:    * cm run script "get generic-python-lib _torchvision"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/ae8cbfe935354a63/cm-cached-state.json
INFO:root:    * cm run script "get ml-model llama2 raw _pytorch _fp32"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/f9b2c18f402e4680/cm-cached-state.json
INFO:root:LLAMA2 checkpoint path: /mnt/UserData/Arun/backup/CM/repos/local/cache/a9689917c0134f45/repo
INFO:root:    * cm run script "get preprocessed dataset openorca _validation _mlcommons"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/82c6bf29018a4f26/cm-cached-state.json
INFO:root:    * cm run script "generate user-conf mlperf inference"
INFO:root:      * cm run script "detect os"
INFO:root:             ! cd /mnt/UserData/Arun/backup/CM/repos/local/cache/eacb376fc1f84f63
INFO:root:             ! call /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os/run.sh from tmp-ru                                 n.sh
INFO:root:             ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os                                 /customize.py
INFO:root:      * cm run script "detect cpu"
INFO:root:        * cm run script "detect os"
INFO:root:               ! cd /mnt/UserData/Arun/backup/CM/repos/local/cache/eacb376fc1f84f63
INFO:root:               ! call /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os/run.sh from tmp-                                 run.sh
INFO:root:               ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-                                 os/customize.py
INFO:root:             ! cd /mnt/UserData/Arun/backup/CM/repos/local/cache/eacb376fc1f84f63
INFO:root:             ! call /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-cpu/run.sh from tmp-r                                 un.sh
INFO:root:             ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-cp                                 u/customize.py
INFO:root:      * cm run script "get python"
INFO:root:           ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/804f2c011a5b41ca/cm-cached-state.json
INFO:root:Path to Python: /mnt/UserData/Arun/backup/cm/bin/python3
INFO:root:Python version: 3.10.12
INFO:root:      * cm run script "get mlcommons inference src"
INFO:root:           ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/72913320a0744727/cm-cached-state.json
INFO:root:      * cm run script "get sut configs"
INFO:root:        * cm run script "get cache dir _name.mlperf-inference-sut-configs"
INFO:root:             ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/030e0582c3604afe/cm-cached-state.json
INFO:root:             ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/get-mlper                                 f-inference-sut-configs/customize.py
Using MLCommons Inference source from '/mnt/UserData/Arun/backup/CM/repos/local/cache/359eb3944da7489c/inference'
Original configuration value 0.1 target_qps
Adjusted configuration value 0.101 target_qps
Output Dir: '/mnt/UserData/Arun/backup/CM/repos/local/cache/39032027819b4125/test_results/amd-reference-cpu-pytorch-v2.                                 5.1-default_config/llama2-70b-99/offline/performance/run_1'
llama2-70b.Offline.target_qps = 0.01
llama2-70b.Offline.max_query_count = 10
llama2-70b.Offline.min_query_count = 10
llama2-70b.Offline.min_duration = 0
llama2-70b.Offline.sample_concatenate_permutation = 0

INFO:root:    * cm run script "get loadgen"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/bbc4b09362ce41aa/cm-cached-state.json
INFO:root:Path to the tool: /mnt/UserData/Arun/backup/CM/repos/local/cache/bbc4b09362ce41aa/install
INFO:root:    * cm run script "get mlcommons inference src"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/72913320a0744727/cm-cached-state.json
INFO:root:    * cm run script "get mlcommons inference src"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/72913320a0744727/cm-cached-state.json
INFO:root:    * cm run script "get generic-python-lib _package.psutil"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/b7296784a3164e69/cm-cached-state.json
INFO:root:    * cm run script "get generic-python-lib _package.transformers"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/dd2d17b629af4151/cm-cached-state.json
INFO:root:    * cm run script "get generic-python-lib _package.datasets"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/c9d70a3ac58c47b3/cm-cached-state.json
INFO:root:    * cm run script "get generic-python-lib _package.sentencepiece"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/a5550d8a10bf4554/cm-cached-state.json
INFO:root:    * cm run script "get generic-python-lib _package.protobuf"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/19d96ac175974095/cm-cached-state.json
INFO:root:    * cm run script "get generic-python-lib _package.accelerate"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/6ab6c77d599e451e/cm-cached-state.json
INFO:root:    * cm run script "get generic-python-lib _package.absl-py"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/d25d6f27a71a4b09/cm-cached-state.json
INFO:root:    * cm run script "get generic-python-lib _package.evaluate"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/528d83bb560d4a69/cm-cached-state.json
INFO:root:    * cm run script "get generic-python-lib _package.nltk"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/c5f3f43eda8f49f9/cm-cached-state.json
INFO:root:    * cm run script "get generic-python-lib _package.numpy"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/ee295734438f4437/cm-cached-state.json
INFO:root:    * cm run script "get generic-python-lib _package.rouge-score"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/864737c35d0749f8/cm-cached-state.json
INFO:root:    * cm run script "get generic-python-lib _package.more-itertools"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/4b76237b1d154d77/cm-cached-state.json
INFO:root:    * cm run script "get generic-python-lib _package.compressed_tensors"
INFO:root:         ! load /mnt/UserData/Arun/backup/CM/repos/local/cache/4e0d4b0f2aab4dfc/cm-cached-state.json
Using MLCommons Inference source from '/mnt/UserData/Arun/backup/CM/repos/local/cache/359eb3944da7489c/inference'
INFO:root:         ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/app-mlperf-in                                 ference-mlcommons-python/customize.py
INFO:root:  * cm run script "benchmark-mlperf"
INFO:root:         ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/benchmark-pro                                 gram-mlperf/customize.py
INFO:root:  * cm run script "benchmark-program program"
INFO:root:    * cm run script "detect cpu"
INFO:root:      * cm run script "detect os"
INFO:root:             ! cd /mnt/UserData/Arun/backup/CM/repos/local/cache/eacb376fc1f84f63
INFO:root:             ! call /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os/run.sh from tmp-ru                                 n.sh
INFO:root:             ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-os                                 /customize.py
INFO:root:           ! cd /mnt/UserData/Arun/backup/CM/repos/local/cache/eacb376fc1f84f63
INFO:root:           ! call /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-cpu/run.sh from tmp-run                                 .sh
INFO:root:           ! call "postprocess" from /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/detect-cpu/                                 customize.py
***************************************************************************
CM script::benchmark-program/run.sh

Run Directory: /mnt/UserData/Arun/backup/CM/repos/local/cache/359eb3944da7489c/inference/language/llama2-70b

CMD: /mnt/UserData/Arun/backup/cm/bin/python3 main.py  --scenario Offline --dataset-path /mnt/UserData/Arun/backup/CM/r                                 epos/local/cache/205f2e88f63342c9/open_orca/open_orca_gpt4_tokenized_llama.sampled_24576.pkl.gz --device cpu   --user-c                                 onf '/mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/generate-mlperf-inference-user-conf/tmp/2a213bcd5f704                                 40885112418a1db56cb.conf' --output-log-dir /mnt/UserData/Arun/backup/CM/repos/local/cache/39032027819b4125/test_results                                 /amd-reference-cpu-pytorch-v2.5.1-default_config/llama2-70b-99/offline/performance/run_1 --dtype float32 --model-path /                                 mnt/UserData/Arun/backup/CM/repos/local/cache/a9689917c0134f45/repo 2>&1 ; echo \$? > exitstatus | tee '/mnt/UserData/A                                 run/backup/CM/repos/local/cache/39032027819b4125/test_results/amd-reference-cpu-pytorch-v2.5.1-default_config/llama2-70                                 b-99/offline/performance/run_1/console.out'

INFO:root:         ! cd /mnt/UserData/Arun/backup/CM/repos/local/cache/eacb376fc1f84f63
INFO:root:         ! call /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/benchmark-program/run-ubuntu.sh                                  from tmp-run.sh

/mnt/UserData/Arun/backup/cm/bin/python3 main.py  --scenario Offline --dataset-path /mnt/UserData/Arun/backup/CM/repos/                                 local/cache/205f2e88f63342c9/open_orca/open_orca_gpt4_tokenized_llama.sampled_24576.pkl.gz --device cpu   --user-conf '                                 /mnt/UserData/Arun/backup/CM/repos/mlcommons@cm4mlops/script/generate-mlperf-inference-user-conf/tmp/2a213bcd5f70440885                                 112418a1db56cb.conf' --output-log-dir /mnt/UserData/Arun/backup/CM/repos/local/cache/39032027819b4125/test_results/amd-                                 reference-cpu-pytorch-v2.5.1-default_config/llama2-70b-99/offline/performance/run_1 --dtype float32 --model-path /mnt/U                                 serData/Arun/backup/CM/repos/local/cache/a9689917c0134f45/repo 2>&1 ; echo $? > exitstatus | tee '/mnt/UserData/Arun/ba                                 ckup/CM/repos/local/cache/39032027819b4125/test_results/amd-reference-cpu-pytorch-v2.5.1-default_config/llama2-70b-99/o                                 ffline/performance/run_1/console.out'
INFO:datasets:PyTorch version 2.5.1+cpu available.
Loading dataset...
Finished loading dataset.
Loading checkpoint shards: 100%|███████████████████████████████████████████████████████| 15/15 [00:20<00:00,  1.38s/it]
Loaded model
Loaded tokenizer
INFO:Llama-70B-MAIN:Starting Benchmark run
IssueQuery started with 24576 samples
/mnt/UserData/Arun/backup/cm/lib/python3.10/site-packages/transformers/generation/configuration_utils.py:590: UserWarni                                 ng: `do_sample` is set to `False`. However, `temperature` is set to `0.6` -- this flag is only used in sample-based gen                                 eration modes. You should set `do_sample=True` or unset `temperature`.
  warnings.warn(
/mnt/UserData/Arun/backup/cm/lib/python3.10/site-packages/transformers/generation/configuration_utils.py:595: UserWarni                                 ng: `do_sample` is set to `False`. However, `top_p` is set to `0.9` -- this flag is only used in sample-based generatio                                 n modes. You should set `do_sample=True` or unset `top_p`.
  warnings.warn(
/mnt/UserData/Arun/backup/cm/lib/python3.10/site-packages/transformers/generation/configuration_utils.py:638: UserWarni                                 ng: `num_beams` is set to 1. However, `early_stopping` is set to `True` -- this flag is only used in beam-based generat                                 ion modes. You should set `num_beams>1` or unset `early_stopping`.
  warnings.warn(
IssueQuery done
model-path /mnt/UserData/Arun/backup/CM/repos/local/cache/a9689917c0134f45/repocall /mnt/UserData/Arun/backup/CM/repos/                                 mlcommons@cm4mlops/script/benchmark-program/run-ubuntu.sh Saving outputs to run_outputs/q3939.pkl
Samples run: 1
        BatchMaker time: 0.026113033294677734
        Inference time: 3880.7122614383698
        Postprocess time: 0.0004391670227050781
        ==== Total time: 3880.738813638687


```