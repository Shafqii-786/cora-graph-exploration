# Cora Graph Exploration - GCN vs GraphSAGE vs MLP

Classified research papers into 7 topics using citation graph.

## Results

| Model | Test Accuracy |
| --- | --- |
| MLP | 52.3% |
| GraphSAGE | 75.9% |
| GCN | 79.7% ± 0.7% |

![Comparison](cora_comparison.png)

## Key Finding

Using only paper words gives 52.3% accuracy. Adding citation graph improves accuracy to 79.7%. This proves citation connections are important.

GCN performs better than GraphSAGE on Cora because GCN uses full graph, while GraphSAGE uses sampling.

## Methodology

- Dataset: Cora (2708 nodes, 5429 edges, 1433 features)
- Validation-based model selection
- Early stopping (patience=20)
- 5 seeds experiment for GCN: 79.7% ± 0.7%
- Seed control for reproducibility
- Seed: 42, Epochs: 200, Hidden Units: 16

## Limitations

- Only tested on Cora dataset
- GraphSAGE and MLP tested on single seed
- No hyperparameter tuning

## How to Run

```bash
pip install -r requirements.txt
