## Get Dataset (Preprocessed)
You can use Rclone to download the preprocessed dataset from a Cloudflare R2 bucket.
To run Rclone on Windows, you can download the executable here. To install Rclone on Linux/macOS/BSD systems, run:

sudo -v ; curl https://rclone.org/install.sh | sudo bash
Once Rclone is installed, run the following command to authenticate with the bucket:

rclone config create mlc-inference s3 provider=Cloudflare access_key_id=f65ba5eef400db161ea49967de89f47b secret_access_key=fbea333914c292b854f14d3fe232bad6c5407bf0ab1bebf78833c2b359bdfd2b endpoint=https://c2686074cb2caf5cbaf6d134bdba8b47.r2.cloudflarestorage.com
You can then navigate in the terminal to your desired download directory and run the following command to download the dataset:

rclone copy mlc-inference:mlcommons-inference-wg-public/open_orca ./open_orca -P

#CPU
# #!/bin/bash
# onnx_file_path=XX
# custom_model_name=YY
# precision=int8

# cmd="cm run script --tags=run,mlperf,inference,run-mlperf,_find-performance  \
#    --adr.python.version_min=3.8 \
#    --adr.compiler.tags=gcc \
#    --implementation=reference \
#    --model=bert-99 \
#    --precision=$precision \
#    --backend=deepsparse \
#    --device=cpu \
#    --scenario=Offline \
#    --test_query_count=15000 \
#    --adr.mlperf-inference-implementation.max_batchsize=384 \
#    --results_dir=$HOME/results_dir \
#    --env.CM_MLPERF_CUSTOM_MODEL_PATH=$onnx_file_path \
#    --env.CM_ML_MODEL_FULL_NAME=$custom_model_name \
#    --quiet"
#   echo ${cmd}
#   eval ${cmd}

#  cmd="cm run script --tags=run,mlperf,inference,run-mlperf,_submission  \
#    --adr.python.version_min=3.8 \
#    --adr.compiler.tags=gcc \
#    --implementation=reference \
#    --model=bert-99 \
#    --precision=$precision \
#    --backend=deepsparse \
#    --device=cpu \
#    --scenario=Offline \
#    --mode=performance \
#    --execution_mode=valid \
#    --adr.mlperf-inference-implementation.max_batchsize=384 \
#    --power=yes --adr.mlperf-power-client.power_server=192.168.0.15
#    --results_dir=$HOME/results_dir \
#    --env.CM_MLPERF_CUSTOM_MODEL_PATH=$onnx_file_path \
#    --env.CM_ML_MODEL_FULL_NAME=$custom_model_name \
#    --quiet"
#   echo ${cmd}
#   eval ${cmd}


export llama2_7_b_file_path=/mnt/UserData/Arun/Llama-2-7b-chat-hf 
export custom_model_name=llama2-7b
export precision=bfloat32
cm run experiment --tags=repro,run-mlperf,inference -- \
 cm docker script --tags=run-mlperf,inference,_all-scenarios,_r4.1,_submission,_short  \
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
   --repro_extra.run-mlperf-inference-app.bench_uid=39877bb63fb54725 \
   --repro_extra.run-mlperf-inference-app.compute_uid=cdfd424c32734e38 \
   --env.CM_MLPERF_CUSTOM_MODEL_PATH=$llama2_7_b_file_path \
   --env.CM_ML_MODEL_FULL_NAME=$custom_model_name 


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
   --repro_extra.run-mlperf-inference-app.compute_uid=fe379ecd1e054a00


#llama2-7b-GPU
cm run experiment --tags=repro,run-mlperf,inference -- \
 cm run script --tags=run-mlperf,inference,_all-scenarios,_r4.1,_submission,_short  \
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
   --repro_extra.run-mlperf-inference-app.bench_uid=39877bb63fb54725 \
   --repro_extra.run-mlperf-inference-app.compute_uid=fe379ecd1e054a00 \
   --env.CM_MLPERF_CUSTOM_MODEL_PATH=$llama2_7_b_file_path \
   --env.CM_ML_MODEL_FULL_NAME=$custom_model_name 

#AMD docs
export llama2_7_b_file_path=/mnt/UserData/Arun/Llama-2-7b-chat-hf 
export custom_model_name=llama2-7b
# precision=bfloat32
cm run script --tags=run-mlperf,inference,_find-performance,_short,_r4.1-dev,_meta-llama/Llama-2-7b-chat-hf \
   --model=llama2-7b-99 \
   --implementation=reference \
   --framework=pytorch \
   --category=datacenter \
   --scenario=Offline \
   --execution_mode=test \
   --device=cpu  \
   --docker --quiet \
   --test_query_count=10 \
   --env.CM_MLPERF_CUSTOM_MODEL_PATH=$llama2_7_b_file_path \
   --env.CM_ML_MODEL_FULL_NAME=$custom_model_name  \
   --env.CM_GIT_CHECKOUT_FOLDER=Llama-2-7b-chat-hf \
   --env.CM_MODEL_ZOO_ENV_KEY=LLAMA2 \

   




`
--env.LLAMA2_CHECKPOINT_PATH=/mnt/Scratch_space/Llama-2-7b-chat-hf
`