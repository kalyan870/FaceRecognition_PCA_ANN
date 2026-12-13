# Face Recognition PCA + ANN

[![GitHub repository](https://img.shields.io/badge/GitHub-kalyan870%2FFaceRecognition_PCA_ANN-181717?style=flat-square&logo=github)](https://github.com/kalyan870/FaceRecognition_PCA_ANN) [![Primary language](https://img.shields.io/badge/Primary%20language--2563eb?style=flat-square)](https://github.com/kalyan870/FaceRecognition_PCA_ANN) [![Hosted preview](https://img.shields.io/badge/Hosted%20preview-Open-2ea44f?style=flat-square)](https://appapppy-82gfkkrhjfskrpay5mtyqz.streamlit.app/)

This repository is a legacy project pointer. The maintained implementation, setup guide, model files, and architecture notes live in the canonical repository:

**[Open FaceRecognition-PCA-ANN](https://github.com/kalyan870/FaceRecognition-PCA-ANN)**

## Project overview

The canonical app uses PCA (eigenfaces) to reduce face-image dimensions and an artificial neural network to classify enrolled identities. It includes a Streamlit interface, dataset preparation scripts, and model artifacts.

## Architecture

![FaceRecognition_PCA_ANN architecture map](docs/images/facerecognition-pca-ann-architecture.png)

[Architecture notes](docs/architecture.md) · [Editable SVG](docs/images/facerecognition-pca-ann-architecture.svg)


```mermaid
flowchart LR
    A[Face images] --> B[Dataset preparation]
    B --> C[PCA feature extraction]
    C --> D[ANN training]
    D --> E[Saved model artifacts]
    F[Streamlit app] --> G[Uploaded image]
    G --> C
    C --> H[Identity prediction]
    E --> H
```

The diagram summarizes the canonical project; this pointer repository does not contain the application source or models.

## Run and demo

Use the canonical repository's [README setup instructions](https://github.com/kalyan870/FaceRecognition-PCA-ANN#run-locally) and its hosted [Streamlit demo](https://appapppy-82gfkkrhjfskrpay5mtyqz.streamlit.app/). The hosted demo currently redirects unauthenticated visitors to Streamlit sign-in; the canonical repository includes local setup instructions.

## Repository status

No code is duplicated here. Keeping one maintained implementation avoids divergent setup instructions and model files.
