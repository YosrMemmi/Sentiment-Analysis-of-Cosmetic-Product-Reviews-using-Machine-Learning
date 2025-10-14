# Sentiment Analysis of Cosmetic Product Reviews

![Python](https://img.shields.io/badge/python-3.10+-blue)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-1.2.2-green)
![License](https://img.shields.io/badge/license-MIT-yellow)

---

## Project Description
This project analyzes customer reviews of cosmetic products (skincare, makeup, fragrance, etc.) from Sephora using **machine learning**.  
It performs **sentiment analysis** to classify reviews as **positive** or **negative**, helping brands and consumers understand feedback at scale.

---

## Dataset
The dataset contains:  
- `product_infos.csv`: Product details (name, brand, category, price, etc.)  
- `reviews_*.csv`: Customer reviews including text, rating, skin type, and more  

Source: [Kaggle - Sephora Products and Reviews](https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews)

---

## Features & Preprocessing
- Text cleaning: lowercasing, removing punctuation, expanding contractions  
- Tokenization, lemmatization, stopwords removal  
- Missing values handled  
- Sentiment label created: `0 = Negative`, `1 = Positive`

---

## Models Used
- **Baseline Logistic Regression**  
- **Balanced Logistic Regression** (`class_weight='balanced'`)  
- **XGBoost Classifier**

---

## Evaluation
**Metrics:** Accuracy, Precision, Recall, F1-Score  
Balanced Logistic Regression improved recall for negative reviews from **0.76 → 0.91**.  

| Model | Accuracy | Recall (Neg) | Recall (Pos) | F1 (Neg) | F1 (Pos) |
|-------|----------|--------------|--------------|----------|----------|
| Baseline Logistic Regression | 0.93 | 0.76 | 0.97 | 0.81 | 0.96 |
| Balanced Logistic Regression | 0.91 | 0.91 | 0.91 | 0.78 | 0.94 |
| XGBoost | 0.87 | 0.88 | 0.86 | 0.70 | 0.91 |

**Visualizations**  
- Confusion Matrix: ![confusion-matrix-placeholder](images/confusion_matrix.png)  
- Top Positive/Negative Words: ![feature-importance-placeholder](images/top_words.png)  


---

## Usage

1. Clone this repository:  
```bash
git clone https://github.com/yourusername/glowing-reviews.git
cd glowing-reviews
