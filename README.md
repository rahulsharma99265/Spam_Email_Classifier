# 📧 Spam Email Classifier

This project implements an **Email Spam Classifier** using a **Multinomial Naive Bayes** model, trained on a dataset of emails. The model is wrapped in a simple **Flask** web application for an interactive demo.

## ⚙️ Project Structure

The project primarily consists of:
1.  **`Untitled.ipynb`**: The Jupyter Notebook used for **Exploratory Data Analysis (EDA)**, **data preprocessing** (handling duplicates), **model training**, and **saving the final model** pipeline.
2.  **`emails.csv`**: The dataset containing email texts and their corresponding spam/not-spam labels. (The notebook implies this file exists).
3.  **`model.pkl`**: The trained machine learning pipeline, serialized using `pickle`, which is loaded by the Flask application.
4.  **`main.py`**: The Flask application script that handles web requests, loads the trained model, and serves the prediction results.
5.  **`templates/`**: (Assumed directory) Contains the HTML files (`index.html` and `show.html`) for the web interface.

## 🚀 Getting Started

### Prerequisites

You'll need the following Python libraries installed:
* `Flask`
* `pandas`
* `numpy`
* `scikit-learn`
* `matplotlib` (for notebook analysis)

You can install them using `pip`:

```bash
pip install Flask pandas numpy scikit-learn matplotlib
