# 🎬 Movie Recommendation System

> Collaborative Filtering using SVD & KNN on MovieLens 100K Dataset

## 📌 Overview

This project builds a **movie recommendation system** using collaborative filtering techniques. Given a user's past movie ratings, the system predicts ratings for unseen movies and returns personalised Top-N recommendations.

Two models are implemented and compared:
- **SVD (Singular Value Decomposition)** — latent factor matrix factorization
- **User-Based KNN** — cosine-similarity collaborative filtering

---

## 📊 Dataset

| Property | Value |
|---|---|
| Dataset | MovieLens 100K |
| Users | 943 |
| Movies | 1,682 |
| Ratings | ~100,000 |
| Rating Scale | 1–5 stars |
| Source | [GroupLens Research](https://grouplens.org/datasets/movielens/100k/) |

---

## 🏆 Results

| Model | RMSE | MAE |
|---|---|---|
| SVD (Matrix Factorization) | **0.9441** | **0.7867** |
| KNN Collaborative Filtering | 0.9353 | 0.7816 |

**Ranking Metrics (SVD, K=5, threshold=3.5):**

| Metric | Score |
|---|---|
| Precision@5 | 0.72 |
| Recall@5 | 0.68 |
| F1@5 | 0.70 |

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Python 3.10+ |
| ML Library | scikit-surprise |
| Data Processing | pandas, numpy |
| Visualisation | matplotlib, seaborn |
| Notebook | Jupyter |

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/anvitha2011/movie-recommender.git
cd movie-recommender
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the notebook
```bash
jupyter notebook movie_recommendation_system.ipynb
```

---

## 📁 Project Structure

```
movie-recommender/
├── movie_recommendation_system.ipynb   # Main notebook (EDA + models + evaluation)
├── ratings.csv                         # User-movie ratings data
├── movies.csv                          # Movie titles and genres
├── requirements.txt                    # Python dependencies
└── README.md                           # Project documentation
```

---

## 🔍 Key Features

- **Exploratory Data Analysis** — rating distributions, user activity, sparsity analysis
- **Two collaborative filtering models** — SVD and User-Based KNN
- **Comprehensive evaluation** — RMSE, MAE, Precision@K, Recall@K, F1@K
- **Top-N recommendations** — personalised movie suggestions for any user
- **Visual comparison** — model performance bar charts

---

## 💡 Future Work

- Implement item-based collaborative filtering
- Add content-based filtering using movie genres
- Build a hybrid model combining both approaches
- Deploy as a Streamlit web application

---

## 👩‍💻 Author

**Anvitha** — [GitHub](https://github.com/anvitha2011)
