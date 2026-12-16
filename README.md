# Cora Graph Exploration - GCN vs GraphSAGE vs MLP

Classified research papers into 7 topics using citation graph.

## Results

| Model | Test Accuracy |
| MLP | 52.3% |
| GraphSAGE | 75.9% |
| GCN | 79.7% ± 0.7% |

![Comparison](cora_comparison.png)

## Key Finding
Using only paper words gives 52.3% accuracy. Adding citation graph improves accuracy to 79.7%. This proves citation connections are important.

## Methodology
- Dataset: Cora (2708 nodes, 5429 edges)
- Validation-based model selection
- Early stopping (patience=20)
- 5 seeds experiment for GCN
- Seed control for reproducibility
