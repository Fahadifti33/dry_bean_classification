# Dry Bean Classification: Classic ML vs Deep Learning

**Project Authors:**

- Muhammad Fahad (2022 EE 283)
- Ahmad Mukarram (2022 EE 303)

This project compares the performance of a classic Machine Learning algorithm (Random Forest) against a Deep Learning model (Multi-Layer Perceptron using PyTorch) on the UCI Dry Bean Dataset.

## Dataset

The project uses the **UCI Dry Bean Dataset** (ID: 602). It consists of features extracted from images of different varieties of dry beans. The goal is to accurately classify the beans into their respective categories (e.g., Seker, Barbunya, Bombay, Cali, Dermason, Horoz, Sira).

## Models Implemented

1. **Random Forest Classifier (Scikit-Learn):** A baseline ensemble machine learning model.
2. **Multi-Layer Perceptron (PyTorch):** A custom deep learning neural network with batch normalization and dropout layers for robust training.

## Data Pipeline

- Fetches data directly using `ucimlrepo`.
- Encodes categorical string labels into numerical values.
- Splits the dataset into **60% Training**, **20% Validation**, and **20% Testing** sets.
- Standardizes features (Mean=0, Variance=1) using `StandardScaler`.

## Requirements

To run this project, you will need the following Python libraries:

- `torch`
- `scikit-learn`
- `ucimlrepo`
- `jupyter` (if running the notebook)

## How to Run

1. Ensure your virtual environment is activated.
2. Install the necessary dependencies.
3. Open the Jupyter Notebook:
   ```bash
   jupyter notebook dry_bean_classification.ipynb
   ```
