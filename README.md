# GNN-Based Lateral Movement Detection

Graph Neural Network approach to detecting APT-style lateral movement in enterprise
authentication logs, using the LANL Comprehensive Multi-Source Cyber-Security Events
dataset.

## Motivation

Flow-based intrusion detection evaluates individual authentication events in isolation
and cannot see lateral movement, because the signal is a multi-hop relational pattern
across the network graph, not a property of any single event. This project models
enterprise authentication as a graph (hosts/users as nodes, auth events as edges) and
trains Graph Neural Networks (GCN, GraphSAGE, GAT) to detect anomalous edges
corresponding to real red-team compromise events.

## Dataset

[LANL Comprehensive Multi-Source Cyber-Security Events](https://csr.lanl.gov/data/cyber1/)
(CC0). Uses `auth.txt.gz` (authentication events, graph edges) and `redteam.txt.gz`
(ground-truth compromise events, labels). Not committed to this repo — see `data/raw/`.

## Task formulation

Edge anomaly detection: score each authentication event for how anomalous it is given
the graph context, evaluated against red-team ground truth. Extreme class imbalance
(red-team events are a tiny fraction of total auth volume) — evaluated with
precision/recall/AUPRC, not accuracy.

## Project structure

```
data/
  raw/          # downloaded LANL files (gitignored)
  processed/    # graph snapshots, train/val/test splits (gitignored)
src/
  data_prep/    # log parsing, subsampling, graph construction
  models/       # GCN / GraphSAGE / GAT implementations
  eval/         # metrics, evaluation scripts
notebooks/      # exploratory analysis
```

## Status

Work in progress. See commit history for current stage.
