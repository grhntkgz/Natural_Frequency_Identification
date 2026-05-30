# Natural Frequency Identification

Research workflows for identifying structural natural frequencies from operational vibration data using spectral analysis, clustering, and topology-aware modal processing.

## Overview

This repository focuses on extracting natural frequencies from measured structural response data. The current implementation combines classical signal-processing ideas with modern unsupervised learning and representation-learning tools to support robust frequency identification in operational modal analysis settings.

## Current methodology themes

Based on the existing code, the repository explores combinations of:

- cross-spectral density based analysis
- detrending and preprocessing
- frequency-band filtering
- clustering with DBSCAN and K-Means
- self-organizing maps (SOM)
- topological data analysis via Gudhi / Rips complexes
- autoencoder-style latent representations
- LSTM-based sequence modeling
- dimensionality reduction with PCA, t-SNE, and UMAP

## Intended application area

This project is suitable for research in:

- operational modal analysis
- structural dynamics
- vibration-based system identification
- structural health monitoring
- automated interpretation of frequency-rich measurement data

## Repository goals

- support reproducible natural-frequency identification experiments
- compare data-driven and signal-processing-based representations
- provide a flexible base for future modal-analysis studies

## Suggested future additions

- sample datasets or synthetic examples
- a documented end-to-end pipeline
- benchmark figures for identified frequency bands
- case studies on measured structures
