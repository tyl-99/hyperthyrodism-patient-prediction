# Hyperthyroidism Prediction Project

This project implements a machine learning pipeline to predict hyperthyroidism using gene expression data from the GSE71956 dataset.

## Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Model Architecture](#model-architecture)
- [Training](#training)
- [Results](#results)
- [Requirements](#requirements)
- [Usage](#usage)
- [Notes](#notes)

## Overview

This project aims to build and train a machine learning model, specifically a Neural Network (MLPClassifier), to classify samples into 'Control' or 'Hyperthyroid' categories based on their gene expression profiles. The primary dataset used is GSE71956, obtained from the Gene Expression Omnibus (GEO). The pipeline handles data extraction, preprocessing, feature selection, model training, and evaluation.

## Dataset

The core dataset used in this project is **GSE71956**:
- **Description**: Gene expression profiling of thyroid tissues.
- **Platform**: GPL10558 (Illumina HumanHT-12 V4.0 expression beadchip).
- **Technology**: Illumina BeadArray.
- **Data Type**: Gene expression microarray data.
- **Samples**: Consists of 49 samples, categorized as Control or Graves disease (a form of hyperthyroidism).
- **Features**: After preprocessing and feature selection, 5000 genes are used as features for the model.

The raw data file `GSE71956_RAW.tar` is downloaded during the data extraction step. Processed data (expression matrix, sample info, and annotations) are stored in the `processed_data/` directory.

## Model Architecture

The model used for classification is a **Neural Network (MLPClassifier)** from `scikit-learn`. Key characteristics include:
- **Type**: Multi-layer Perceptron Classifier
- **Features**: Trained on 5000 selected gene expression features.
- **Classes**: Predicts between two classes: `0` (Control) and `1` (Hyperthyroid).

The specific configuration and layers of the Neural Network can be found within the `src/models/model_training.ipynb` notebook.

## Training

The Neural Network model is trained on the preprocessed and feature-selected portion of the GSE71956 dataset. The training process involves optimizing the model to accurately classify samples as either 'Control' or 'Hyperthyroid'. Hyperparameter tuning and cross-validation are typically applied during this phase, as detailed in the `model_training.ipynb` notebook.

## Results

The Neural Network model achieved **very good accuracy** on the GSE71956 training dataset.
- **Best Model**: Neural Network (MLPClassifier)
- **Training Accuracy**: High performance on the original training set.
- **Features Used**: 5000 selected genes.
- **Classes**: Successfully classifies samples into Control (0) and Hyperthyroid (1).

Trained models and their metadata are saved in `results/final_models/`.

## Requirements

The project requires Python 3.8+ and the following Python packages. These are listed in `requirements.txt`.

- `pandas`
- `numpy`
- `scikit-learn`
- `GEOparse`
- `matplotlib`
- `seaborn`
- `pyyaml`
- `jupyter`
- `ipykernel`
- `joblib`

You can install all required packages using pip:

```bash
pip install -r requirements.txt
```

## Usage

To run the pipeline and replicate the results:

### 1. Get and Process Data

First, download and extract the raw GSE71956 data:
```bash
python src/data/GSE71956_extractor.py
```
Then, open and run the data preprocessing notebook to clean, normalize, and select features:
`src/data/GSE71956_data_preprocessor.ipynb`

### 2. Train Model

Open and run the model training notebook to train the Neural Network:
`src/models/model_training.ipynb`

### 3. Use Trained Model for Prediction

Once the model is trained and saved, you can load it and make predictions on new data (which must be preprocessed and aligned to match the 5000 features the model expects):

```python
import joblib
import pandas as pd

# Load your trained model
model = joblib.load('results/final_models/best_neural_network_100percent.joblib')

# Assuming 'your_preprocessed_data_df' is a pandas DataFrame
# with 5000 aligned features (columns) and samples (rows)
predictions = model.predict(your_preprocessed_data_df)
probabilities = model.predict_proba(your_preprocessed_data_df)

print("Predictions:", predictions)
print("Probabilities (Control, Hyperthyroid):", probabilities)
```

## Notes

- This is a simple, working machine learning project focused on demonstrating a functional pipeline.
- The model works well on the GSE71956 dataset from which it was trained.
- Cross-dataset testing (e.g., with GSE9340) showed significant issues due to a lack of gene overlap, rendering such comparisons unreliable; consequently, related files were removed.
- The project has been thoroughly cleaned up, removing all unnecessary files, folders, and boilerplate code to maintain a lean and focused structure.
- There are no complex configuration files or API endpoints beyond the core scripts and notebooks.
