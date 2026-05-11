# Email Spam Detection with Machine Learning

![Email Spam Detection](https://user-images.githubusercontent.com/118047264/226919729-d56fbf6c-ce33-41cb-b2ae-dad1141238e7.jpg)

## Project Overview

This project implements a machine learning-based email spam detection system that uses Natural Language Processing (NLP) and multiple classification algorithms to accurately identify and filter spam emails. The system analyzes email content and metadata to classify incoming messages as either spam or legitimate (ham).

## Table of Contents

- [Features](#features)
- [Dataset](#dataset)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Machine Learning Models](#machine-learning-models)
- [Results](#results)
- [Technologies & Libraries](#technologies--libraries)
- [Key Techniques](#key-techniques)
- [Contributing](#contributing)
- [License](#license)

## Features

✅ **Data Preprocessing** - Text cleaning and normalization  
✅ **NLP Processing** - Stopword removal and word stemming  
✅ **Feature Engineering** - Bag of Words model with CountVectorizer  
✅ **Multiple Classification Models** - Random Forest, Decision Tree, and Multinomial Naïve Bayes  
✅ **Model Evaluation** - Confusion matrix, accuracy score, and classification reports  
✅ **Data Visualization** - Label distribution and performance metrics  
✅ **Model Persistence** - Save trained models using Pickle  

## Dataset

**Source**: [SMS Spam Collection Dataset](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)

- **Total Messages**: 5,572
- **Spam Messages**: ~747 (13.4%)
- **Legitimate Messages**: ~4,825 (86.6%)
- **Format**: CSV with message label and content

### Dataset Columns
- `v1`: Label (ham/spam)
- `v2`: Message content
- `v3-v5`: Additional metadata

## Installation

### Prerequisites
- Python 3.7 or higher
- pip (Python package manager)

### Setup Instructions

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/Email-Spam-Detection.git
cd Email-Spam-Detection
```

2. **Create a virtual environment (optional but recommended)**
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. **Install required packages**
```bash
pip install -r requirements.txt
```

Or install individually:
```bash
pip install numpy pandas matplotlib scikit-learn nltk re
```

4. **Download NLTK stopwords**
```python
import nltk
nltk.download('stopwords')
```

## Usage

### Option 1: Run Python Script
```bash
python email_spam_detection.py
```

### Option 2: Run Jupyter Notebook
```bash
jupyter notebook EMAIL_SPAM_DETECTION.ipynb
```

### Example Usage
```python
from email_spam_detection import predict_spam

# Predict a single message
message = "Congratulations! You've won a free prize. Click here to claim."
prediction = predict_spam(message)
print(f"Prediction: {'Spam' if prediction else 'Ham'}")
```

## Project Structure

```
Email-Spam-Detection/
├── EMAIL_SPAM_DETECTION.ipynb    # Jupyter notebook with full analysis
├── email_spam_detection.py        # Python script implementation
├── spam.csv                       # Dataset file
├── README.md                      # Project documentation
└── LICENSE                        # License file
```

## Machine Learning Models

### 1. **Random Forest Classifier**
- Ensemble method combining multiple decision trees
- Robust to overfitting
- Good performance on text classification

### 2. **Decision Tree Classifier**
- Simple and interpretable model
- Creates decision boundaries based on feature thresholds
- Fast training and prediction

### 3. **Multinomial Naïve Bayes**
- Probabilistic classifier based on Bayes' theorem
- Particularly well-suited for text data
- Fast and efficient for high-dimensional data

## Results

The models are evaluated using multiple metrics:

- **Accuracy Score**: Overall correctness of predictions
- **Confusion Matrix**: True/False Positives and Negatives
- **Classification Report**: Precision, Recall, and F1-Score for each class

### Expected Performance
- Random Forest: ~96-98% accuracy
- Decision Tree: ~90-95% accuracy
- Multinomial Naïve Bayes: ~97-99% accuracy

## Technologies & Libraries

| Library | Purpose |
|---------|---------|
| **NumPy** | Numerical computations |
| **Pandas** | Data manipulation and analysis |
| **Matplotlib** | Data visualization |
| **NLTK** | Natural Language Processing |
| **scikit-learn** | Machine Learning algorithms |
| **Pickle** | Model serialization |
| **re** | Regular expressions for text cleaning |

## Key Techniques

### 1. **Text Preprocessing**
- Remove special characters and numbers
- Convert to lowercase
- Remove extra whitespace
- Tokenization

### 2. **NLP Processing**
- **Stopword Removal**: Eliminate common words (the, is, a, etc.)
- **Stemming**: Reduce words to root form using PorterStemmer
- Example: "running", "runs", "runner" → "run"

### 3. **Feature Engineering**
- **Bag of Words**: Convert text to numerical features
- **CountVectorizer**: Creates a matrix of token counts
- Maximum features: 4000

### 4. **Data Splitting**
- Training Set: 80%
- Testing Set: 20%
- Random state: 42 (for reproducibility)

### 5. **Model Evaluation**
- Accuracy Score
- Confusion Matrix
- Precision, Recall, and F1-Score
- ROC-AUC metrics

## Workflow

```
Raw Email Data
    ↓
Text Preprocessing (remove special chars, lowercase, etc.)
    ↓
NLP Processing (stopword removal, stemming)
    ↓
Feature Engineering (Bag of Words)
    ↓
Model Training (Random Forest, Decision Tree, Naïve Bayes)
    ↓
Model Evaluation (Accuracy, Confusion Matrix, Classification Report)
    ↓
Prediction on New Emails
```

## Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Make your changes and commit (`git commit -am 'Add improvement'`)
4. Push to the branch (`git push origin feature/improvement`)
5. Create a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Future Enhancements

- [ ] Deep learning models (LSTM, CNN for text)
- [ ] Real-time email classification API
- [ ] Web interface for testing
- [ ] Advanced feature engineering
- [ ] Cross-validation for better model evaluation
- [ ] Hyperparameter tuning
- [ ] Support for multiple languages

## Contact & Support

For issues, questions, or suggestions, please open an issue on GitHub or contact the project maintainer.

---

**Last Updated**: May 2024  
**Status**: Active Development
