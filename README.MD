# IMDB Movie Review Sentiment Analysis using LSTM

## Project Overview

This project implements an end-to-end **sentiment analysis system** using **Long Short-Term Memory (LSTM)** networks to classify IMDB movie reviews as **positive or negative**. The model is trained on a large-scale dataset and demonstrates effective handling of unstructured text data.

## Dataset

- **IMDB Movie Reviews Dataset**
- 50,000 labeled reviews (balanced dataset)
- Source: Kaggle

## Tech Stack

- Python
- Pandas, NumPy
- Scikit-learn
- TensorFlow / Keras
- NLP, Deep Learning

## Workflow

1. Data loading and exploration
2. Sentiment label encoding (positive → 1, negative → 0)
3. Train-test split (80:20)
4. Text tokenization and sequence padding
5. Embedding + LSTM model design
6. Model training and validation
7. Performance evaluation
8. Real-time sentiment prediction

## Model Architecture

- Embedding Layer (Vocabulary size: 5000, Embedding dim: 128)
- LSTM Layer (128 units with dropout)
- Dense Output Layer (Sigmoid activation)

Total Trainable Parameters: **771,713**

## Results

- **Validation Accuracy:** ~87%
- **Test Accuracy:** ~88%

## Example Prediction

```python
"This movie was fantastic. I loved it." → Positive
"This movie was not that good." → Negative
```
