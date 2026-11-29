# Spatio-Temporal Graph Neural Networks for Cyber Anomaly Detection

## Overview
This project presents a scalable cyber anomaly detection framework using Spatio-Temporal Graph Neural Networks (ST-GNN) and Generative AI for enterprise network security.

The system models authentication logs as dynamic graphs and detects suspicious activities such as lateral movement and credential misuse. It also integrates LLM-based explainability for generating human-readable SOC reports.

## Features
- Large-scale authentication log processing
- Graph-based anomaly detection using GraphSAGE
- Temporal pattern learning using GRU
- Unsupervised anomaly scoring
- Automated SOC report generation using LLMs
- Scalable pipeline for enterprise datasets

## Dataset
- LANL Authentication Dataset
- 641M+ authentication events
- Optimized preprocessing and stochastic sampling

## Tech Stack
- Python
- PyTorch Geometric
- Graph Neural Networks (GraphSAGE)
- GRU
- LLM APIs
- Google Colab

## Architecture
1. Data Ingestion & Optimization
2. Graph Construction
3. Spatio-Temporal Learning
4. Anomaly Scoring
5. LLM-Based Threat Reporting

## Results
- Achieved high PR-AUC performance
- Outperformed traditional Isolation Forest methods
- Generated explainable SOC alerts for analysts

## Future Improvements
- Real-time streaming support
- Federated anomaly detection
- Advanced explainable AI integration
