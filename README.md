# Exoplanet Detection Using Machine Learning

## Overview

This project explores the use of machine learning and deep learning techniques to identify potential exoplanets using stellar brightness measurements from NASA's Kepler mission.

The objective is to classify stars based on their light-curve data and identify patterns that may indicate the presence of an exoplanet.

## Dataset

The project uses the **Kepler Labelled Time Series Dataset**, which contains labelled stellar flux measurements.

- Training data: `exoTrain.csv`
- Testing data: `exoTest.csv`

**Dataset source:** [Kepler Labelled Time Series Data – Kaggle](https://www.kaggle.com/datasets/keplersmachines/kepler-labelled-time-series-data)

Note: The dataset files are hosted separately on Kaggle and are not included in this repository due to their size.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras

## Project Workflow

The existing notebook includes the following stages:

1. Data loading and exploration
2. Data preprocessing
3. Handling class imbalance
4. Model development using a CNN-LSTM architecture
5. Model training with class weights and early stopping
6. Training and validation performance visualisation

## Repository Structure

```text
exoplanet-detection-ml/
│
├── ensemble-ml.ipynb
├── README.md
└── requirements.txt 
```

## How to Run

1. Download the dataset from the Kaggle link above.
2. Open the notebook using Kaggle Notebooks or a compatible Jupyter environment.
3. Attach the dataset files.
4. Update the dataset paths if required.
5. Run the notebook cells in sequence.

