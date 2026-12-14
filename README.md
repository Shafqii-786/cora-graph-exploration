# Cora Graph Exploration

This project loads the Cora citation dataset using PyTorch Geometric and checks how a GCN model performs when features are shifted.

## Dataset

Nodes: 2708
Edges: 10556
Features: 1433
Classes: 7

## What I Did

Loaded Cora dataset
Visualized the citation subgraph
Trained a GCN model
Tested it under Mild, Moderate and Strong feature shift

## Results

GCN works well on normal data, but accuracy drops when feature shift increases. This shows GNNs are sensitive to distribution shift.

## Tools

Python, PyTorch, PyTorch Geometric, Matplotlib
