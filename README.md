# 😃 Sentiment Analysis with LSTM


## 📋 Project Overview

This project implements a binary sentiment analysis pipeline using LSTM neural networks on sample text data. Built in Python, it includes text preprocessing, tokenization, model training with early stopping, evaluation, predictions with confidence scores, training history visualization, and model save/load functionality. Ideal for classifying text as positive or negative sentiment.

## 🎯 Objectives

- Detect positive or negative sentiments in text data
- Implement LSTM-based deep learning model for sequence classification
- Evaluate model performance using accuracy, precision, recall, F1-score
- Visualize training history with accuracy and loss plots
- Provide synthetic sample data for quick demonstration and testing

## 📊 Dataset Information

| **Attribute** | **Details** |
|---------------|-------------|
| **Dataset** | Synthetic sample text data (generated in-script) |
| **Size** | 1,000 samples (500 positive, 500 negative) |
| **Files** | None (data created programmatically in the script) |
| **Target Output** | Binary classification (positive=1, negative=0) |
| **Techniques** | LSTM with Embedding layer |

## 🔧 Technical Implementation

### 📌 Analysis Techniques

- **LSTM Neural Network**: Processes sequential text data to classify sentiments
- **Embedding Layer**: Converts words to dense vectors
- **Dropout and Spatial Dropout**: Prevent overfitting during training

### 🧹 Data Preprocessing

**Sample Data Processing:**
- Convert text to lowercase
- Remove URLs, user mentions, hashtags, special characters, and digits
- Tokenize text into sequences
- Pad sequences to fixed length (max 100)
- Handle OOV (Out-of-Vocabulary) tokens

### ⚙️ Modeling

- **LSTM Model**: Sequential architecture with:
  - Embedding layer (128 dimensions)
  - Two LSTM layers (64 and 32 units)
  - Dense layers with dropout
  - Sigmoid output activation
- **Optimizer**: Adam
- **Loss Function**: Binary Crossentropy
- **Callbacks**: EarlyStopping and ReduceLROnPlateau for efficient training
- **Training**: 80/20 data split, train for up to 10 epochs

### 📏 Evaluation Metrics

**Classification Metrics:**
- Accuracy
- Precision
- Recall
- F1-Score
- Classification Report
- Confusion Matrix (visualized with seaborn)

### 📊 Visualizations

- Training history plots: Accuracy and loss curves for training/validation
- Model predictions with sentiment labels and confidence scores

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- Required libraries: TensorFlow/Keras, NumPy, Pandas, Matplotlib, Seaborn, Scikit-learn

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/zubair-csc/011-Sentiment_Analysis_with_LSTM.git
   cd 011-Sentiment_Analysis_with_LSTM
   ```

2. **Install required libraries:**
   ```bash
   pip install numpy pandas tensorflow scikit-learn matplotlib seaborn
   ```

### Dataset Setup

No external dataset required; synthetic data is generated automatically in the script.

### Running the Script

Execute the Python script:
```bash
python sentiment_analyzer.py
```

This will:
- Train the model
- Display evaluation metrics
- Plot training history
- Test predictions on sample texts
- Save the model and tokenizer

## 📈 Results

- **LSTM Model**: Achieves high accuracy (e.g., ~0.95 on sample data) with balanced precision/recall
- **Predictions**: Accurate sentiment classification with confidence scores
- **Visualizations**: Clear plots showing model convergence
- **Ensemble Potential**: Extendable for advanced techniques

## 🔮 Future Enhancements

- Integration with real-world datasets (IMDb, Twitter, etc.)
- Multi-class sentiment analysis (positive, negative, neutral)
- Attention mechanisms for improved performance
- Model deployment with Flask/FastAPI
- Real-time sentiment analysis dashboard

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.


## 🙌 Acknowledgments

- **TensorFlow and Keras** for deep learning framework
- **Libraries**: NumPy, Pandas, Scikit-learn, Matplotlib, Seaborn
- Open source community for continuous support and inspiration

## 📞 Contact

**Zubair** - [GitHub Profile](https://github.com/zubair-csc)

Project Link: [https://github.com/zubair-csc/011-Sentiment_Analysis_with_LSTM](https://github.com/zubair-csc/011-Sentiment_Analysis_with_LSTM)

---

⭐ **Star this repository if you found it helpful!**
