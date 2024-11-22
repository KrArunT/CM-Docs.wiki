## Get Model
```
# export CHECKPOINT_PATH=${PWD}/Llama-2-7b-chat-hf
export CHECKPOINT_PATH=/mnt/UserData/Arun/Llama-2-7b-chat-hf
# /mnt/UserData/Arun
git lfs install
# git clone https://huggingface.co/meta-llama/Llama-2-7b-chat-hf ${CHECKPOINT_PATH}
git clone git@hf.co:meta-llama/Llama-2-7b-chat-hf ${CHECKPOINT_PATH}
```

https://github.com/mlcommons/ck/blob/master/docs/mlperf/inference/README.md
https://docs.mlcommons.org/cm4mlops/scripts/AI-ML-datasets/
https://docs.mlcommons.org/cm4mlops/scripts/AI-ML-datasets/get-preprocessed-dataset-openorca/

## Download Processed Data
https://docs.mlcommons.org/cm4mlops/scripts/AI-ML-datasets/get-preprocessed-dataset-openorca/
https://github.com/mlcommons/cm4mlops
https://github.com/mlcommons/cm4mlops/tree/main/script

Import environment variables:

--env.CM_MLPERF_CUSTOM_MODEL_PATH=models/Llama2-70b-chat-hf \
--env.CM_ML_MODEL_FULL_NAME=llama2-70b-99 \
--env.LLAMA2_CHECKPOINT_PATH=/mnt/Scratch_space/Llama-2-7b-chat-hf
--uid
--checkpoint

Cache Path:
CM/repos/local/cache

