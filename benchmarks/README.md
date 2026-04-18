# benchmarks/

Evaluation of fine-tuned models vs base models.

| Folder   | Contents                                               |
|----------|--------------------------------------------------------|
| datasets/| Held-out eval sets (PubMedQA, BioASQ, custom bio Qs)  |
| prompts/ | Curated prompt sets per domain (sequence, genomics...) |
| results/ | JSON/CSV outputs from benchmark runs                   |

## Run benchmarks
```bash
python benchmarks/run_benchmark.py --model bioexpert-gemma --dataset benchmarks/datasets/bio_qa.jsonl
```
