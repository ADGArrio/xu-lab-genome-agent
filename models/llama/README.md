# Llama 3.1 8B — BioExpert Fine-tune

- **Base model:** meta-llama/Meta-Llama-3.1-8B-Instruct
- **Status:** ⏳ Training on EC2 (g5.xlarge) — check logs/llama_train.log
- **Training:** 1,000 steps, LoRA rank 16, same dataset as Gemma

## Download from EC2 (once complete)
```bash
scp -i ~/Downloads/gemma4-key.pem \
  ubuntu@3.23.104.136:~/gemma4-bio/outputs/bioexpert-llama.Q4_K_M.gguf \
  models/llama/
scp -i ~/Downloads/gemma4-key.pem \
  ubuntu@3.23.104.136:~/gemma4-bio/outputs/Modelfile-llama \
  models/llama/Modelfile
```
