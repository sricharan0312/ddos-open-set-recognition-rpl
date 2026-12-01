# Open-Set Recognition for Unknown DDoS Attack Detection (CNN1D + Reciprocal Points Learning)

> Academic team project, Dept. of CSE-DS, Malla Reddy College of Engineering (2025-26).

Detecting both **known** and **previously unseen** DDoS attacks with a 1D CNN combined with Open-Set Recognition (OSR) and Reciprocal Points Learning (RPL).

## Overview

DDoS attacks are hard to detect when the attack type has not been seen before. Standard machine learning and deep learning classifiers work well on known attack patterns but fail on novel intrusions, which leads to false negatives in real deployments.

This project adds an Open-Set Recognition layer on top of a CNN1D model. Reciprocal Points Learning measures how close a test sample is to the known class centers in feature space. A sample that lies far from every known cluster is flagged as an **unknown attack**.

## Approach

- **CNN1D** for feature extraction from network flow records.
- **PReLU activation**, whose parameters are learned during training, to reduce vanishing gradients and overfitting.
- **Reciprocal Points Learning (RPL)** with distance-based reasoning to separate known from unknown classes.
- **OSR layer** that flags far-away samples as unknown, so knowledge boundaries can be updated over time.

### Baselines

The proposed model is compared against standard classifiers: **SVM** and **KNN**.

## Dataset

[CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html)

- **Wednesday** data: training, known attacks.
- **Friday** data: validation, unknown attacks.

## Results

| Model | Known attacks | Unknown attacks |
|---|---|---|
| SVM / KNN | about 98-99% accuracy | not designed for unknown attacks |
| **CNN1D-RPL (proposed)** | **99.9% accuracy** | **about 99% accuracy** |

## Pipeline / Modules

1. **Data loading**: import the CICIDS2017 Wednesday (known) and Friday (unknown) datasets.
2. **Data visualization**: class distribution and attack types as bar charts.
3. **Preprocessing**: normalization, label encoding and shuffling.
4. **Train-test split**: 80% training, 20% testing.
5. **SVM training**: train and evaluate.
6. **KNN training**: train and evaluate.
7. **Proposed CNN1D-RPL model**: CNN1D with PReLU and a reciprocal points layer, trained on known data.
8. **Unknown data prediction**: compute distances for unknown samples and classify them with OSR.
9. **Performance evaluation**: accuracy, precision, recall and confusion matrix for all models.
10. **Graph visualization**: accuracy and loss curves, plus bar charts comparing the models.

## Requirements

- Python 3.7
- Windows 10 or later
- Minimum hardware: Intel i3 processor, 4 GB RAM, 500 GB disk

## Keywords

Open-Set Recognition, Reciprocal Points Learning, CNN1D, DDoS detection, unknown attack detection, deep learning, PReLU, CICIDS2017, network intrusion, anomaly detection.

## Status

Documentation is published here. Source code and result plots will be added to this repository.
