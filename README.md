# BioExpert Pipeline

A multi-expert ensemble agent for RNA/DNA sequence design and analysis in wet-lab research.

## Architecture

Three fine-tuned domain experts run locally via Ollama, coordinated by an ensemble orchestrator:

```
User query
    │
    ▼
Orchestrator  ──── routes by domain ────▶  Sequence Agent  (Gemma 3 4B)
                                      ├──▶  Genomics Agent  (Llama 3.1 8B)
                                      └──▶  Structure Agent (Qwen 2.5 7B)
                                                │
                                           Ensemble vote / consensus
                                                │
                                            Final answer
```

## Domains

| Domain            | Capabilities                                               |
|-------------------|------------------------------------------------------------|
| Sequence Design   | RNA/DNA inverse folding, codon optimisation, aptamer design|
| Genomics          | Variant calling, gene annotation, VCF interpretation       |
| Structural Biology| Folding prediction, docking, PDB analysis                  |

## Project Layout

```
bioexpert-pipeline/
├── models/        ← Fine-tuned GGUF weights (Gemma ✅, Llama ⏳, Qwen ⏳)
├── agents/        ← Expert agent code (sequence, genomics, structure, ensemble)
├── tools/         ← External biology tool wrappers (RhoFold, GATK, AlphaFold...)
├── benchmarks/    ← Evaluation datasets, prompts, and results
├── data/          ← Training and eval datasets
├── notebooks/     ← Jupyter notebooks for analysis
├── configs/       ← YAML configs for models, pipeline, tools
└── docs/          ← Architecture and API documentation
```

## Status

- [x] Fine-tuned Gemma 3 4B (`models/gemma/`) — registered as `bioexpert-gemma` in Ollama
- [ ] Fine-tuned Llama 3.1 8B (`models/llama/`) — training on EC2
- [ ] Fine-tuned Qwen 2.5 7B (`models/qwen/`) — queued on EC2
- [ ] Agent code (`agents/`)
- [ ] Tool integrations (`tools/`)
- [ ] Benchmarks (`benchmarks/`)

## Quick Start (once all models are ready)

```bash
# Register all models with Ollama
ollama create bioexpert-gemma -f models/gemma/Modelfile
ollama create bioexpert-llama -f models/llama/Modelfile
ollama create bioexpert-qwen  -f models/qwen/Modelfile

# Run the pipeline
python agents/ensemble/run.py --query "Design a 25-nt RNA aptamer that binds ATP"
```
