# Alzheimer’s Disease Classification and Fairness Analysis

This project compares machine learning and neural network models for binary Alzheimer’s Disease classification using pre-extracted speech and transcript features.

The project includes:
- Baseline Logistic Regression models using eGeMAPS, TF-IDF, RoBERTa and wav2vec features
- Hyperparameter tuning for TF-IDF Logistic Regression
- A feedforward neural network using TF-IDF features
- Model comparison using accuracy, macro F1-score and confusion matrices
- Generalisability analysis
- Fairness analysis across age and gender
- Bias mitigation using AIF360 Reweighing

The best conventional model was TF-IDF Logistic Regression. The best neural network model was a tuned TF-IDF feedforward neural network, although the simpler Logistic Regression model generalised better on the test data.

## Dataset

The original dataset is not included in this repository because it was supplied as part of module/assignment materials. The project uses pre-extracted features from the ADReSS Alzheimer’s Dementia Recognition through Spontaneous Speech Challenge.

## Tools used
Python, NumPy, pandas, scikit-learn, TensorFlow/Keras, matplotlib, seaborn and AIF360.
