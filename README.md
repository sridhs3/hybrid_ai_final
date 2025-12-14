# Ontology + “Pure” KG Embeddings (Class Project)

This repo contains the **final experiment notebook** and a small **interactive demo** used in the class project.

## Contents

- **`Benchmarking.ipynb`**  
  End-to-end notebook that runs the TransE baseline, inference-time ontology filtering (ONTOFILTER), and (optional) JOIE-style joint training, then produces the result tables/plots.

- **`Joint Ontology with KG Embeddings Demo.html`**  
  A lightweight interactive visualization (runs in the browser) showing a toy TransE setup with toggles for **Ontology Filter** and **JOIE (Joint)** to build intuition about how constraints/training change rankings. :contentReference[oaicite:0]{index=0}

## Quick start

### Run the notebook
1. Open `Benchmarking.ipynb`
2. Run cells top-to-bottom (it will download any required dataset assets if the notebook is configured that way).

### Run the demo
- Just open `Joint Ontology with KG Embeddings Demo.html` in a web browser (no server needed). :contentReference[oaicite:1]{index=1}
