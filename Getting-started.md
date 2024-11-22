# Environment Setup and Execution Guide

This document provides step-by-step instructions to set up the environment and run benchmarks using MLPerf Collective Mind.

---

## **Environment Setup**

Run the following commands to configure your environment:

```sh
# Start a new screen session
screen

# Set the HOME variable to the current directory
export HOME=$PWD
echo $HOME

# Create a Python virtual environment
python3 -m venv env

# Activate the virtual environment
source env/bin/activate

# Install cmind
pip install cmind

# Initialize cmind
cm init

# Grant execution permissions to run.sh
chmod +x run.sh
```

---

## **Run Benchmark**

Below is the content of the `run.sh` script to execute the benchmarking process:

```sh
# Run LLama2-70B GPU Benchmark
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

To execute the script, run:

```sh
bash run.sh
```

---

## **Hugging Face Login**

Follow these steps for authentication:

1. You will be prompted to provide your **Hugging Face username** and **password** twice.
2. Use your **HF Access Token** in place of the password for authentication, **not your HF password**.

Example login prompt:  
![HF Login Step 1](https://github.com/KrArunT/CM-Docs/blob/main/image.png)

After successful login:  
![HF Login Step 2](https://github.com/KrArunT/CM-Docs/blob/main/image2.png)

---

## **Screen Management**

For long-running processes, use **screen** to manage sessions:

- **Detach from a screen session:**  
  Press `Ctrl+A` followed by `D`.

- **Reattach to a screen session:**  
  Run the following command:  
  ```sh
  screen -r <screenid>
  ```

Example:  
```sh
screen -r 1822397.pts-19.smc3598gpu-os
```

Use these commands to manage your benchmarking workflows effectively.