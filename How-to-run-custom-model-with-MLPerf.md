Here is the cleaned-up and reorganized version of the content for clarity and better readability:

---

### **Get Dataset (Preprocessed)**

You can use **Rclone** to download the preprocessed dataset from a Cloudflare R2 bucket.

#### **Installation**
1. **Windows**: Download the Rclone executable [[here](https://rclone.org/downloads/)](https://rclone.org/downloads/).  
2. **Linux/macOS/BSD**: Run the following command:
   ```bash
   sudo -v ; curl https://rclone.org/install.sh | sudo bash
   ```

#### **Configuration**
Once Rclone is installed, configure it with the following command:
```bash
rclone config create mlc-inference s3 provider=Cloudflare \
access_key_id=f65ba5eef400db161ea49967de89f47b \
secret_access_key=fbea333914c292b854f14d3fe232bad6c5407bf0ab1bebf78833c2b359bdfd2b \
endpoint=https://c2686074cb2caf5cbaf6d134bdba8b47.r2.cloudflarestorage.com
```

#### **Download Dataset**
Navigate to your desired download directory and run:
```bash
rclone copy mlc-inference:mlcommons-inference-wg-public/open_orca ./open_orca -P
```

---

### **Model Inference Scripts**

#### **CPU Inference Script**
```bash
#!/bin/bash
onnx_file_path=XX
custom_model_name=YY
precision=int8

cmd="cm run script --tags=run,mlperf,inference,run-mlperf,_find-performance \
   --adr.python.version_min=3.8 \
   --adr.compiler.tags=gcc \
   --implementation=reference \
   --model=bert-99 \
   --precision=$precision \
   --backend=deepsparse \
   --device=cpu \
   --scenario=Offline \
   --test_query_count=15000 \
   --adr.mlperf-inference-implementation.max_batchsize=384 \
   --results_dir=$HOME/results_dir \
   --env.CM_MLPERF_CUSTOM_MODEL_PATH=$onnx_file_path \
   --env.CM_ML_MODEL_FULL_NAME=$custom_model_name \
   --quiet"
echo ${cmd}
eval ${cmd}
```

#### **Custom LLaMA-2 Model (CPU)**
```bash
export llama2_7_b_file_path=/mnt/UserData/Arun/Llama-2-7b-chat-hf 
export custom_model_name=llama2-7b
export precision=bfloat32

cm run experiment --tags=repro,run-mlperf,inference -- \
 cm docker script --tags=run-mlperf,inference,_all-scenarios,_r4.1,_submission,_short \
   --division=open \
   --category=datacenter \
   --device=cpu \
   --model=llama2-7b-99 \
   --precision=$precision \
   --implementation=mlcommons-python \
   --backend=pytorch \
   --execution_mode=test \
   --submitter=ArunT \
   --results_dir={{CM_EXPERIMENT_PATH3}} \
   --submission_dir={{CM_EXPERIMENT_PATH3}} \
   --power=no \
   --adr.python.version_min=3.8 \
   --compliance=no \
   --hw_name="AMD Genoa" \
   --quiet \
   --repro \
   --time \
   --env.CM_MLPERF_CUSTOM_MODEL_PATH=$llama2_7_b_file_path \
   --env.CM_ML_MODEL_FULL_NAME=$custom_model_name
```

#### **LLaMA-2 Model (GPU - LLaMA-2-70B)**
```bash
cm run experiment --tags=repro,run-mlperf,inference -- \
 cm run script --tags=run-mlperf,inference,_all-scenarios,_r4.1,_submission,_short \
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
   --docker_cache=no
```

#### **LLaMA-2 Model (GPU - LLaMA-2-7B)**
```bash
cm run experiment --tags=repro,run-mlperf,inference -- \
 cm run script --tags=run-mlperf,inference,_all-scenarios,_r4.1,_submission,_short \
   --division=open \
   --category=datacenter \
   --device=cuda \
   --model=llama2-7b-99 \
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
   --env.CM_MLPERF_CUSTOM_MODEL_PATH=$llama2_7_b_file_path \
   --env.CM_ML_MODEL_FULL_NAME=$custom_model_name
```

#### **AMD-Specific Testing**
```bash
export llama2_7_b_file_path=/mnt/UserData/Arun/Llama-2-7b-chat-hf 
export custom_model_name=llama2-7b

cm run script --tags=run-mlperf,inference,_find-performance,_short,_r4.1-dev,_meta-llama/Llama-2-7b-chat-hf \
   --model=llama2-7b-99 \
   --implementation=reference \
   --framework=pytorch \
   --category=datacenter \
   --scenario=Offline \
   --execution_mode=test \
   --device=cpu \
   --docker --quiet \
   --test_query_count=10 \
   --env.CM_MLPERF_CUSTOM_MODEL_PATH=$llama2_7_b_file_path \
   --env.CM_ML_MODEL_FULL_NAME=$custom_model_name \
   --env.CM_GIT_CHECKOUT_FOLDER=Llama-2-7b-chat-hf \
   --env.CM_MODEL_ZOO_ENV_KEY=LLAMA2
```

---

Let me know if you'd like additional formatting or details!