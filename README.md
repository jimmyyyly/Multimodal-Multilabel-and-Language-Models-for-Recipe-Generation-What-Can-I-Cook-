# What Can I Cook? Multimodal, Multilabel, and Language Models for Recipe Generation

Ryan Le, Jimmy Ly, Darien Trang

A two-stage system: a multi-label image model detects the ingredients in a fridge or pantry photo, then a fine-tuned language model generates recipes that use those ingredients.

## Pipeline

1. **Ingredient recognition** — trained on VegFru. Compares ResNet-50, a fine-tuned ViT (DINOv3), and zero-shot SigLIP 2.
2. **Recipe generation** — fine-tuned on RecipeNLG. Compares a retrieval baseline, GPT-2, and Flan-T5.
3. **Evaluation** — on ~200 hand-labeled fridge and pantry photos. F1 and set IoU for ingredients; ingredient coverage and hallucination rate for recipes; BLEU/ROUGE on held-out RecipeNLG recipes.

## Repo layout

```
notebooks/   Colab notebooks (one per person/task to avoid merge conflicts)
src/         Shared Python code: data loading, models, metrics
configs/     Hyperparameters
.mcp.json    Lets Claude Code on your laptop control an open Colab notebook
SETUP.md     Step-by-step setup for Colab, GitHub, and Claude Code
```

Datasets and model checkpoints are stored in the shared Google Drive folder, not in this repo.

## Getting started

See [SETUP.md](SETUP.md).
