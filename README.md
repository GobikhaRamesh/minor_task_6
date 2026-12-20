# Movie Review Sentiment Analysis Using Recurrent Neural Networks (RNN and LSTM)

## 1. Project Overview

This project focuses on developing a sentiment analysis system using Recurrent Neural Networks (RNN) and Long Short-Term Memory (LSTM).

The system analyzes movie reviews and classifies them into two categories:

- **Positive:** Reviews expressing positive opinions.
- **Negative:** Reviews expressing negative opinions.

The project compares Vanilla RNN and LSTM architectures with a non-recurrent baseline model to evaluate their performance in text classification.

## 2. Objectives

- To understand and implement Recurrent Neural Networks.
- To perform sentiment analysis on movie reviews.
- To preprocess and tokenize text data.
- To implement Vanilla RNN and LSTM models.
- To compare recurrent models with a baseline model.
- To evaluate models using different performance metrics.
- To analyze model performance on short and long reviews.

## 3. Dataset

**Dataset Name:** IMDB Dataset of 50K Movie Reviews

**Source:** Kaggle

**Dataset Link:** https://www.kaggle.com/datasets/lakshmi25npathi/imdb-dataset-of-50k-movie-reviews

**Dataset Details:**
- Total Reviews: 50,000
- Positive Reviews: 25,000
- Negative Reviews: 25,000
- File Format: CSV

**Dataset Columns:**

| Column | Description |
|---|---|
| review | Movie review text |
| sentiment | Positive or Negative |

## 4. Technologies Used

- Python
- Google Colab
- TensorFlow and Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn

## 5. Data Preprocessing

The following preprocessing techniques are performed:

1. Loading the Kaggle dataset.
2. Checking and removing missing values.
3. Removing duplicate reviews.
4. Converting sentiment labels into numerical values.
5. Separating review text and sentiment labels.
6. Splitting data into training, validation and testing sets.
7. Tokenization using TextVectorization.
8. Sequence padding and truncation.

**Data Split:**
- Training: 64%
- Validation: 16%
- Testing: 20%

## 6. Models Implemented

### 1. Baseline Model

A non-recurrent neural network model using:
- Embedding Layer
- Global Average Pooling
- Dense Layer
- Dropout

### 2. Vanilla RNN

A basic Recurrent Neural Network that processes text sequences and learns relationships between words.

### 3. LSTM

Long Short-Term Memory is an advanced recurrent architecture that uses memory gates to retain important information over longer sequences.

## 7. Model Training

The models are trained using the following configurations:

- Optimizer: Adam
- Loss Function: Binary Crossentropy
- Learning Rate: 0.001
- Batch Size: 64
- Epochs: Up to 5
- Dropout: 0.3
- Gradient Clipping: 1.0 (RNN and LSTM)
- Early Stopping
- Learning Rate Reduction

## 8. Evaluation Metrics

The models are evaluated using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

## 9. Performance Analysis

The project includes:

- Baseline, RNN and LSTM comparison.
- Training and validation accuracy graphs.
- Training and validation loss graphs.
- Confusion matrices.
- Short and long review performance analysis.
- Incorrect prediction analysis.

Actual evaluation results are generated after training the models in Google Colab.

## 10. Project Structure

```text
RNN-Movie-Review-Sentiment-Analysis/
│
├── RNN_Movie_Review_Sentiment_Analysis.ipynb
│
├── IMDB Dataset.csv
│
├── baseline_model.keras
│
├── vanilla_rnn_model.keras
│
├── lstm_model.keras
│
├── model_comparison.csv
│
└── README.md
```

## 11. How to Run the Project

1. Download the IMDB dataset from Kaggle.
2. Open Google Colab.
3. Upload the project notebook.
4. Upload the `IMDB Dataset.csv` file.
5. Run the notebook cells sequentially.
6. Train the Baseline, Vanilla RNN and LSTM models.
7. Evaluate the models and generate graphs.
8. Test the system using custom movie reviews.

## 12. Expected Outcome

The project aims to develop an effective movie review sentiment classification system using recurrent neural network architectures.

The performance of Vanilla RNN and LSTM is compared with a baseline model to understand the advantages and limitations of recurrent architectures in sequential text classification.

## 13. Conclusion

This project demonstrates the application of Recurrent Neural Networks in Natural Language Processing through movie review sentiment analysis.

By comparing Baseline, Vanilla RNN and LSTM models, the project provides an experimental understanding of sequence learning, long-term dependency retention and sentiment classification.

## 14. References

1. Kaggle – IMDB Dataset of 50K Movie Reviews.
2. TensorFlow Documentation – https://www.tensorflow.org/
3. Keras Documentation – https://keras.io/
4. Scikit-learn Documentation – https://scikit-learn.org/
