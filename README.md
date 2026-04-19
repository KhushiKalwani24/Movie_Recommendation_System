# 🎬 Movie Recommendation System

<div align="center">

![Movie Recommender](https://img.shields.io/badge/Machine%20Learning-Content%20Based-blueviolet?style=for-the-badge&logo=python)
![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-NLP-green?style=for-the-badge)
![TMDB](https://img.shields.io/badge/Dataset-TMDB%205000-01B4E4?style=for-the-badge&logo=themoviedatabase&logoColor=white)

*"Because your next favorite movie is just one recommendation away."*

</div>

---

## 🌟 What is This?

Ever spent 30 minutes scrolling through Netflix, unable to pick a movie? This project solves exactly that.

**Movie Recommendation System** is a content-based filtering engine that analyzes a movie's DNA — its genres, cast, crew, keywords, and plot — to surface the 5 most similar films you'll actually want to watch. Powered by NLP and cosine similarity on the TMDB 5000 dataset.

---

## ✨ Features

- 🧬 **Content-Based Filtering** — recommendations driven by what a movie *is*, not just what others watched
- 🔤 **NLP-Powered Tags** — overview text is tokenized, stemmed, and vectorized using Bag of Words
- 🎭 **Rich Feature Fusion** — genres, keywords, top 3 cast members, and director are all baked into each movie's fingerprint
- 📐 **Cosine Similarity Matching** — finds the closest neighbors in a 5000-dimension vector space
- 💾 **Pickle-Ready** — serialized model artifacts (`movies.pkl`, `similarity.pkl`) for plug-and-play deployment

---

## 🗂️ Dataset

| File | Description |
|------|-------------|
| `tmdb_5000_movies.csv` | Movie metadata — genres, keywords, overview, budget, etc. |
| `tmdb_5000_credits.csv` | Cast and crew information for each movie |

> Source: [TMDB 5000 Movie Dataset on Kaggle](https://www.kaggle.com/datasets/tmdb/tmdb-movie-metadata)

Both files are merged on `title` and trimmed to 7 key columns:  
`movie_id` · `title` · `overview` · `genres` · `keywords` · `cast` · `crew`

---

## 🧠 How It Works

```
Raw Movie Data
      │
      ▼
 Data Cleaning ──── Drop nulls & duplicates
      │
      ▼
Feature Extraction
  ├── genres       → list of genre names
  ├── keywords     → list of keyword tags
  ├── cast         → top 3 actor names
  ├── crew         → director name only
  └── overview     → tokenized word list
      │
      ▼
  Tag Construction ── Concatenate all features into one "tags" string
      │
      ▼
  NLP Pipeline
  ├── Lowercasing
  ├── Porter Stemming  (loving → love, actions → action)
  └── CountVectorizer  (max 5000 features, English stop words removed)
      │
      ▼
  Cosine Similarity Matrix  (4806 × 4806)
      │
      ▼
  recommend("Avatar") → Top 5 Similar Movies 🎬
```

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install numpy pandas scikit-learn nltk
```

### Clone the Repository

```bash
git clone https://github.com/KhushiKalwani24/Movie_Recommendation_System.git
cd Movie_Recommendation_System
```

### Run the Notebook

1. Download the TMDB 5000 dataset from Kaggle and place both CSVs in a `Dataset/` folder
2. Open `movie_recommender_system.ipynb` in Jupyter
3. Run all cells — the notebook will generate three pickle files:

| File | Contents |
|------|----------|
| `movies.pkl` | Processed DataFrame (movie_id, title, tags) |
| `movie_dict.pkl` | Dictionary version of the DataFrame |
| `similarity.pkl` | Pre-computed cosine similarity matrix |

### Get Recommendations

```python
recommend('Avatar')
# Output:
# Guardians of the Galaxy
# Aliens
# Star Wars: Clone Wars: Volume 1
# Star Trek Into Darkness
# Alien
```

---

## 📁 Project Structure

```
Movie_Recommendation_System/
│
├── Dataset/
│   ├── tmdb_5000_movies.csv
│   └── tmdb_5000_credits.csv
│
├── movie_recommender_system.ipynb   # Core ML notebook
│
├── movies.pkl                       # Serialized movie DataFrame
├── movie_dict.pkl                   # Movie dictionary for app use
├── similarity.pkl                   # Cosine similarity matrix
│
└── README.md
```

---

## 🔬 Tech Stack

| Technology | Role |
|------------|------|
| **Python** | Core language |
| **Pandas** | Data loading, merging, cleaning |
| **NumPy** | Numerical operations |
| **AST** | Parsing JSON-like strings in CSV columns |
| **NLTK (PorterStemmer)** | Text normalization |
| **Scikit-learn (CountVectorizer)** | Bag-of-Words vectorization |
| **Scikit-learn (cosine_similarity)** | Similarity computation |
| **Pickle** | Model serialization |

---

## 💡 Key Design Decisions

**Why content-based over collaborative filtering?**  
No user interaction data is needed — every movie gets a recommendation from day one.

**Why CountVectorizer over TF-IDF?**  
In this context, raw word frequency captures relevance better than inverse document frequency since tags are short, dense, and equally important.

**Why Porter Stemmer?**  
Reduces vocabulary size and treats semantically identical words uniformly, improving similarity accuracy across similar genres and themes.

**Why top 3 cast only?**  
Stars drive genre and tone more than supporting roles. Limiting to 3 keeps the tag clean and avoids diluting the similarity signal.

---

## 🙋‍♀️ Author

**Khushi Kalwani**  
[![GitHub](https://img.shields.io/badge/GitHub-KhushiKalwani24-181717?style=flat&logo=github)](https://github.com/KhushiKalwani24)

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

<div align="center">
  <i>Built with ❤️ and a love for movies</i><br/>
  <i>⭐ Star this repo if you found it helpful!</i>
</div>
