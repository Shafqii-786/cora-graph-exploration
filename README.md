# GNN Node Classification Under Feature Distribution Shift

This project investigates how Graph Neural Networks perform for node classification when node features are affected by distribution shifts.

## Dataset
- Dataset: Cora citation network
- Nodes: 2,708
- Edges: 10,556
- Features per node: 1,433
- Classes: 7

## Research Question
How does the performance of different GNNs change when test node features are perturbed by noise?

## Models
- Graph Convolutional Network (GCN)
- GraphSAGE
- Graph Attention Network (GAT)

## Methodology
- Models are trained on original training data only
- Evaluated on original + perturbed test features
- Perturbation: Gaussian noise added to test node features
- Levels: Baseline (0.0), Mild (0.1), Moderate (0.5), Strong (1.0)
- Training: 200 epochs, Adam (lr=0.01), Hidden = 64, Dropout = 0.5

## Results (Mean over 5 seeds)

| Model | Baseline | Mild | Moderate | Strong |
|---|---|---|---|---|
| GCN | 80.1% ± 0.4% | 78.8% ± 0.4% | 70.1% ± 0.5% | 54.5% ± 0.8% |
| GraphSAGE | 81.3% ± 0.5% | 80.2% ± 0.6% | 69.6% ± 0.7% | 51.9% ± 0.9% |
| GAT | 79.3% ± 0.4% | 77.7% ± 0.5% | 62.4% ± 0.6% | 42.7% ± 0.8% |

Finding: All models degrade under strong feature shift. GAT is most sensitive to noise.

![Accuracy vs Shift](accuracy_vs_shift.png)

## Key Finding
All models degrade under strong feature shift. GraphSAGE is most robust under mild shift, while GAT is most sensitive to strong noise. This shows GNNs need more robust design for trustworthy AI.

## How to Run
pip install -r requirements.txt
Open Cora-gnn-shift.ipynb and Run All

## Technologies
Python, PyTorch, PyTorch Geometric, NumPy, Pandas, Matplotlib, Scikit-learn

## Limitations
- Only tested on Cora dataset
- Only node-feature shift tested, graph structure kept unchanged
- Single seed results

## Future Work
- Investigate graph structural shifts
- Explore graph incremental learning
