# Data Science Portfolio

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

Hands-on data science, machine learning, and data engineering projects from my Computer Science studies. Every notebook includes the full code **with outputs**, so you can read the results directly on GitHub without running anything.

## 📂 Projects

### 🤖 Machine Learning & AI Programming — [`ai-programming/`](ai-programming)

| Notebook | What it does |
|---|---|
| [Telco Churn Prediction](ai-programming/telco-churn-prediction.ipynb) | Full preprocessing pipeline on a telco customer dataset: missing-value imputation, duplicate checks, one-hot encoding, and train/test preparation for a churn classifier. |
| [Pandas Exploration Example](ai-programming/pandas-exploration-example.ipynb) | Generating a synthetic people dataset and exploring it with pandas — `value_counts`, medians, and feature engineering with `apply`. |

### 🛠️ Data Engineering — [`data-engineering/`](data-engineering)

| Notebook | What it does |
|---|---|
| [Assignment 3 — Chinook SQLite Analysis](data-engineering/assignment-3-chinook-sqlite-analysis.ipynb) | Connecting to the Chinook SQLite database, listing tables, loading customers with `read_sql`, and writing a reusable value-counting utility. |
| [Assignment 2 — COVID Data Exploration](data-engineering/assignment-2-covid-data-exploration.ipynb) | Profiling a COVID-19 vaccinations dataset: shapes, dtypes, `describe`, `iloc` slicing, and exporting a reusable `DataFrameInfo` Python module. |
| [Lab 1 — Python & NumPy Basics](data-engineering/lab-1-python-and-numpy-basics.ipynb) | Math functions, dictionary manipulation, and NumPy array fundamentals. |

### ⛏️ Data Mining — [`data-mining/`](data-mining)

| Notebook | What it does |
|---|---|
| [Heart Disease Classification](data-mining/heart-disease-classification.ipynb) | Preprocessing the Heart Disease dataset with label encoding of categorical features and building a classification model with scikit-learn. |
| [Instacart Apriori Association Rules](data-mining/instacart-apriori-association-rules.ipynb) | Market-basket analysis on Instacart orders: building the basket matrix, mining frequent itemsets with Apriori, and generating association rules with `mlxtend`. |

### 🎬 Recommender Systems — [`recommender-systems/`](recommender-systems)

| Notebook | What it does |
|---|---|
| [MovieLens Recommender](recommender-systems/movielens-recommender.ipynb) | Collaborative-filtering exploration on the MovieLens 100K ratings dataset. |

### 🌐 Web Scraping & APIs — [`web-scraping-and-apis/`](web-scraping-and-apis)

| Notebook | What it does |
|---|---|
| [Web Scraping Race Results](web-scraping-and-apis/web-scraping-race-results.ipynb) | Scraping live 10K race results with `requests` + `BeautifulSoup`, cleaning the HTML table rows, and building a tidy DataFrame. |
| [Intro to APIs](web-scraping-and-apis/intro-to-apis.ipynb) | Consuming a public weather REST API with `requests` (bring your own API key). |

## 🧰 Tech Stack

`Python` · `pandas` · `NumPy` · `scikit-learn` · `mlxtend` · `BeautifulSoup` · `requests` · `SQLite` · `Jupyter`

## ▶️ Running the notebooks

```bash
pip install pandas numpy scikit-learn mlxtend beautifulsoup4 requests lxml jupyter
jupyter notebook
```

Small public educational datasets are included next to the notebooks that need them, in each folder's `datasets/` directory.
