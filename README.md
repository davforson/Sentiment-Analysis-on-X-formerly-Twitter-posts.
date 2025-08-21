# twitter_sentiment_analysis.ipynb

This project performs **sentiment analysis** on tweets using the **NLTK Twitter Samples dataset**. The goal is to classify tweets as **positive or negative**, demonstrating preprocessing, feature extraction, model training, and evaluation.

---

## 🔹 Motivation
Sentiment analysis is a fundamental task in Natural Language Processing (NLP) that allows us to automatically classify text based on emotional tone. This project demonstrates how to:
- Preprocess and clean Twitter data
- Extract features for text classification
- Train a deep learning model for sentiment analysis
- Evaluate model performance
- Visualize word embeddings and interpret results

---

## 🔹 Dataset
The dataset consists of 10,000 labeled tweets (5,000 positive and 5,000 negative) from the NLTK **Twitter Samples dataset**.

- Preprocess and clean Twitter data
- Tokenization
- Lowercasing
- Stopword removal
- Handling hashtags, mentions and URLs.

---

## 🔹 Methodology
- **Model**: Neural network with Embedding, Global Average Pooling, and Dense layers
- **Architecture**:
  - Embedding dimension = 16
  - Vocabulary size = 11,012
  - Maximum sequence length = 51
- **Loss Function**: Binary cross-entropy
- **Optimizer**: Adam
- **Training**: 20 epochs with early stopping

---

## 🔹 Results
- The model effectively distinguishes between positive and negative sentiment.
- Example nearest neighbors:
  ```text
  Most similar to 'love': happy, good
  Most similar to 'hate': sad, awful
  ```

- Visualization with PCA shows clear clusters (positive and negative emotional words).


---

## 🔹 How to Run
```bash
# Clone the repository
git clone <repo_url>
cd twitter_sentiment_analysis

# Install dependencies
pip install -r requirements.txt

# Run Jupyter Notebook
jupyter notebook twitter_sentiment_analysis.ipynb
```

---

## 🔹 Requirements
The main dependencies are listed in `requirements.txt`:

```
tensorflow
matplotlib
scikit-learn
jupyter
nltk
```

Install them with:
pip install -r requirements.txt

```

---


## 🔹 Skills Demonstrated
- NLP fundamentals: text preprocessing and sentiment analysis
- Deep learning with Tensorflow/Keras
- Word embeddings and visualization
- Model evaluation and interpretation

- Handling real-world social media data


---

## 🔹 License
This project is released under the MIT License. See the [LICENSE](LICENSE) file for details.

