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

```
--env.CM_MLPERF_CUSTOM_MODEL_PATH=$llama2_7_b_file_path \
--env.CM_ML_MODEL_FULL_NAME=$custom_model_name \
--env.CM_GIT_CHECKOUT_FOLDER=Llama-2-7b-chat-hf \
--env.CM_MODEL_ZOO_ENV_KEY=LLAMA2
```