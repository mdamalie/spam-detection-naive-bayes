# Spam Detection Using Naive Bayes

This project builds a spam classification model using the **Multinomial Naive Bayes** algorithm.  
Naive Bayes is widely used for text classification due to its simplicity, efficiency, and strong performance on bag-of-words data such as SMS or email messages.

---

## 📌 Project Summary
- Uses the SMS spam collection dataset (`spam.csv`)
- Preprocesses text: lowercasing, removing punctuation, stopwords, etc.
- Converts text into numerical features using **TF-IDF vectorization**
- Trains a **Naive Bayes** classifier for binary classification (spam / ham)
- Saves the trained model and vectorizer for future predictions
- Implemented in a Jupyter Notebook

---

## ⚙️ Technologies Used
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Jupyter Notebook  

---

## 📁 Dataset
The dataset `spam.csv` contains two columns:
- **text** — the SMS/email message  
- **label** — spam or ham (non-spam)

Place the CSV file in the project directory.

---

## 🚀 How to Run the Notebook
Install dependencies:

```bash
pip install scikit-learn pandas numpy
