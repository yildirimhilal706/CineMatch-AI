# 🎬 CineMatch AI — Movie Recommendation System

A full-stack movie recommendation engine combining **MovieLens** and **TMDB** datasets, featuring Content-Based Filtering, Collaborative Filtering (SVD), and a Hybrid model — with an interactive React dashboard.

![Python](https://img.shields.io/badge/Python-3.12-blue?logo=python)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react)
![scikit-learn](https://img.shields.io/badge/scikit--learn-1.4-orange?logo=scikit-learn)
![License](https://img.shields.io/badge/License-MIT-green)

---

## 📌 Project Overview

This project builds a Netflix-style movie recommendation system using real-world data. It covers the full data science pipeline: data collection, merging, exploratory analysis, model building, evaluation, and interactive visualization.

**Key Numbers:**
- 3,537 movies (after merge)
- 70,194 user ratings
- 610 unique users
- 3 recommendation engines

---

## 🗂 Dataset

| Source | Description | Size |
|--------|------------|------|
| [MovieLens Small](https://grouplens.org/datasets/movielens/latest/) | User ratings, tags, movie metadata | 9,742 movies, 100K ratings |
| [TMDB 5000](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata) | Budget, revenue, cast, crew, keywords, overview | 4,803 movies |

Datasets are merged via `links.csv` (`movieId` → `tmdbId` → TMDB `id`), resulting in a combined table of **3,537 movies** with rich metadata.

---

## 📊 Exploratory Data Analysis

- **Rating Distribution** — Ratings skew positive, with 4.0 being the most common score
- **Genre Analysis** — Drama and Comedy dominate; 18 unique genres
- **Budget vs Revenue** — Scatter plot showing profitability (2,241 profitable vs 572 unprofitable films)
- **Yearly Trends** — Film volume increased sharply after 2000, while average ratings declined (survivorship bias in older films)

---

## 🤖 Recommendation Engines

### 1. Content-Based Filtering
- Combines **genres**, **keywords**, and **overview** text into a content string
- Vectorized with **TF-IDF** (5,000 features)
- Pairwise **Cosine Similarity** matrix (3,537 × 3,537)
- Genre weight doubled for better accuracy

### 2. Collaborative Filtering (SVD)
- User-movie rating matrix: **610 × 3,536**
- **Truncated SVD** with 50 latent components
- Matrix sparsity: **96.7%**
- Explained variance: **56.2%**

### 3. Hybrid Model
- Weighted combination: **40% Content-Based + 60% Collaborative**
- Combines item similarity with user preference patterns
- Best overall performance across all metrics

---

## 📈 Model Evaluation

| Metric | Value |
|--------|-------|
| RMSE | 2.885 |
| MAE | 2.686 |
| SVD Components | 50 |
| Explained Variance | 56.2% |
| Test Samples | 13,895 |

---

## 🖥 Interactive Dashboard

Built with **React** + **Recharts**, featuring:

- KPI stat cards (films, users, ratings, RMSE)
- Rating distribution bar chart
- Genre pie chart
- Yearly trend line chart (film count + avg rating)
- Budget vs Revenue scatter plot (profit/loss color-coded)
- Top 10 most rated movies
- Interactive recommendation panel (click a movie → see similar films)
- Model performance comparison (Precision, Recall, F1)

---

## 🛠 Tech Stack

| Category | Tools |
|----------|-------|
| Language | Python 3.12 |
| Data | Pandas, NumPy |
| ML | Scikit-learn, SciPy |
| Visualization | Matplotlib, Seaborn |
| Dashboard | React 18, Recharts, Lucide Icons |
| IDE | Jupyter Notebook, VS Code |

---

## 📁 Project Structure

```
CineMatch-AI/
├── data/
│   ├── movies.csv
│   ├── ratings.csv
│   ├── tags.csv
│   ├── links.csv
│   ├── tmdb_5000_movies.csv
│   └── tmdb_5000_credits.csv
├── notebook/
│   └── movie_recommender.ipynb
├── dashboard/
│   ├── src/
│   │   └── App.js
│   ├── package.json
│   └── public/
└── README.md
```

---

## 🚀 How to Run

**Notebook:**
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
jupyter notebook notebook/movie_recommender.ipynb
```

**Dashboard:**
```bash
cd dashboard
npm install
npm start
```
Opens at `http://localhost:3000`

---

## 👤 Author

**Hilal Yıldırım** — Yönetim Bilişim Sistemleri, Ankara Medipol Üniversitesi

---

## 📄 License

This project is licensed under the MIT License.
