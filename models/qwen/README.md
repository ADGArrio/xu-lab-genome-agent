# Qwen 2.5 7B — BioExpert Fine-tune

- **Base model:** Qwen/Qwen2.5-7B-Instruct
- **Status:** ⏳ Queued on EC2 — starts after Llama finishes
- **Training:** 1,000 steps, LoRA rank 16, same dataset as Gemma

## Download from EC2 (once complete)
```bash
scp -i ~/Downloads/gemma4-key.pem \
  ubuntu@3.23.104.136:~/gemma4-bio/outputs/bioexpert-qwen.Q4_K_M.gguf \
  models/qwen/
scp -i ~/Downloads/gemma4-key.pem \
  ubuntu@3.23.104.136:~/gemma4-bio/outputs/Modelfile-qwen \
  models/qwen/Modelfile
```
