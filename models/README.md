# models/

Fine-tuned GGUF models for the BioExpert ensemble.
Each subfolder contains the model weights + Modelfile for Ollama.

| Folder  | Base Model           | Size   | Status        |
|---------|----------------------|--------|---------------|
| gemma/  | Gemma 3 4B           | 2.3 GB | ✅ Ready       |
| llama/  | Llama 3.1 8B         | ~4 GB  | ⏳ Training    |
| qwen/   | Qwen 2.5 7B          | ~4 GB  | ⏳ Training    |

## Register with Ollama
```bash
ollama create bioexpert-gemma  -f models/gemma/Modelfile
ollama create bioexpert-llama  -f models/llama/Modelfile
ollama create bioexpert-qwen   -f models/qwen/Modelfile
```
