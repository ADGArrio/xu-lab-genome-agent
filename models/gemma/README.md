# Gemma 3 4B — BioExpert Fine-tune

- **Base model:** google/gemma-3-4b-it (via unsloth/gemma-3-4b-it-bnb-4bit)
- **Training:** 1,000 steps, LoRA rank 16, ~25k examples
- **Dataset:** PubMedQA + MMLU-Bio + BioASQ + 11,940 synthetic Q&A from 9 biology PDFs
- **Train loss:** 1.07  |  **Eval loss:** 0.96
- **Quantization:** Q4_K_M (2.3 GB)

## Files
- `bioexpert-gemma.Q4_K_M.gguf` — model weights
- `Modelfile` — Ollama config (temperature 0.3, ctx 8192)

## Usage
```bash
ollama create bioexpert-gemma -f models/gemma/Modelfile
ollama run bioexpert-gemma
```
