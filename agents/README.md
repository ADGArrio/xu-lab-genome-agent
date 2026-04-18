# agents/

Expert agents for the BioExpert ensemble pipeline.
Each agent wraps one fine-tuned model and specialises in a domain.

| Agent     | Model          | Domain                                      |
|-----------|----------------|---------------------------------------------|
| sequence/ | Gemma 3 4B     | RNA/DNA design, inverse folding, codon opt  |
| genomics/ | Llama 3.1 8B   | Variant calling, gene annotation, VCF       |
| structure/| Qwen 2.5 7B    | Folding prediction, docking, PDB analysis   |
| ensemble/ | All three      | Routing, voting, consensus generation       |
