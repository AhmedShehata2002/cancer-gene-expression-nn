# Cancer Gene Expression Classification

Multi-class neural network classifier that identifies cancer type from RNA-Seq gene expression profiles across 5 tumour types: BRCA, KIRC, COAD, LUAD, PRAD.

## Tech Stack
- Python
- TensorFlow / Keras
- scikit-learn
- Pandas, Matplotlib

## What it demonstrates
Deep learning applied to high-dimensional biological data — neural network classification with dropout regularisation, evaluated via confusion matrix and per-class accuracy.

## How to run
```bash
cd notebook
jupyter notebook "Neural networks Cancer gene expression.ipynb"
```
The dataset is included as `cancer_gene_expression.zip` — extract before running.
